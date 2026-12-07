# AGENTS.md

Instructions for AI coding agents in this repository. Human contributors: see [CONTRIBUTING.md](CONTRIBUTING.md).

## Project

HACS custom integration `automation_pause`. It pauses any Home Assistant automation for a set time and turns it on again by itself. The pause survives a restart. The integration ships its own card (`custom:automation-pause-card`) and a sidebar dashboard that holds it.

The repository is public on GitHub (`straybiker/HA-Automation-Pause-and-Resume`). `docs/behaviour.md` is the specification. `docs/PLAN.md` is the build plan.

## Map

Integration, `custom_components/automation_pause/`:

| File | Role |
|---|---|
| `manager.py` | All pause rules: turn off and on, timers, the state listener, startup rules, the store, events. No card or dashboard code. |
| `services.py` | The actions `pause` and `resume`: input checks, target expansion, translated errors. |
| `sensor.py` | One sensor on a service device: the pause count, attributes `paused` and `durations`. Pushed, not polled. |
| `notification.py` | A persistent notification when the timer ends a pause (option). |
| `config_flow.py`, `durations.py` | Setup and options; parse and format durations such as `45m` and `2w`. |
| `dashboard.py` | The sidebar dashboard: an own Lovelace panel with an own store and one panel view. |
| `frontend.py` | Serves `frontend/` at `/automation_pause` and adds the loader as an extra module with `?v=<version>`. |
| `logbook.py`, `diagnostics.py` | Logbook lines and the diagnostics download. |

Card, `frontend-src/` (TypeScript, Lit, esbuild, vitest):

- `loader.ts` is what the frontend imports. It imports the card and writes a load failure to the Home Assistant log.
- `automation-pause-card.ts` with `components/` (list, row, dialog, menu). Pure logic, without UI, is in `logic.ts`, so vitest can test it.

## Design constraints

- No helper, script or edit per automation. Every automation with an `id:` can be paused.
- `manager.py` holds all pause rules and no UI code, so the logic can move into the core `automation` integration later.
- Service fields match `automation.turn_off` (`entity_id`, `stop_actions`) plus `duration`.
- The card copies the look of Settings → Automations and uses Home Assistant CSS variables only. It does not use Home Assistant's internal `ha-*` elements. Two exceptions, both defined on every dashboard: `ha-icon` draws an automation's own icon (without it the row shows the robot), and `ha-card` holds the list, so dashboard themes and card-mod style it like any other card.
- The card reads only `hass.states`, `hass.entities` (areas, icons, and the platform that finds the sensor), `hass.callService` and public card APIs. It changes state only through actions.

## Rules

- `docs/behaviour.md` is the specification. Change it, `manager.py` and the tests together.
- Home Assistant code is async. No blocking I/O in the event loop.
- Keep hassfest and the HACS action green. Keep line coverage of the integration at 100 % and `mypy` strict clean.
- Python 3.14. Home Assistant 2026.9 or later (`hacs.json`). CI tests the oldest supported release (`requirements-dev-oldest.txt`) and the newest (`requirements-dev.txt`).
- Comments explain why. Do not write changelog comments. Git is the changelog.
- Never commit secrets, tokens, `.env` files, real entity IDs, host names or screenshots of a real system. The repository is public. Use made-up IDs such as `automation.example` in docs and tests.
- Before every commit, review the documentation (`README.md`, `CONTRIBUTING.md`, `docs/*.md`, `AGENTS.md`) against the change and update what is out of date.
- Keep development notes out of the repository: no dated decisions, commit hashes or conversation history in docs.
- Commit subjects: imperative, sentence case, no prefix.
- Docs and UI text: simple English, short sentences. Dutch translations in the style of the existing `nl.json`.

## Commands

```powershell
pytest -q                       # Windows: static and translation tests; tests/ha is skipped
.\scripts\test-ha.ps1           # full suite in Docker (the HA test harness needs Linux)
.\scripts\test-ha.ps1 -Oldest   # the same with the oldest supported Home Assistant
ruff check .
ruff format --check .
mypy                            # strict typing of the integration (pyproject.toml)
cd frontend-src; npm ci; npm run typecheck; npm run lint; npm test; npm run build
```

- The shell is PowerShell on Windows 11. Test Windows-facing tooling in `pwsh`, not in Git Bash.
- Run one Docker container or image build at a time.
- Run hassfest locally before pushing manifest, strings or icons changes: `docker run --rm -v "<repo>:/github/workspace" ghcr.io/home-assistant/hassfest`.

## Traps

- **Built card files.** `custom_components/automation_pause/frontend/automation-pause-card.js` and `automation-pause-loader.js` are committed, because HACS installs them as they are. Rebuild with `npm run build` after every change in `frontend-src/` and commit them with the source. CI fails when they differ from a fresh build. `.gitattributes` keeps their bytes as esbuild writes them.
- **Translations.** `strings.json` and `translations/en.json` must stay identical. `translations/nl.json` must have the same keys. `tests/test_translations.py` checks both.
- **Releases.** Bump the version in `manifest.json` and `pyproject.toml` together and tag `v<version>`. See CONTRIBUTING.md.
- **Test report.** Every release rebuilds `docs/test-report.md` and `.html` and commits them. Run `.venv\Scripts\python.exe scripts/report/collect.py` (all checks locally; Docker and Node) or `collect.py --ci` (the finished CI run of the pushed HEAD), then `scripts/report/build.py`. Run it on a clean tree, or the report says "with uncommitted changes". Raw results go to `build/report/` (git-ignored). Live results are kept by hand in `docs/live-verification.json`. `tests/test_report.py` fails when the report does not name the manifest version.
- **Screenshots.** The README pictures come from `scripts/screenshot/demo.html` with made-up automations. Redo them with `.\scripts\screenshot\capture.ps1` after `npm run build`. Link images in the README by their full `raw.githubusercontent.com` URL: HACS cannot show relative image paths.
