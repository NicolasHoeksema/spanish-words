# Azulejo — Spanish Vocab Trainer

A tiny, single-file web app for practicing Spanish vocabulary in both directions
(Dutch → Spanish and Spanish → Dutch). No backend, no build step — just one
HTML file.

- Paste in your own word list (bulk or one at a time)
- Random-direction quiz with accent/case-insensitive checking
- Words you get wrong show up more often (simple weighted repetition)
- Mobile-friendly
- Progress is saved automatically (via Claude's artifact storage when opened
  inside a Claude artifact; see note below if hosting elsewhere)

## Try it locally

Just open `index.html` in any browser. No install needed.

## Host it for free on GitHub Pages (2 minutes)

1. Create a new **public** GitHub repository (e.g. `spanish-words`).
2. Upload `index.html`, `LICENSE`, and this `README.md` to the repo
   (drag-and-drop works fine on github.com, or use `git push`).
3. Go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to `Deploy from a branch`,
   branch `main`, folder `/ (root)`. Save.
5. After a minute, your site is live at:
   `https://<your-github-username>.github.io/spanish-words/`
6. Share that link with your study partner — bookmark it on both phones.

## A note on saved progress

The app saves your word list and stats automatically, using Claude's
artifact storage when available (e.g. previewing inside Claude) and falling
back to the browser's `localStorage` everywhere else, including GitHub
Pages.

**Important:** `localStorage` is per browser, per device — it does not sync
between your phone and your partner's phone. So on GitHub Pages, you'll
each build your own word list locally. Easiest ways around that:

- One of you adds the words and shares the bulk-paste text with the other
  (paste the same list into both devices), or
- Keep using the version inside a Claude artifact when you want a truly
  shared, synced list between the two of you.

## License

MIT — see [LICENSE](LICENSE). Do whatever you like with it.
