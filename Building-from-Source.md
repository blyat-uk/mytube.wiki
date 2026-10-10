# Building from source

MyTube is [Tauri 2](https://v2.tauri.app/) with a Rust backend and a React 19 + TypeScript frontend.

## Prerequisites

- [Bun](https://bun.sh). Not optional: `tauri.conf.json` runs `bun run dev` / `bun run build`.
- A stable Rust toolchain.
- The [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) for your OS.

## Run it

```sh
git clone https://github.com/blyat-uk/mytube.git
cd mytube
bun install
bun run tauri dev
```

## Test and build

```sh
bun run test                                        # frontend tests (Vitest)
cargo test --manifest-path src-tauri/Cargo.toml     # backend tests
bun run tauri build                                 # release build and installers for this OS
```

On Linux, [`packaging/README.md`](https://github.com/blyat-uk/mytube/blob/main/packaging/README.md) installs a build into your home directory, no `sudo` needed:

```sh
bun run tauri build --no-bundle && ./packaging/install.sh
```

## Releases

Pushing a `vX.Y.Z` tag that matches the version in `tauri.conf.json`, `src-tauri/Cargo.toml` and `package.json` builds, tests and publishes a release for all three platforms. The release notes are the commits since the previous tag plus the downloads table. Anything a user needs to know goes in this wiki.

## Sync server

The [Cloud sync](Cloud-Sync) server lives in [`sync-server/`](https://github.com/blyat-uk/mytube/tree/main/sync-server): its own Bun project, Vitest suite and deploy checklist.
