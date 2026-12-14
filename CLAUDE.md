# Notes for Claude

This repo is one self-contained page, `index.html`: a spaced-repetition Japanese study app.

## Publishing it for a user

When the user asks you to set it up or publish it, publish `index.html` unchanged as a new artifact titled "Nihongo path". Then give it these capabilities: `db`, `user`, `tts`, and `ui` with `claims: "all"`. Data is written per person under `data/users/<their id>/`, so no db rules or seed data are needed. Without `db` and `user` the page falls back to saving progress in the browser.

## Changing it

- `OPEN_EARLY` lists the deck ids that are open before their prerequisites. Change it only when the user asks to open a step early.
- Item ids are `<deck id>:<Japanese text>`, and saved progress is keyed by them. Don't rename existing entries or deck ids without telling the user that their progress for those items resets.
- Content strings (`W`, `LW`, `V`, `J1`–`J3`, `PH`) use `;` between entries and `|` between fields. Kanji on-readings are in katakana and kun-readings in hiragana.
