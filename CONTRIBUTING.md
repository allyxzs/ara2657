# Contributing to ARA 2657 · Earth Cartographer · Canyons

Thanks for helping improve this local-first, trilingual (EN/PT/ES) earth and climate agent. Contributions of all sizes are welcome: terrain-reading explanations, translation fixes, accessibility improvements, and test coverage.

## Ground rules

- **Local-first, always.** The agent must keep working from a single `index.html` with no account, no server calls, and no tracking. Do not add network requests, external map tiles, CDNs, or analytics — a cartography tool must work offline where there is no signal.
- **Accuracy and safety.** Terrain guidance must never present a map interpretation as a guaranteed route. Keep the verify-before-committing warnings, and respect closures and sensitive cultural or ecological sites in wording.
- **i18n parity.** Every user-facing string exists in English, Portuguese (pt-BR), and Spanish (es). A change that adds or edits a string in one language must update the other two in the same commit, keeping the same keys and meaning. README changes follow the same rule across `README.md`, `README.pt-BR.md`, and `README.es.md`.

## Development

1. Open `index.html` in a modern browser — there is no build step and nothing to install.
2. Make your change, then switch the interface through EN, PT, and ES to check layout and wording in all three.
3. Test with the network disabled to prove the page still works offline.

## Tests

Run the test suite before opening a pull request:

```sh
node tests/run.mjs
```

All checks must pass. If you add a feature, add a matching assertion in `tests/run.mjs` (for example for new i18n keys, required files, or safety copy) so CI stays meaningful. The CI workflow runs exactly this command on Node 20 for every push and pull request.

## Pull requests

- Keep each pull request focused on one topic, with a clear title.
- Describe what changed, why, and how you tested it (including the `node tests/run.mjs` result).
- Note any translation decisions, especially for terrain terms such as contour / curva de nível / curva de nivel and pour-over / queda seca / caída seca.
- Do not commit personal location data, precise sensitive-site coordinates, API keys, or generated files.

## Reporting issues

Include your browser, language setting, the terrain inputs you used (elevations, contour interval, feature type), and what you expected versus what the agent produced. For safety-related reports, mark the issue clearly so it is prioritised.
