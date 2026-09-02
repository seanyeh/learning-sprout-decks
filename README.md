# learning-sprout-decks

A **deck repo** for [Learning Sprout](https://github.com/seanyeh/learning-sprout) —
a test/example set of flashcard decks, kept separate from the app.

## How to use

In the Learning Sprout app: **⚙ Settings → Deck source → A public GitHub repo**, then:

| Field | Value |
|---|---|
| Owner | `seanyeh` |
| Repository | `learning-sprout-decks` |
| Branch | `main` |
| Folder path | `decks` |

Click **Verify & save**. The app will load the decks below over
`raw.githubusercontent.com` — no auth needed for a public repo.

## Decks

- **greek-alphabet** — Greek letters and their names
- **elements** — chemical element symbols → names
- **korean-vocab-core** — 657 high-frequency Korean words, English → Hangul + romanization,
  with etymology notes (hanja for Sino-Korean, source language for loanwords)

## Format

`decks/index.json` is a JSON array of deck ids. Each deck is `decks/<id>.json`:

```json
{
  "id": "greek-alphabet",
  "name": "Greek Alphabet",
  "description": "Greek letters and their names",
  "cards": [
    { "id": "gr-alpha", "front": "α", "back": "alpha", "tags": ["lowercase"] }
  ]
}
```

Each `cards[].id` is **stable and permanent** — your study progress is keyed to it,
so you can freely edit `front`/`back`, reorder, or have an agent rewrite a deck
without losing history. Just never change or reuse an existing id.

To add a deck: add `decks/<id>.json` and append its id to `decks/index.json`.
