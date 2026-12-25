# scrim

Scrim lets you select desktop controls from the keyboard. It uses accessibility information to label visible elements so you can type a hint instead of pointing at a control.

## Explore the workspace

Start with `crates/scrim-core` for shared behavior and `crates/scrim-macos` for platform integration. The CLI lives in `crates/scrim-cli`. The desktop app pairs `src-tauri` with `ui`.

With Rust and Cargo installed, run `cargo test -p scrim-core` from the repository root to test the core separately from the desktop app.
