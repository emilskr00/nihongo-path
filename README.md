# Nihongo path

A Japanese study app built around spaced repetition. It starts with hiragana and katakana and moves on to first words, everyday phrases and beginner (JLPT N5) kanji. The whole app is one HTML file.

- **Lessons** of 5–15 new items at a time, each followed by a short quiz.
- **Reviews** come back after 4 h, 8 h, 1 day, 2 days, 1 week, 2 weeks, 1 month and 4 months. A wrong answer sends an item back a stage or two.
- **Three ways to answer:** type the reading in romaji (a live kana preview shows under the box), pick the meaning from four choices, or **write the character** on a drawing pad and compare it with the correct one.
- **A path of 14 steps in three stages:** kana, then first words and phrases, then kanji and core words. Each step opens once 80% of the step before it is familiar.
- **Audio** for words and phrases, plus a streak, a 14-day activity chart and a progress overview.

Content: 224 kana, 51 hiragana words, 40 katakana loanwords, 30 phrases, 62 core words and 96 kanji.

## Use it with your own Claude (recommended)

Run it as a Claude artifact in your own account. Your progress is then saved privately to your Claude account and syncs to every device where you're signed in to claude.ai.

1. Download [`index.html`](index.html).
2. Give the file to Claude (in claude.ai or Claude Code) and send something like:

   > Publish this file as an artifact called "Nihongo path", unchanged. Give it the `db`, `user` and `tts` capabilities so my progress is saved to my account and it can read Japanese aloud.

3. Open the link Claude gives you. On a phone, add it to your home screen from the browser's share menu.

Your progress is stored under your own user id and only you can see it. If your Claude can't give the page storage, the app still works and saves progress in your browser instead.

## Use it without Claude

Open `index.html` in a browser, or host it on any static host such as GitHub Pages. Progress is saved in that browser only. To move it to another device, use **Backup and restore** at the bottom of the page.

## Customising

- **Open a step early:** add its id to `OPEN_EARLY` in `index.html`, then republish. Ids: `h1` `h2` `h3` (hiragana), `k1`–`k4` (katakana), `w` (first words), `l` (loanwords), `p` (phrases), `v` (core words), `j1`–`j3` (kanji). If you use the Claude artifact, ask Claude to do it.
- **Add content:** the word lists are plain strings near the top of the script (`W`, `LW`, `V`, `J1`–`J3`, `PH`). Entries are separated by `;` and fields by `|`. Progress is keyed by deck id and the Japanese text, so renaming an existing entry resets its progress.

## License

MIT. See [LICENSE](LICENSE).
