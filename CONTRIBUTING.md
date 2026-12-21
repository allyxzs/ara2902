# Contributing to ARA 2902 — Home Chronicler · Kitchen

Thanks for helping this local-first, trilingual (EN/PT/ES) home and everyday agent grow.

## Ground rules
- **Local-first:** the page must work offline from `index.html`, with no account, tracking, remote fonts or network calls. Journals and family recipes never leave the device.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Add all three in the same change and keep the READMEs in sync.
- **Real kitchen content:** prefer concrete chronicling help (meal entries, recipe transcription, memory prompts) over generic filler.

## Before you commit
Run the test suite:

```sh
node tests/run.mjs
```

CI runs the same command on every push and pull request.

## Making changes
- Keep commits small and focused, with a clear message.
- Open `index.html` directly in a browser; there is no build step.
- Mirror guide and scenario changes across EN, PT and ES.
- Never commit a real family journal or recipe card; use invented examples.
