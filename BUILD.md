# fetch failed fetch failed fetch failed fetch failed

fetch failed fetch failed: [fetch failed.fetch failed.fetch failed](BUILD.ru.md)

fetch failed fetch failed fetch failed Tauri 2 fetch failed: fetch failed fetch failed fetch failed Rust (`src-tauri/`), fetch failed fetch failed fetch failed React 19 + TypeScript + Vite + Tailwind (`src/`).

## fetch failed

| fetch failed | fetch failed |
| --- | --- |
| Node.fetch failed | 22 (fetch failed fetch failed fetch failed fetch failed fetch failed) fetch failed npm |
| Rust | fetch failed fetch failed, fetch failed fetch failed [fetch failed](https://rustup.rs) |
| Java | fetch failed, fetch failed fetch failed fetch failed Minecraft fetch failed fetch failed fetch failed fetch failed; fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed |

### Windows

- fetch failed fetch failed++ fetch failed fetch failed (fetch failed "fetch failed fetch failed fetch failed fetch failed++" fetch failed).
- WebView2 fetch failed. fetch failed fetch failed fetch failed Windows 11 fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed-fetch failed-fetch failed Windows 10 fetch failed.

### Linux

fetch failed/fetch failed fetch failed (fetch failed fetch failed fetch failed fetch failed fetch failed):

```bash
sudo apt-get update
sudo apt-get install -y \
  libwebkit2gtk-4.1-dev build-essential curl wget file libssl-dev \
  libgtk-3-dev libayatana-appindicator3-dev librsvg2-dev libglib2.0-dev \
  pkg-config libwayland-dev libxkbcommon-dev wayland-protocols
```

fetch failed fetch failed Linux: `webkit2gtk-4.1 gtk3 libayatana-appindicator glib2 base-devel nodejs npm rust`.

### macOS

fetch failed fetch failed fetch failed fetch failed (`xcode-select --install`). fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed 11.0.

## fetch failed fetch failed fetch failed

```bash
git clone https://github.com/launcherdev11/rust-launcher.git
cd rust-launcher
npm ci
```

Rust fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed.

## fetch failed fetch failed fetch failed

```bash
npm run tauri dev
```

fetch failed fetch failed Vite fetch failed `http://localhost:1420` (fetch failed `beforeDevCommand`), fetch failed fetch failed Rust fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed; Rust fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed.

fetch failed fetch failed fetch failed fetch failed fetch failed Rust fetch failed fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed fetch failed fetch failed.

fetch failed fetch failed fetch failed:

| fetch failed | fetch failed fetch failed fetch failed |
| --- | --- |
| `npm run dev` | fetch failed fetch failed, fetch failed fetch failed fetch failed. Tauri fetch failed fetch failed fetch failed fetch failed fetch failed, fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. |
| `npm run build` | `tsc && vite build`. fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed; fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. |
| `npm run preview` | fetch failed fetch failed fetch failed `dist/` fetch failed. |
| `npm run tauri:raw -- <args>` | fetch failed fetch failed Tauri CLI fetch failed, fetch failed fetch failed fetch failed fetch failed fetch failed. |
| `npm run clean` | `tauri clean`, fetch failed Rust fetch failed fetch failed. |

`npm run tauri` fetch failed fetch failed `scripts/tauri-with-appimage-fix.mjs`. fetch failed Linux, fetch failed `tauri build`, fetch failed fetch failed `scripts/patch-appimage-wayland.sh` fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed-fetch failed fetch failed fetch failed Tauri CLI.

## fetch failed fetch failed fetch failed fetch failed fetch failed

```bash
npm run build                      # TypeScript + Vite

cd src-tauri
cargo check --locked
cargo clippy --locked
cargo test                         # all unit tests
cargo test analysis_logs           # a single module or test by name
```

fetch failed fetch failed fetch failed fetch failed fetch failed `#[cfg(test)]` fetch failed (fetch failed fetch failed fetch failed `curseforge` fetch failed `game/analysis_logs`); fetch failed fetch failed fetch failed `tests/` fetch failed.

## fetch failed fetch failed

```bash
npm run tauri build
```

fetch failed fetch failed fetch failed `npm run build` fetch failed (`beforeBuildCommand`), fetch failed fetch failed fetch failed Rust fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed `src-tauri/target/release/bundle/`.

fetch failed fetch failed fetch failed fetch failed fetch failed `src-tauri/tauri.conf.json`: `nsis`, `appimage`, `deb`, `rpm`, `dmg`. fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed:

| fetch failed | fetch failed |
| --- | --- |
| Windows | fetch failed fetch failed (`.exe`) |
| Linux | fetch failed, `.deb`, `.rpm` |
| macOS | `.dmg` |

fetch failed fetch failed fetch failed fetch failed fetch failed, fetch failed `--bundles`:

```bash
npm run tauri build -- --bundles nsis
```

fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed, fetch failed `--no-bundle`. fetch failed fetch failed fetch failed fetch failed fetch failed `src-tauri/target/release/`.

### fetch failed fetch failed

`createUpdaterArtifacts` fetch failed fetch failed, fetch failed fetch failed fetch failed `tauri build` fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed:

```bash
export TAURI_SIGNING_PRIVATE_KEY="<key contents or path to the key file>"
export TAURI_SIGNING_PRIVATE_KEY_PASSWORD="<password, if the key has one>"
```

fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed `tauri.conf.json` (`plugins.updater.pubkey`). fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed.

fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed, fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed fetch failed `local.conf.json` fetch failed fetch failed fetch failed fetch failed (fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed git):

```json
{ "bundle": { "createUpdaterArtifacts": false } }
```

fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed:

```bash
npm run tauri build -- --config path/to/local.conf.json
```

### fetch failed Linux fetch failed

`packaging/archlinux/` fetch failed fetch failed `PKGBUILD` fetch failed fetch failed `.desktop` fetch failed. fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed WebKitGTK:

```bash
cd packaging/archlinux
makepkg -si
```

## fetch failed fetch failed fetch failed fetch failed

fetch failed Rust fetch failed fetch failed fetch failed `.env` fetch failed fetch failed fetch failed. fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed, fetch failed fetch failed fetch failed fetch failed, fetch failed fetch failed `src-tauri/`. fetch failed fetch failed `.env` fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed fetch failed fetch failed fetch failed git.

| fetch failed | fetch failed |
| --- | --- |
| `PLATFORM_API_BASE_URL` | fetch failed API fetch failed fetch failed fetch failed fetch failed fetch failed Rust fetch failed. fetch failed fetch failed fetch failed `VITE_API_BASE_URL`, fetch failed fetch failed `https://api.16-launcher.ru`. |
| `VITE_API_BASE_URL` | fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed fetch failed fetch failed Vite fetch failed fetch failed fetch failed, fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. |
| `DISCORD_APPLICATION_ID` | fetch failed fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed-fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. |
| `DISCORD_RPC_LARGE_IMAGE_KEY`, `DISCORD_RPC_SMALL_IMAGE_KEY` | fetch failed fetch failed fetch failed fetch failed. |
| `MS_CLIENT_SECRET` | fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. |
| `PROXY_HOST`, `PROXY_HOSTS`, `PROXY_HOST_FORGE_IPV6` | fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed (`PROXY_HOSTS` fetch failed fetch failed fetch failed-fetch failed fetch failed). |

fetch failed `.env` fetch failed fetch failed fetch failed fetch failed fetch failed API:

```env
PLATFORM_API_BASE_URL=http://127.0.0.1:8080
VITE_API_BASE_URL=http://127.0.0.1:8080
```

fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed, fetch failed fetch failed fetch failed `connect-src` fetch failed fetch failed fetch failed fetch failed fetch failed `src-tauri/tauri.conf.json`. fetch failed fetch failed fetch failed fetch failed fetch failed.

## fetch failed fetch failed

fetch failed `backend/` fetch failed (fetch failed, fetch failed, fetch failed, fetch failed) fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed fetch failed fetch failed fetch failed API fetch failed `https://api.16-launcher.ru` fetch failed fetch failed, fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed.

## fetch failed

1. fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed: `package.json`, `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`.
2. fetch failed fetch failed **fetch failed Tauri** fetch failed (`.github/workflows/release-tauri.yml`) fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed Windows, Linux fetch failed macOS fetch failed fetch failed `tauri-action` fetch failed fetch failed fetch failed GitHub fetch failed fetch failed `v<version>`. fetch failed fetch failed `beta` fetch failed `rc` fetch failed fetch failed fetch failed fetch failed-fetch failed.
3. fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed: `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`, `DISCORD_APPLICATION_ID`, `DISCORD_RPC_LARGE_IMAGE_KEY`.

fetch failed fetch failed fetch failed `latest.json` fetch failed fetch failed GitHub fetch failed, fetch failed `https://api.16-launcher.ru/releases/latest.json` fetch failed fetch failed fetch failed.

## fetch failed

- **fetch failed 1420 fetch failed fetch failed.** Vite fetch failed fetch failed `strictPort`, fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed.
- **`webkit2gtk-4.1` fetch failed `javascriptcoregtk` fetch failed fetch failed fetch failed Linux.** fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed; fetch failed 4.1 fetch failed fetch failed fetch failed.
- **`A public key has been found, but no private key`.** fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed fetch failed. fetch failed `TAURI_SIGNING_PRIVATE_KEY` fetch failed fetch failed `createUpdaterArtifacts` fetch failed fetch failed fetch failed.
- **fetch failed fetch failed.** `src-tauri/target/` fetch failed fetch failed fetch failed fetch failed. `npm run clean` fetch failed fetch failed.
