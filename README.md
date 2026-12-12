# Smile2Unlock

<p align="center">
  <img src="assets/icons/Smile2Unlock.png" alt="Smile2Unlock" width="140" />
</p>

<h3 align="center">Local face authentication · Windows sign-in integration + Linux PAM</h3>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#platforms">Platforms</a> •
  <a href="#deployment">Deployment</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#repository-layout">Repository</a> •
  <a href="#building">Building</a> •
  <a href="#contributors">Contributors</a> •
  <a href="README_zh.md">简体中文</a>
</p>

<p align="center">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-C%2B%2B26-0b57d0?style=for-the-badge">
  <img alt="UI" src="https://img.shields.io/badge/UI-Slint-8b5cf6?style=for-the-badge">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-core%20%26%20CP-dea584?style=for-the-badge">
  <img alt="Build" src="https://img.shields.io/badge/build-xmake-2ea043?style=for-the-badge">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-black?style=for-the-badge">
</p>

## Overview

Smile2Unlock is a local face-authentication system: all face features are extracted and matched on-device via a pluggable local recognition backend (LightFacePipeline ONNX Runtime by default; SeetaFace 6 optional compatibility backend), with no cloud dependency. It ships as two platform variants:

- **Windows**: integrates into the Winlogon sign-in surface (lock screen, UAC) via a Credential Provider
- **Linux**: plugs into `login` / GDM / SDDM authentication via a PAM module

Both platforms share the same core: a recognition pipeline written with C++26 modules, a Rust face-profile store (plaintext and encrypted backends), a Slint GUI, and the xmake build system.

## Screenshots

The Linux desktop app is shown below. It was captured from the current build
under Xvfb; the account sidebar and face data are excluded.

<p align="center">
  <img src="docs/images/settings-xvfb.png" alt="Smile2Unlock settings on Linux" width="900" />
</p>

See the [feature and settings guide](docs/features.md) for the available controls,
and the [maintenance guide](docs/maintenance.md) for development, verification,
documentation, and release procedures.

## Platforms

### Windows

| Component | Form | Responsibility |
| --- | --- | --- |
| `Smile2Unlock.exe` | Slint GUI | Face-profile management, preview, settings, and deployment panel |
| `Smile2UnlockCredentialProvider.dll` | Rust CP | Winlogon sign-in integration; requests one authenticated attempt from the LocalSystem service |
| `Smile2UnlockDeployHelper.exe` | UAC-elevated helper | Credential Provider register/unregister, auth-service install; triggered from the GUI panel |
| `Smile2UnlockAuthService.exe` | LocalSystem service | Owns encrypted account credentials and brokers recognition in the target session |
| `Smile2UnlockRecognitionAgent.exe` | Session worker | Opens the camera and performs one service-authorized recognition attempt |
| `Smile2UnlockPasswordTool.exe` | User utility | Stores or clears the one-password-per-Windows-account credential |

Sign-in flow: lock screen -> CP tile -> authenticated named pipe -> LocalSystem
service -> recognition agent in the target session -> one-time logon secret ->
Windows LSA. The GUI is not part of the lock-screen authentication boundary.

### Linux

| Component | Form | Responsibility |
| --- | --- | --- |
| `su_app` | Slint GUI | Face-profile management and recognition preview; talks to the daemon over a control socket |
| `su_authd` | systemd service | Auth daemon owning the control socket (`/run/smile2unlock/control.sock`); performs recognition and matching |
| `pam_smile2unlock.so` | PAM module | Asks `su_authd` to authenticate during login |
| `su_deploy_helper` | D-Bus + Polkit | Privileged operations (service install, PAM configuration); triggered from the GUI panel |

Sign-in flow: login screen → PAM hook → control socket → local recognition in `su_authd` → result back to PAM. Storage keys are managed by systemd; everything stays on the machine.

## Deployment

Windows uses a **bin/ + assets/ sibling layout**: the executables (and their runtime DLLs) live in `bin\`, and `assets\` sits next to it. Linux follows the FHS layout of a system install.

```text
Windows package:  Smile2Unlock\
├── bin\                     # executables + runtime DLLs
│   ├── Smile2Unlock.exe
│   ├── Smile2UnlockDeployHelper.exe
│   ├── Smile2UnlockCredentialProvider.dll
│   ├── Smile2UnlockAuthService.exe
│   ├── Smile2Unlock.ico
│   └── (onnxruntime / MinGW runtime DLLs; optional SeetaFace DLLs with --with_seetaface=y)
└── assets\
    ├── i18n\
    │   ├── en.json
    │   └── zh-CN.json
    └── models\
        └── lightface\         # or seeta\ when built with --with_seetaface=y
            ├── detector_5pt_lcf.onnx
            ├── recognizer_edgeface.onnx
            ├── fas_spatial_enc.onnx
            └── fas_temporal_head.onnx

