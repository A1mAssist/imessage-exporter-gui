# iMessage Exporter GUI · Archive handoff

Archived on 2026-12-14. The last published version is [v0.2.2](https://github.com/A1mAssist/imessage-exporter-gui/releases/tag/v0.2.2) (2026-07-08, commit `2feb874`). Clone `main` for the same application source plus updated documentation, screenshots and a refreshed npm development lockfile. To inspect the exact release tree, run `git switch --detach v0.2.2` after cloning. The [June handoff](./HANDOFF_2026-06-18.md) describes an older 0.2.0 ZIP. No ZIP overlay is needed.

## Run from a fresh Windows checkout

Use Git, Node.js 24 with npm, stable Rust for MSVC with rustfmt, Visual Studio 2022 C++ Build Tools, the Windows SDK and WebView2. Chrome or Edge is needed for the mock UI smoke test.

```powershell
git clone https://github.com/A1mAssist/imessage-exporter-gui.git
Set-Location imessage-exporter-gui
npm ci
npm run doctor
npm run tauri dev
```

For UI work without a backup, run `npm run dev:mock` instead of `npm run tauri dev`. To continue development, push to a writable fork or have the owner unarchive the repository.

## Where to make changes

| Task | Start here |
| --- | --- |
| Source validation and navigation | [App.tsx](../src/App.tsx), [WorkspaceSteps.tsx](../src/components/WorkspaceSteps.tsx), [source.rs](../src-tauri/src/source.rs) |
| Export options and IPC | [exportConfig.ts](../src/lib/exportConfig.ts), [tauri.ts](../src/api/tauri.ts), [engine.rs](../src-tauri/src/engine.rs) |
| Conversation grouping and output | [conversations.rs](../src-tauri/src/conversations.rs), [exporters](../src-tauri/vendor/imessage-exporter/imessage-exporter/src/exporters) |
| Output checks, cancellation and resume | [commands.rs](../src-tauri/src/commands.rs), [jobs.rs](../src-tauri/src/jobs.rs) |

The app calls a modified Rust engine in process. The [vendored source](../src-tauri/vendor/imessage-exporter/UPSTREAM.md) is based on `imessage-exporter` 4.1.0 and includes GUI-specific changes such as JSONL support. Preserve those changes when updating upstream. No separate exporter executable is required.

## Verify an export

- With a test backup, select a contact with multiple caller IDs. Check the combined message count, chronological order and chosen filename. Keep backup passwords and real message data out of Git.
- Move an HTML conversation folder with its attachments and open the HTML file again. Relative links should still work. TXT and JSONL exports skip attachment files.
- To resume an interrupted export, keep the `.partial` directory and its `.imessage-exporter-gui-checkpoint.json` file. Use the same source, output path and export settings. A missing or incompatible checkpoint starts a separate export. Leave active exports running during builds and installer tests.

## Validate and package

Run `npm run verify` for frontend checks, mock UI smoke, Rust formatting and metadata. `npm run verify -- -Native` also runs Rust tests, `cargo check` and the Tauri bundle build. Smoke tests regenerate tracked `preview/react-mock-*` images. Review those separately from the README screenshots.

The [Windows CI run for `97e87cc`](https://github.com/A1mAssist/imessage-exporter-gui/actions/runs/28955012875) passed before archival. [Release packaging](../.github/workflows/release.yml) publishes on `v*` tags. The v0.2.2 assets include Windows x64 EXE/MSI and an Apple Silicon DMG. Updater signing uses GitHub Actions secrets supplied separately from the source. Check the updater endpoint and signing configuration before publishing from a fork.
