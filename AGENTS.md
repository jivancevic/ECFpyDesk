# ECFpyDesk

A desktop GUI for symbolic regression: a Python app (customtkinter, MVC) that drives SRM, a C++ program built on ECF. The spec for finishing it is issue #1. Vocabulary is in `GLOSSARY.md`, decisions in `docs/adr/`.

## Layout

- `main.py`, `models/`, `views/`, `controllers/`, `utils/`: the Python app
- `native/ecf/`: vendored ECF 1.6.1, `native/SRM/`: SRM source (ADR 0001)
- `packaging/`: the PyInstaller spec, and the scripts that build a package and smoke-test it. A `v*` tag runs them in `.github/workflows/release.yml`.
- `srm/`: parameter file templates and sample data, and the SRM binary once built (gitignored, see `native/README.md`)

## How work ships

This repo follows `~/.agents/STANDARDS.md` (the loop, the gates, the never-list, `/land`). Below are only this repo's facts.

- **A merge to `main` deploys nothing.** Users get the app only through a tagged release.
- **Post-merge check**: `ci` on `main` is green.
- **Rollback**: a revert PR. A bad release is deleted from GitHub Releases and the previous one stays the latest.
- **Required checks**: `ci` and `ship-review` (branch protection on `main`). `ship-review` is the commit status `/land`'s `merge-guard mark` sets. In `ci`, every code change, on a PR or on `main`, builds and tests on Linux, macOS and Windows (the repo is public, so standard runners cost nothing); a docs-only change (only `docs/` or `*.md`) builds nothing, and `ci` still reports. A draft PR runs no job (each skips, the gate `ci` too); `/land` marks the PR ready after its review, which starts its one run (`~/.agents/STANDARDS.md`, "Drafts run nothing"; public repo, so it saves runs, not money). Packages are built only by a `v*` tag in `release.yml`.
- **UI paths:** `views/**`, `resources/*.png`, `utils/tooltips.py`, `utils/parameters.py` (option labels), `utils/image.py` (icon sizing), `controllers/input.py` (button captions)
- **Visual pages:** this is a desktop app, so open it by hand (`python main.py`): the main window with its Input and Results tabs, the run controls (start, pause, stop), the manual parameter editing mode ("Change Manually"), the file pickers and error dialogs, and the tooltips on both tabs. No login.

## Hard rules

- `srm/mc.txt` stays out of the repo: its origin is unknown.
