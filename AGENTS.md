# AGENTS.md — Lifeline

Part of **Ownline Labs** — local-first apps you actually own.

## Overview
Self-hosted nutrition, weight, and workout tracker with label scanning, guided workouts, and optional AI Coach.

- **Backend:** `server.py` (standard-library Python only, default port `8420`), `workout_guide.py`
- **Frontend:** `static/index.html`, `static/workout-guide.js`, `static/workout-guide.css`, `static/zxing.min.js`, exercise assets in `static/exercises/`
- **Metadata & release notes:** `version.json`, `WHATS-NEW.md`
- **Installers:** `install.sh` (Linux), `install-windows.ps1` / `Install-Lifeline.bat` (Windows), `Dockerfile` / `docker-compose.yml` (Docker), `generate-cert.sh` (local TLS)
- **Gallery:** `docs/index.html` (`https://ownlinelabs.github.io/lifeline/`)

## Core Rules
- **Zero third-party Python dependencies.** Stick strictly to the Python standard library.
- **Keep frontend assets self-contained.** Do not introduce a Node build step or mandatory cloud/CDN dependencies.
- **Grounded math.** Perform all calorie, macro, and target calculations deterministically in code; never let an AI model invent numbers.
- **Update notes & versioning.** When shipping user-facing features or fixes, update `version.json` and `WHATS-NEW.md` to match.
- **Org links:** Point repo, raw installer, update repo (`LIFELINE_UPDATE_REPO`), and GitHub Pages URLs to `ownlinelabs`.

## Verification
Run the smoke tests before committing:

```bash
python3 -m unittest discover -s tests -v
```
