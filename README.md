# ASM POS Kiosk (Windows) releases

Dedicated branch: `asm-pos-kiosk`.

Manifest: https://raw.githubusercontent.com/mykavalli/asm-app-release/asm-pos-kiosk/version.json

Installer download URL is listed in `version.json` under `platforms.windows.download_url`.

- Application source: https://github.com/mykavalli/asm-pos-kiosk (private)
- Target: Windows 11 x64. Installer is per-user NSIS, default install directory `%LOCALAPPDATA%\Programs\ASM POS Kiosk`.
- Packaged app: **Cài đặt → Kiểm tra cập nhật** (or startup auto-check) reads `version.json`, downloads the installer, verifies `sha256`, runs silent install and relaunches.
- Portable / unpackaged deployment: use `runner/update-pos-kiosk.ps1` from the application repository (reads the same `version.json`).
- Do not publish an older version into this branch; bump `version` + `asmBuild` in `package.json` and `build/installer.nsh` before building.
