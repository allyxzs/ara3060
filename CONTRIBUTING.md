# Contributing to ARA 3060 — Dreamer · Treasures

Thank you for helping the Dreamer grow. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent in a single `index.html`; contributions should keep it that way.

## Ground rules
- **Local-first:** no accounts, no servers, no analytics, no network calls for user text. If a feature needs a backend, it does not belong here.
- **i18n parity:** every user-facing string must exist in English, Português and Español with the same meaning and tone. A change that adds EN text without PT/ES equivalents is incomplete.
- **Single file:** the agent page stays in `index.html`; docs live in `docs/`, examples in `examples/`, tests in `tests/`.
- **Kind tone:** dream content can be personal. Copy should be warm, non-judgmental and clear that this is creative material, not therapy or fortune telling.

## Before you open a pull request
1. Run the tests:
   ```bash
   node tests/run.mjs
   ```
   All checks must pass (CI runs the same command on push and pull requests).
2. Open `index.html` locally and try the three languages; check that switching language keeps your place and that no string is left untranslated.
3. If you changed prompts or scenarios, update `docs/guide.md` and `examples/scenarios.md` in EN, PT and ES summaries.
4. Keep commits small and descriptive (for example: "Add PT/ES strings for guardian prompt").

## What makes a good contribution
- New dream-treasure prompt recipes with a guardian, a price and a journal question.
- Accessibility fixes: focus order, contrast, labels in all three languages.
- Test cases in `tests/run.mjs` that lock in i18n parity or file structure.
- Documentation clarifications in any of the three languages (please mirror them in the other two, or note that translation help is needed).

## Reporting issues
Describe the language, the exact prompt or steps, what you expected and what happened. Never paste private dream journal content you are not comfortable sharing — a paraphrase is enough.
