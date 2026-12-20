# Contributing to ARA 2748 — Fauna Guide · Bees

Thank you for improving this local-first, trilingual (EN/PT/ES) bee Fauna Guide agent. Contributions should help guides lead safe, inclusive walks where people notice and respect bees.

## Before you change anything
- Open `index.html` and try English, Portuguese and Spanish.
- Read `docs/guide.md` and `examples/scenarios.md`: route scouting, flight-line positioning, three confident identifications, question-led stops and accessible formats are the core workflow.
- Keep it local-first: no accounts, trackers, analytics, external fonts or network calls for core features. Group notes stay on the guide's device unless deliberately shared.

## Making a change
1. One focused change per commit/pull request.
2. **i18n parity is mandatory.** Any user-visible string changed in one language must change in all three (EN, PT-BR, ES) in the same change, including the three READMEs and take-home summaries.
3. Prefer plain HTML/CSS/JavaScript already used; no new dependencies or build steps.
4. Guide honesty: label illustrative walks as examples, keep identification certainty accurate, and never promise sightings.
5. Safety and inclusion first: sting-allergy wording, no catching/feeding bees, coarse nest locations, step-free and seated options, large-print alternatives.

## Tests
Run before submitting:

```bash
node tests/run.mjs
```

All checks must pass; they verify required files (including `docs/banner.svg`, `tests/run.mjs`), trilingual content and page structure. Extend `tests/run.mjs` in the same change if you add required files or language strings.

## Commit messages and issues
Short imperative summaries, e.g. `Add seated-stop script for garden tours`. For content corrections, cite the identification trait or safety point involved. For bugs, give browser, language, steps, expected and actual behaviour.
