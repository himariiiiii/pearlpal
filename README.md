# PearlPal Desktop

PearlPal packaged as a Windows desktop app with Electron.

## Build on Windows

1. Install Node.js 22 or newer.
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dist`.

The `dist` folder contains:
- `PearlPal Setup 1.0.0.exe` — installer
- `PearlPal-Portable-1.0.0.exe` — portable app; no installation required

GitHub Actions also builds both EXE files on pushes to `main` that change the app or packaging files. You can start a build manually from the Actions tab using **Build PearlPal for Windows**.

PearlPal uses remote services already referenced by the original website, so features that need internet access still require a connection.
