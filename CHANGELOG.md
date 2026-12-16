# Changelog

What changed in each release of **AIS Tracing**, the desktop app that follows
one correlation id through every container of an Azure Cosmos DB account.

The public version of this page — with the download for each release — lives at
<https://mayorana.ch/en/apps/ais-tracing/releases>. It is generated from this
file by `scripts/changelog_to_json.py`, so this file is the only place a
release note is written.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each heading is dated on the day its tag was pushed. Releases that carried only
build or packaging work say so rather than being hidden: the version numbers a
user sees in the update prompt should all be accounted for.

## [0.1.35] - 2026-12-16

### Changed

- Packaging only — no user-visible change.

## [0.1.34] - 2026-12-14

### Changed

- Packaging only — no user-visible change.

## [0.1.33] - 2026-11-27

### Fixed

- Version 0.1.32 had no Windows download: its Windows build failed. This
  release brings the **MCP** button and **Install & restart** to Windows.

## [0.1.32] - 2026-11-26

### Added

- AIS Tracing can be used from Claude Desktop, Claude Code, Codex or VS Code.
  The new **MCP** button, on the welcome screen and in the top bar, adds it
  in one click. Claude can then list your Cosmos DB accounts, sample their
  containers, find the fields that link documents together and follow a
  value through them, as the window does. It only reads: granting the Data
  Reader role and error rules stay in the window.
- The update banner now offers **Install & restart**. AIS Tracing downloads
  the new version, checks it, puts it in place of the one you are running
  and opens it again. A copy that can't replace itself still gets the
  **Download** button.

## [0.1.31] - 2026-10-31

### Changed

- The application now uses the static C runtime on Windows, which means it no
  longer requires the Visual C++ Redistributable to be installed. This reduces
  the size of the installer and ensures the application runs on any Windows PC.

## [0.1.30] - 2026-10-07

### Changed

- The copyright and company information have been updated to reflect the new
  company name, Mayorana.

## [0.1.29] - 2026-10-06

### Added

- AIS Tracing now shares anonymous usage statistics: whether it is installed and
  opened, its version and your operating system. It is on by default; a note at
  the bottom of the window tells you once, and nothing is sent before you have
  seen it. **Turn off** there stops it for good and deletes anything not yet
  sent. Your files, data and accounts are never part of it. It also stays off if
  `DO_NOT_TRACK`, `DISABLE_UPDATE_CHECK` or `MAYORANA_NO_TELEMETRY` is set.

## [0.1.28] - 2026-10-05

### Changed

- Packaging only — no user-visible change.

## [0.1.27] - 2026-09-28

### Changed

- Packaging only — no user-visible change.

## [0.1.26] - 2026-09-25

### Changed

- Packaging only — no user-visible change.

## [0.1.25] - 2026-09-14

### Changed

- Packaging only — no user-visible change.

## [0.1.24] - 2026-09-14

### Added

- A banner at startup for occasional messages from us, such as a request for
  feedback. It is fetched once from mayorana.ch, stays until you dismiss it and
  is not shown again after that. If the notice cannot be fetched, no banner
  appears and startup is not slowed. Setting `DISABLE_UPDATE_CHECK` turns it off
  along with the update check.

## [0.1.23] - 2026-09-09

### Changed

- Packaging only — no user-visible change in the app. The notes for every
  release, with its download, are now published at
  [mayorana.ch/en/apps/ais-tracing/releases](https://mayorana.ch/en/apps/ais-tracing/releases).

## [0.1.22] - 2026-09-05

### Changed

- Error handling and feedback across the scan, trace and account screens: a
  failure says what failed and what to do about it, instead of leaving a view
  empty.
- Long lane names are truncated cleanly rather than pushing the timeline out
  of shape.

### Fixed

- The Windows build script handles cross-compilation correctly, and CI now
  blocks on clippy warnings.

## [0.1.21] - 2026-09-03

### Changed

- CI pipeline only — no user-visible change.

## [0.1.20] - 2026-09-03

### Fixed

- "AIS Tracing" is capitalised the same way in the window title and the
  in-app headers.

## [0.1.19] - 2026-09-02

### Changed

- The update check sends a versioned User-Agent, which is what makes
  per-version adoption visible in the download logs — the number that says how
  many people are still on a build with a bug that is already fixed.

## [0.1.18] - 2026-08-31

### Changed

- Internal: Azure sign-in consolidated into one `start_login` path shared by
  every screen that can trigger it.

## [0.1.17] - 2026-08-31

### Added

- Windows support: a signed installer, the Azure CLI installed for you if it
  is missing, and a Start menu entry.

## [0.1.16] - 2026-08-29

### Added

- The update check resolves the artifact for the platform it is running on, so
  the banner offers the macOS, Windows or Linux build directly instead of the
  download page.

## [0.1.15] - 2026-08-29

### Fixed

- Long lane names and field names wrap instead of overflowing their column.

## [0.1.14] - 2026-08-28

### Added

- Scanning a Cosmos DB account reports why it failed: an expired Azure session
  is named as one, rather than surfacing as an account with no containers.

## [0.1.13] - 2026-08-27

### Changed

- Release safety: the pipeline fails outright when the deploy secrets are
  missing, rather than reporting success for a release nobody can download.

## [0.1.12] - 2026-08-27

### Changed

- Builds are distributed from mayorana.ch instead of GitHub Releases. Every
  release publishes a `latest.json` carrying the `sha256` of each artifact, so
  a download can be verified against a source that does not deliver it.
- Licensed under PolyForm Noncommercial 1.0.0: free for personal, educational
  and non-profit use; commercial use requires a licence.

## [0.1.11] - 2026-08-27

### Fixed

- The macOS binary is signed before packaging and checksummed after, so the
  published `sha256` matches the file you actually download.

## [0.1.10] - 2026-08-27

### Fixed

- The app adopts the login shell's `PATH`, so `az` is found when it is launched
  from Finder rather than from a terminal.

## [0.1.9] - 2026-08-27

### Fixed

- A release started from the Actions UI tags the version it prepared, instead
  of the branch it was dispatched from.

## [0.1.8] - 2026-08-26

### Added

- Multi-window support: several traces open side by side, each in its own
  window.

## [0.1.7] - 2026-08-26

### Fixed

- The release script no longer hangs waiting for a confirmation prompt when it
  runs without a terminal.

## [0.1.6] - 2026-08-25

### Added

- A lightweight update check at startup, with a banner when a newer build is
  available. It reads the manifest published beside the builds, so it keeps
  working regardless of where the source lives.

---

Releases before 0.1.6 predate this file. Their tags remain on
[GitHub](https://github.com/bennekrouf/ais-tracing/releases).
