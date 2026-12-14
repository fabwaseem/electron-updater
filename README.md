# electron-updater

A minimal Electron + React + TypeScript app with a working auto-update flow built on [`electron-updater`](https://www.electron.build/auto-update) and GitHub Releases. Use it as a reference for wiring updates into your own app.

## What it shows

- Update check on startup (production builds only, after a short delay) and on demand
- Main-process handlers for `check-for-updates`, `download-update` and `quit-and-install`, exposed to the renderer through IPC
- Logging with `electron-log` during development, with a forced dev update config for testing
- `electron-builder` configuration that publishes Windows, macOS and Linux builds to GitHub Releases (`electron-builder.yml`, `dev-app-update.yml`)
- Step-by-step setup notes in [AUTO_UPDATE_SETUP.md](AUTO_UPDATE_SETUP.md)

Releases of this repo ([v1.0.0, v1.0.1](https://github.com/fabwaseem/electron-updater/releases)) were produced with this setup.

## Run

```bash
npm install
npm run dev
```

## Build and publish

```bash
npm run build:win     # or build:mac, build:linux, build:all
npm run publish:win   # or publish:mac, publish:linux, publish:all
```

Publishing needs a `GH_TOKEN` with permission to create releases, and macOS builds need code signing. Change `owner` and `repo` in `electron-builder.yml` before publishing your own fork. See [AUTO_UPDATE_SETUP.md](AUTO_UPDATE_SETUP.md).

## Related

[electron-starter](https://github.com/fabwaseem/electron-starter) is a fuller template (shadcn/ui, Tailwind) with the same updater.

## License

MIT, see [LICENSE](LICENSE).

Built by [Waseem Anjum](https://fabwaseem.com).
