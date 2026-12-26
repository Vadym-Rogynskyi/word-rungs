# Word Rungs

Climb from one word to another by changing a single letter at a time. Every rung must be a real word.

**Live site:** https://vadym-rogynskyi.github.io/word-rungs/

![Screenshot of Word Rungs](cover.jpg)

## What it does

- Ladders built by searching an 11,000-word graph
- The shortest route is always known, so your score is honest
- Three, four and five letter climbs
- Hints that nudge you one step closer
- Daily climb with a shareable result

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
