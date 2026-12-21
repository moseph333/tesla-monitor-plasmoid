# Tesla Monitor

A KDE Plasma 6 widget that shows a Tesla's status from TeslaMate, the Tesla Fleet API or other sources. `README.md` covers the settings and data sources; `CONTRIBUTING.md` covers contributions.

## Commands
- `make test`: unit tests (Node 18+, Python 3.9+)
- `make lint`: QML syntax, metadata, config schema and tools; skips checks whose tools are missing
- `make build`: builds `dist/tesla-monitor.plasmoid`
- `make install`, then `make reload`: install it and restart Plasma. Only on a Plasma desktop, and only when asked: a reload restarts the whole shell.

## Layout
- `package/contents/ui/`: QML and JavaScript, with the shared logic in `logic.js`. `package/contents/config/`: settings.
- `tools/`: development tools, including `fake-teslamate.sh`. `tests/`: unit tests.

## Rules
- This repository is public. Never commit a VIN, location, token, hostname or private address, in fixtures and screenshots too.
- With `isMask: true`, use `-symbolic` icon names: plain names can resolve to full-colour icons and render as a solid block.
- In a `ShapePath`, `parent` is undefined. Refer to the enclosing Shape by id.
- New QML loads only after a Plasma restart.
- Record changes in `CHANGELOG.md`.
