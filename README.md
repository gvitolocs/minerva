# minerva

E-ink reader, library, Obsidian sync, Kindle HAL, desktop preview, and device firmware extracted from `gvitolocs/SecretaryIOS` at `9f1fd235` (`9f1fd235280a37af67bc0844e3323909205f45b0`).

## Workspace crates
- `crates/ink-library` — book library, metadata, and archive handling
- `crates/ink-sync` — local-first sync core (device op log, server apply, client loop)
- `crates/ink-cli` — `lucina-ink` CLI tool
- `crates/ink-obsidian` — Obsidian vault reader and book-note sync
- `crates/ink-kindle-hal` — display/input/power traits, E Ink simulator, and Kindle i.MX6 EPDC backend
- `crates/ink-render` — page model, text layout, pagination, and grayscale rendering
- `crates/ink-epub` — DRM-free EPUB/TXT/Markdown parser
- `apps/desktop-preview` — `ink-preview` desktop E Ink emulator

## Firmware (standalone, excluded from root workspace)
- `firmware/lucinavoice` — ESP32 push-to-talk voice firmware (`xtensa-esp32-none-elf`)
- `firmware/lucinavoice-core` — host-testable firmware core logic

## Build & Check
```bash
cargo check --workspace
(cd firmware/lucinavoice-core && cargo check)
```
