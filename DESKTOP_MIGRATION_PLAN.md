# Macroly Windows Desktop Migration Plan

## Current project inspection

- The current application is a single `index.html` file with inline CSS and vanilla JavaScript. It does not currently contain React, TypeScript, Vite, `package.json`, or a Rust/Tauri project. The existing frontend should be preserved as-is; introducing a React rewrite would add risk and is not needed for Tauri.
- Nutrition records, individual food entries, weight records, and the calorie target are stored in IndexedDB database `macroly` (schema version 2). Its stores are `nutrition` (keyed by date), `entries` (auto-increment id and `byDate` index), `weights` (auto-increment id), and `settings` (target value).
- The existing JSON export is version 2 and includes `target`, `nutrition`, `entries`, and `weights`. The importer supports older exports by converting old daily totals into individual entries.
- The page currently loads Chart.js from jsDelivr. That network dependency must be removed or vendored locally for the app to work offline.
- This environment has Node.js and npm, but no `cargo`, `rustc`, `rustup`, or Windows installer tool in PATH. A Windows installer cannot be built here until the Tauri/Rust and required Windows build prerequisites are installed.

## Data safety and migration

The browser's IndexedDB is scoped to the browser origin and profile. Tauri's WebView has its own storage profile, so the desktop application cannot safely assume that it can read the old website's IndexedDB directly. The existing browser database must remain untouched.

The supported migration is an explicit export/import using Macroly's existing version-2 JSON format:

1. In the existing browser app, export a JSON backup before switching to desktop.
2. In the desktop app, validate the entire JSON document before writing anything.
3. Import all nutrition notes, food entries (retaining ids where available), weights (retaining ids where available), and target in one SQLite transaction. Legacy exports without `entries` continue to use the current conversion behavior.
4. Commit the transaction only after all records are accepted. On any error, roll back and leave the existing desktop database unchanged. Show success only after commit.
5. Keep the source browser data and export file in place. Do not automatically delete or modify them.

This avoids data loss and allows users to keep the export as a portable backup. The desktop database should live under Tauri's per-user Local App Data directory (for example `%LOCALAPPDATA%\\com.macroly.app\\macroly.sqlite3`), never in the installation directory. Windows uninstall/reinstall retention depends on installer behavior; users should keep exports for recovery across uninstallations.

## Staged implementation

### Milestone 1: Desktop shell and offline assets

- Add a minimal Tauri 2 shell around the existing static page without changing the UI.
- Add the smallest necessary npm/Tauri configuration for building and bundling the current page.
- Vendor the exact Chart.js version currently used and load it locally so charts work without internet access.
- Configure the Windows NSIS installer and application metadata.
- Check the web build and frontend behavior. Build a Windows installer when the Rust and Windows toolchain are available.

### Milestone 2: SQLite persistence

- Add SQLite through Tauri's SQL plugin (or a narrowly scoped Rust command if needed for explicit path control).
- Store the DB in Tauri's per-user app data directory and initialize the schema on first launch.
- Replace the current IndexedDB calls behind a small persistence adapter while keeping the existing state shape and rendering logic.
- Keep browser IndexedDB available when the app runs in a browser; desktop mode uses SQLite.
- Verify create, edit, delete, restart persistence, date filtering, and current settings behavior.

### Milestone 3: Import/export and migration

- Preserve the version-2 JSON export shape and legacy import handling.
- Add a desktop path to import an existing browser export into SQLite with validation and transaction rollback.
- Verify round-trip import/export for nutrition notes, multiple entries per day, weights, target settings, and legacy daily totals.
- Confirm invalid imports leave the database unchanged.

### Milestone 4: Release validation and installer

- Test the packaged desktop app offline, including charts and every existing main workflow.
- Build and inspect the Windows NSIS `.exe` installer, then publish it as a downloadable release artifact.
- Verify updating the app retains the app-data database and document uninstall/reinstall backup behavior.

## Release prerequisites and current blocker

This workspace currently lacks the Rust toolchain required by Tauri and the Windows packaging prerequisites. The first installer build and end-to-end desktop tests cannot be completed until those tools are installed. The source project also does not match the requested React/TypeScript/Vite description; the implementation will retain the actual existing vanilla frontend rather than rewriting it.
