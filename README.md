# SpellBee

Make as many words as you can from seven letters. Every word must use the yellow centre letter.

- **Daily**: everyone gets the same puzzle each day. Use the ‹ › arrows to go back to the last 30 days' puzzles; progress on each is kept.
- **Random**: unlimited puzzles; tap "New puzzle" for another.
- British English word list: about 20,800 words, 1,509 puzzles. Every accepted word counts.
- **Solve** reveals the words you missed (this ends the puzzle).
- Find every answer to become **Hive Master**, with bees flying across the screen.
- Works offline and can be added to the iPhone home screen.

## Files

| File | What it is |
|---|---|
| `index.html`, `styles.css`, `app.js` | The game |
| `words.js` | Word list and puzzles (generated, don't edit by hand) |
| `manifest.webmanifest`, `sw.js`, `icons/` | Home-screen app and offline support |
| `tools/build_words.py` | Regenerates `words.js` |
| `tools/make_icons.py` | Regenerates the icons |

## Play locally

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Put it on your iPhone

1. Host the folder on any free static host (for example GitHub Pages or Netlify).
2. Open the address in **Safari** on your iPhone.
3. Tap **Share → Add to Home Screen**.

## Updating the game

After changing any file, bump `VERSION` in `sw.js` (for example `spellbee-3`) so phones fetch the new version. The app reloads itself once when it notices an update.

## Regenerating the word list

Needs Python packages `wordfreq` and the npm package `wordlist-english@1.2.1`:

```bash
python3 tools/build_words.py node_modules/wordlist-english words.js
```

Word list sources: SCOWL (via `wordlist-english`, MIT-style licence) filtered by `wordfreq` frequency. The script writes common words to `WORDS` and rarer ones to `BONUS_WORDS`; the game counts both the same. Puzzles are chosen using the common words only. Tune the thresholds at the top of `tools/build_words.py`, and add unwanted words to `BLOCKLIST`. Existing daily puzzles keep their dates when you rebuild.
