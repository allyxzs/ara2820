# Contributing to ARA 2820 — Historian · Archives

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent. Contributions of every size are welcome: a corrected date, a clearer glossary definition, an accessibility fix or a new archive scenario.

## Ground rules
- **Local-first, always.** The page must work from `index.html` with no build step, no account and no network calls. User data stays in `localStorage`; never add analytics, trackers or remote fonts/scripts.
- **i18n parity.** Every user-visible string exists in English, Português (pt-BR) and Español with the same meaning. Facts, quiz questions, checklist items and glossary terms keep identical counts across languages — currently 6 facts, 3 quiz questions, 6 checklist items and 4 terms. If you add one, add it in all three languages in the same change.
- **Historical accuracy.** The Historian's voice means claims are sourced, dates are checkable and interpretation is labelled as interpretation. Cite a reputable source in your pull request for any factual change.
- **Accessibility.** Semantic landmarks, labelled controls, visible focus and full keyboard operation are requirements, not extras.

## Development
1. Open `index.html` in a browser — that is the whole dev environment.
2. Edit, reload, and switch through EN, PT and ES to confirm parity and layout at narrow widths.
3. Run the test suite before committing:

```sh
node tests/run.mjs
```

The tests verify the trilingual content structure and counts. CI runs the same command on every push and pull request, and GitHub Pages deploys `main` automatically.

## Pull requests
- Keep each pull request focused on one change, with a clear title.
- Describe what changed, why, and how you verified it (including the test output).
- Update `CHANGELOG.md` for user-visible changes, and `docs/guide.md` / `examples/scenarios.md` when behaviour or workflows change.
- Do not commit personal research notes, credentials or generated files; `.gitignore` covers the common cases.

## Reporting issues
Include the language in use, browser and version, steps to reproduce, and what you expected. For factual disputes, link the source you believe is correct — in archives work, the citation is the argument.
