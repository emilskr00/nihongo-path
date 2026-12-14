# Nihongo path

A Japanese study app built around spaced repetition. It starts with hiragana and katakana and moves on to first words, everyday phrases and beginner (JLPT N5) kanji. The whole app is one HTML file.

- **Lessons** of 5–15 new items at a time, each followed by a short quiz.
- **Reviews** come back after 4 h, 8 h, 1 day, 2 days, 1 week, 2 weeks, 1 month and 4 months. A wrong answer sends an item back a stage or two.
- **Three ways to answer:** type the reading in romaji (a live kana preview shows under the box), pick the meaning from four choices, or **write the character** on a drawing pad and compare it with the correct one.
- **A path of 14 steps in three stages:** kana, then first words and phrases, then kanji and core words. Each step opens once 80% of the step before it is familiar.
- **Audio** for words and phrases, plus a streak, a 14-day activity chart and a progress overview.

Content: 224 kana, 51 hiragana words, 40 katakana loanwords, 30 phrases, 62 core words and 96 kanji.

## Setup

There are three ways to run it. Option A is recommended, because your progress syncs across all your devices.

| | Progress saved in | Syncs across devices | Audio |
|---|---|---|---|
| **A. Your own Claude artifact** | Your Claude account | Yes | Claude voice |
| **B. Your own GitHub Pages copy** | That browser | No (use Backup and restore) | Browser voice, if it has a Japanese one |
| **C. Open the file locally** | That browser | No (use Backup and restore) | Browser voice, if it has a Japanese one |

### A. Your own Claude artifact (recommended)

You need a Claude account. Publish your **own** copy instead of opening someone else's shared link, so your progress lives in your account.

**In claude.ai (web, desktop or mobile app)**

1. Download the app file: open [`index.html`](index.html) on GitHub, then click **Download raw file** (the download icon at the top right of the file view). You can also use **Code → Download ZIP** on the repo's front page and unzip it.
2. Start a new chat in Claude and attach `index.html`.
3. Send this message:

   > Publish this file as an artifact called "Nihongo path" without changing it. Give it the `db`, `user` and `tts` capabilities, and `ui` with `claims: "all"`, so my progress is saved privately to my account and it can read Japanese aloud.

4. Open the link Claude gives you, and bookmark it. It's private to you.

**In Claude Code**

1. Clone the repo and open a session in it:
   ```
   git clone https://github.com/emilskr00/nihongo-path.git
   cd nihongo-path
   claude
   ```
2. Say **"Set this app up for me as an artifact."** The repo's `CLAUDE.md` tells Claude exactly how. This needs the Claude artifacts connector to be available in your Claude Code.

**Check that it works:** under the buttons at the top of the page, the status line should read **"Progress synced to your Claude account."** If it says "saved in this browser only", see [Troubleshooting](#troubleshooting).

**On your phone:** sign in to claude.ai with the same account and open the same link.
- **iPhone/iPad (Safari):** tap Share, then **Add to Home Screen**.
- **Android (Chrome):** tap ⋮, then **Add to Home screen**.

### B. Your own GitHub Pages copy (no Claude needed)

1. Click **Fork** at the top of this repo.
2. In your fork, go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, select branch **main** and folder **/ (root)**, then click **Save**.
3. After a minute or two, your copy is live at `https://<your-username>.github.io/nihongo-path/`.

### C. Open the file locally

Download `index.html` as in A1 and double-click it. It opens in your browser and works offline. Without an internet connection it uses your system's fonts instead of the handwriting-style one.

### First steps in the app

- **Already know hiragana?** Press **I already know hiragana**. It's checked again in two days, so anything you've forgotten will come back up.
- Press **Learn** on a step to get 5 new items (5, 10 or 15, set in **Settings**), then take the short quiz.
- Come back when reviews are due. A few minutes every day works best.
- **Typing:** type every kana, so 東京 is `toukyou` and コーヒー is `koohii` or `ko-hi-`. A Japanese keyboard works too.

### Updating to a new version

Download the new `index.html` and ask Claude: *"Republish this file to my Nihongo path artifact, unchanged."* Use the **same** artifact, not a new one, and your progress is kept. With GitHub Pages, click **Sync fork** on your fork.

### Troubleshooting

| Problem | Fix |
|---|---|
| Status line says "saved in this browser only" | The artifact is missing its storage. Ask Claude: *"Give my Nihongo path artifact the `db` and `user` capabilities."* Then reload. |
| Progress is missing on another device | Make sure you're signed in to the **same** Claude account and opening **your own** artifact link, not a copy someone shared. |
| "Sync is slow to answer" or "Could not reach sync" | Your progress is kept in the browser and syncs once the connection is back. Reload the page later. |
| No sound | In a Claude artifact, ask Claude to add the `tts` capability. Elsewhere, the app uses your browser's speech, which needs a Japanese voice installed on your device. |
| Moving progress between copies (for example, GitHub Pages to Claude) | Use **Backup and restore** at the bottom of the page: **Copy progress** in the old copy, then paste it and **Restore** in the new one. |
| A step is locked and you want it now | Steps open at 80% familiar. To open one early, see [Customising](#customising). |

## Customising

- **Open a step early:** add its id to `OPEN_EARLY` in `index.html`, then republish. Ids: `h1` `h2` `h3` (hiragana), `k1`–`k4` (katakana), `w` (first words), `l` (loanwords), `p` (phrases), `v` (core words), `j1`–`j3` (kanji). If you use the Claude artifact, ask Claude to do it.
- **Add content:** the word lists are plain strings near the top of the script (`W`, `LW`, `V`, `J1`–`J3`, `PH`). Entries are separated by `;` and fields by `|`. Progress is keyed by deck id and the Japanese text, so renaming an existing entry resets its progress.

## License

MIT. See [LICENSE](LICENSE).
