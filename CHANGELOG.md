# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-06-19

### Added
- **Modular Queue Management (Backend)**: Added a new `backend/app/services/queue/` package, decomposing the monolithic queue manager into dedicated modules (`manager.py`, `locks.py`, `utils.py`) and specialized task handlers (`download.py`, `export.py`, `generate.py`, `transcribe.py`, `video.py`).
- **Modular Electron Architecture**: Added modular directory structure under `electron/electron/` to decouple the main process:
  - `ipc/` (dedicated IPC routing handlers: `appHandlers.ts`, `dialogHandlers.ts`, `dubbing.ts`, `projectHandlers.ts`, `systemHandlers.ts`)
  - `services/` (`backendManager.ts` and `bridgeServer.ts` managing the lifecycle of the sidecar backend)
  - `utils/` (`windowState.ts` for managing application window properties)
- **Frontend IPC Layer**: Added typed IPC bridge interface (`electronAPI.d.ts`) and React services (`electron/src/services/ipc/`) for secure and type-safe backend-renderer communications.
- **Bulk Voice Actions**: Added `BulkVoiceChangeModal.tsx` allowing users to apply voice changes across multiple dialogue elements concurrently.
- **Help & Learn Center**: Added a dedicated `HelpLearning.tsx` page providing built-in documentation and guides inside the application.
- **Automation Scripts**: Added a unified `npm run cleanup` shortcut (mapping to `npm run clean`) to wipe build artifacts, test temporary directories, and runtime workspace media cache.

### Changed
- **Database & Preseed Flow**: Enhanced connection handling and introduced seeding services for default system presets (`preset_seeder.py`).
- **Vite & Tailwind Configuration**: Upgraded assets loading, font resolutions, and Tailwind CSS styles rendering inside the React app.
- **Embedded Python Packaging**: Re-engineered backend compilation and PyInstaller bundles to dynamically load compiled Cython modules (`.pyd` DLL binaries) and include portable Python 3.10 with pip pre-configured for Windows.
- **Clean Scripts**: Updated `clean.js` to automatically sweep large dynamic TTS segments (`workspace/`) and test-specific results (`test_temp/`) to optimize disk space.

### Removed
- **Monolithic Core Files**: Deprecated the monolithic `queue_manager.py` (FastAPI sidecar) and `main.ts` (Electron main process) in favor of the new clean, decoupled modular architectures.
- **Unwanted Git Assets**: Removed historically tracked local media/TTS files (`workspace/raw_edge_*.wav`, `workspace/subtitles/*.png`) and temporary debug/log scripts from Git history to optimize repository cloning speeds.

### Fixed
- **Git Ignore Safeguards**: Updated `.gitignore` to prevent tracking of dynamic runtime files (`workspace/`), test caches (`.pytest_cache/`), and agent-specific workspace metadata (`.agents/`).
- **Release Automation**: Fixed and automated the release upload pipeline (`publish.bat`) to securely build and publish signed desktop binaries to GitHub Releases (`yanich-ai-dubber-release`).