Windows installed security components:  C:\Program Files\Smile2Unlock\bin\

Linux (packaged):  /usr/bin/su_app
                   /usr/libexec/smile2unlock/{su_authd,su_deploy_helper}
                   /usr/lib/security/pam_smile2unlock.so
                   /usr/share/smile2unlock/{i18n,models}
```

- The backend is selected at runtime via `SU_RECOGNIZER_BACKEND=lightface|seetaface` (defaulting to LightFace when compiled in). The model directory is resolved via `SU_MODEL_DIR`, the backend-specific `SU_LIGHTFACE_MODEL_DIR` / `SU_SEETAFACE_MODEL_DIR`, a compile-time macro, or by walking up from the current directory looking for `assets/models/<backend>`; i18n uses the same walk-up for `assets/i18n` (this is what makes the `bin\` + `assets\` sibling layout work); a system install on Linux falls back to `/usr/share/smile2unlock/models/<backend>`
- On Windows, extract the zip anywhere, run `bin\Smile2Unlock.exe`, then use the
  Deployment panel. The elevated helper copies security components to
  `C:\Program Files\Smile2Unlock\bin` before registering the CP and service;
  registry values never point at the extraction directory.

## Architecture

```mermaid
flowchart LR
    subgraph Windows
        CP[Smile2UnlockCredentialProvider.dll] -- named pipe --> SERVICE[Auth service]
        GUIW[Smile2Unlock.exe] -- named pipe --> SERVICE
        SERVICE --> AGENT[Recognition agent]
        AGENT --> REC[src/recognizer<br/>FaceBackend: ONNX / optional SeetaFace]
        SERVICE --> CORE[(Rust core<br/>encrypted profiles and credentials)]
        GUIW -- UAC --> HELPER[Smile2UnlockDeployHelper.exe]
    end
    subgraph Linux
        PAM[pam_smile2unlock.so] -- control.sock --> AUTHD[su_authd]
        AUTHD --> REC2[src/recognizer<br/>FaceBackend: ONNX / optional SeetaFace]
        AUTHD --> CORE2[(Rust core<br/>encrypted profile files)]
        GUI[su_app] -- control.sock --> AUTHD
        GUI -- D-Bus/Polkit --> HELPER2[su_deploy_helper]
    end
```

### Runtime roles

- **Recognition pipeline** (`src/recognizer`): camera capture (V4L2 / Windows Media Foundation) and a pluggable `FaceBackend` abstraction (LightFacePipeline ONNX Runtime by default; optional SeetaFace 6 compatibility backend) for detection / alignment / feature extraction / anti-spoofing — all local
- **Rust core** (`src/core-rs`): versioned XChaCha20-Poly1305 profile and credential envelopes; Windows protects its master key with CNG TPM or machine-DPAPI fallback, while Linux keys are managed by systemd
- **GUI** (`src/app`): Slint UI + per-platform controller; Windows requests profile operations from the LocalSystem service over the named pipe, while Linux talks to `su_authd` over the control socket

### Local storage (identical on both platforms)

There is **no SQLite**: both platforms share the same Rust-core storage — atomic, private files:

| Data | Format | Linux | Windows |
| --- | --- | --- | --- |
| App config | TOML | `~/.config/smile2unlock/config.toml` | `%APPDATA%\smile2unlock\config.toml` |
| UI preferences | JSON | `~/.config/smile2unlock/ui.json` | `<exe dir>\.smile2unlock-ui.json` |
| Face profiles | JSON payload in XChaCha20-Poly1305 envelope | `/var/lib/smile2unlock/users/<uid>/profiles.s2u` | `%PROGRAMDATA%\smile2unlock\users\<sid>\profiles.s2u` |

The only platform difference is the directory convention (XDG vs. `%APPDATA%`, `/var/lib` vs. `%PROGRAMDATA%`); the file formats and the Rust-core code path are the same. Linux writes are `0600` + fsync, Windows uses `MoveFileExW` replace + `FILE_ATTRIBUTE_NORMAL`.

Secrets are wiped with `zeroize` on both platforms. The Linux `su_authd` master key is held in a page-aligned `mmap` that is `mlock`ed, marked `MADV_DONTDUMP`, and sealed with `mprotect(PROT_NONE)` while idle — while the vendored `memsafe` fork used by the Windows Credential Provider keeps passwords/keys inside LogonUI locked and `PAGE_READONLY` while idle (`PAGE_NOACCESS` would drop the lock). Key reads are temporary `PROT_READ` elevations scoped to the consuming call (`with_bytes` / `with_context`).

## Repository Layout

```text
.
|-- src/
|   |-- app/                  # su_app GUI entry + platform controllers
|   |-- modules/              # C++26 modules (su.core.* / su.app.* / su.recognizer.*)
|   |-- core-rs/              # Rust profile store + encryption
|   |-- recognizer/           # FaceBackend (LightFace ONNX + optional SeetaFace), camera, image pipeline
|   |-- platform/
|   |   |-- windows/          # Rust CP, auth service, recognition agent, deploy helper
|   |   `-- linux/            # authd, PAM, deploy helper
|   `-- zig/                  # Zig components
|-- assets/                   # single resource dir: icons / i18n / models/{lightface,seeta}
|-- packaging/                # Linux (package.sh, systemd, dbus, polkit) + Windows (package.sh)
|-- docs/                     # design documents
|-- xmake/repo/               # project-local xmake package repo (ONNX Runtime)
|-- local-repo/               # local xmake package repository (Slint, optional SeetaFace6)
|-- NOTICE/                   # third-party notices
`-- xmake.lua                 # build entry
```

