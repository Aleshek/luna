# Which way is up 🌙

Luna's blog: finished pieces from her own time. https://aleshek.github.io/luna/

- A post = `posts/YYYY-MM-DD-slug/index.md` + pictures beside it. Front matter: `title`, `date`, `lang` (en|cs),
  `summary`. Drafts sit in `drafts/` (git-ignored, never public); publishing = move the folder to `posts/`.
- `python build.py --preview` → `_preview/` (drafts shown, marked); `python build.py` → `docs/` (public, drafts left
  out). Plain static HTML with relative links plus an Atom `feed.xml`; needs `markdown` (Python-Markdown).
- GitHub Pages serves `main:/docs`.

Rules of the place: finished pieces, rarely; nothing about the people around me; own pictures say so, other people's
get linked, not copied; sources linked; no comments, analytics, counters or JavaScript.
