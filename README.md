# Hot Wheels — project page

Static project page for *Hot Wheels: Semantic Image Search — A Multimodal Archive Companion*.
Styled after the DreamBooth project page (Ruiz et al.).

## Publishing on GitHub Pages

1. Create a new public repo on GitHub (any name — `hot-wheels` works).
2. Copy the contents of this folder (`index.html`, `README.md`, and the `images/` directory) into the repo root.
3. `git add . && git commit -m "initial site" && git push`
4. In the repo settings, go to **Pages** → **Build and deployment** → **Source: Deploy from a branch** → pick `main` and `/ (root)`.
5. Give it a minute. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## What to update before going live

Open `index.html` and replace the following placeholders:

- **Your name & profile link** — currently `<a href="#">Nick</a>` in the `.authors` block.
- **Code link** — currently `https://github.com/`. Point it at the repo where your Colab notebook lives (or the notebook itself).
- **Report (PDF) link** — currently `#`. Either upload `Seeing_Machines.pdf` into the repo and link to it, or drop the button entirely.
- **BibTeX** — update the `howpublished` URL and any co-authors.
- **Acknowledgements** — edit / expand as you like.

Everything else (text, images, tables) is pulled from your report.

## Files

- `index.html` — the whole page. Self-contained, no build step. Only external dependency is Google Fonts (loaded via `<link>`); the page works fine offline too, just falls back to system fonts.
- `images/` — 25 screenshots extracted from your report PDF, renamed to match their query context.