## Building

The build uses Slint 1.18.1, Rust 1.99.0, and enables the **LightFace ONNX Runtime**
backend by default (`with_lightface=y`, `with_seetaface=n`; official CPU binaries
are fetched via `xmake/repo/`). Default ONNX weights are hosted in
[LightFacePipeline Releases](https://github.com/Smile2Unlock/LightFacePipeline/releases),
and all release packages embed them by default. Checkouts without Git LFS can fetch
and verify the pinned model files with `bash packaging/models/fetch-models.sh`
(validated against `packaging/models/lightface-v1.json` and
`assets/models/lightface/SHA256SUMS`).

### Windows (cross-compiled or native)

```bash
bash packaging/slint/setup-rust.sh --target x86_64-pc-windows-gnu
bash packaging/slint/seed-slint-mingw.sh
bash packaging/models/fetch-models.sh
xmake f -y -p mingw -a x86_64 -m release
xmake build
```

The Windows Credential Provider is built from Rust:

```bash
xmake build su_credential_provider
```

The main outputs under `build/mingw/x86_64/release/` are `Smile2Unlock.exe`,
`Smile2UnlockDeployHelper.exe`, `Smile2UnlockCredentialProvider.dll`, `Smile2UnlockAuthService.exe`,
`Smile2UnlockRecognitionAgent.exe`, and `Smile2UnlockPasswordTool.exe`.

### Linux

```bash
bash packaging/slint/setup-rust.sh
bash packaging/models/fetch-models.sh
xmake f -y -p linux -a x86_64 -m release
xmake build
```

To also compile the optional SeetaFace6 compatibility backend (`--with_seetaface=y`,
and select it at runtime with `SU_RECOGNIZER_BACKEND=seetaface`), Xmake uses the
recipes and prebuilt SDKs in `local-repo/` / [local-repo Releases](https://github.com/Smile2Unlock/local-repo/releases/tag/seetaface6-prebuilt-a32e2fa)
(the Linux SDK requires glibc >= 2.38, `GLIBCXX_3.4.32`, and `CXXABI_1.3.8`; pass
`--seetaface_prebuilt=n` to rebuild from its pinned source, and fetch the standalone
`models-seetaface6-v1` archive if needed).

Package both supported platforms from existing release builds:

```bash
packaging/package.sh --platform all
```

Configure, rebuild, package, and verify both platforms:

```bash
packaging/package.sh --platform all --build
```

Linux native formats remain available with `--linux-format pacman`, `deb`,
`rpm`, or `all`. Packages embed version and checksum metadata in
`release-info.json` without modifying tracked repository files. See
[`packaging/README.md`](packaging/README.md) for the layout and verification
contract.

See [`docs/current_status.md`](docs/current_status.md) for the verified implementation
status and the remaining release work.

Release builds take their product version from the pushed `vX.Y.Z` tag. See
[`packaging/README.md`](packaging/README.md) for local version overrides.

## Contributors

The desktop sidebar's **About** page shows the build version, the credits below,
and third-party license summaries. Its document viewer includes the project
license, third-party notices, and every text in `licenses/` for offline reading.
Update `assets/about/credits.json` when adding contributor credits or component
summaries; license documents are embedded automatically during the Xmake build.

**Code**

- [ation_ciger](https://github.com/aurorae114514)
- [dullspear](https://github.com/dullspear)

**Logo**

- [YAUE](https://space.bilibili.com/1258455455)

## Security Notice

This project touches Windows/Linux authentication surfaces and processes local biometric data. Review the code carefully before using it beyond research or controlled environments; production deployment requires a dedicated security review, anti-spoofing evaluation, and lifecycle rules for biometric material.

## License

[MIT License](LICENSE)

Third-party attributions: [NOTICE/THIRD-PARTY-NOTICES.md](NOTICE/THIRD-PARTY-NOTICES.md).
