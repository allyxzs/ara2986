# Contributing to ARA 2986 — Organizer · Music at Home

Thanks for helping the Organizer keep music at home calm and findable.

## Local-first principles
- Works offline from `index.html`; no accounts, no tracking, no required network calls.
- Library notes, room maps, shelves and routines stay in browser storage on the device.
- No analytics, remote fonts or third-party scripts without a local fallback.

## Run the tests
```sh
node tests/run.mjs
```
Tests must pass before and after your change. Add a check in `tests/run.mjs` for new strings or organizing rules (shelves, room rules, routines).

## i18n parity (EN / PT / ES)
- Every user-facing string in English, Português (pt-BR) and Español.
- Keep `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` in sync: same sections, same meaning, natural wording.

## Making changes
1. Keep changes specific to the Organizer: shelves, rooms, speakers, routines, queue hygiene.
2. Test offline; verify language switching, saved routines and room rules.
3. Run `node tests/run.mjs`; describe the household friction you removed and the i18n updates.

## Accessibility
Keyboard navigation, visible focus, contrast, and volume rules that respect sleepers and neighbours are part of done.
