# Open Source Finds

Source for a curated list of open-source projects, built with [MkDocs](https://www.mkdocs.org/) + [Material](https://squidfunk.github.io/mkdocs-material/) and published to GitHub Pages.

The actual content lives in `docs/index.md`.

## Why this exists

I have 500+ starred repos on GitHub, and most of them get lost in that list the moment I star them. This is a curated pass through them (and other finds). Surfacing the lesser-known but genuinely useful projects, not just the popular ones everyone already knows about. Sharing it in case it's useful to others too.

Know a hidden gem that deserves a spot here? Feel free to contribute. Every good find makes this list better for the next person.

## Preview locally

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open `http://127.0.0.1:8000`.

Every push to `main` re-deploys the live site automatically via `.github/workflows/deploy.yml` — no manual `mkdocs gh-deploy` needed.

## Contributing

Found a project that belongs here? Open a PR.

1. Edit `docs/index.md` directly — each entry follows this pattern:

   ```markdown
   **[Project Name](https://github.com/owner/repo)**
   One or two sentences on what it does and what it's an alternative to, if relevant.
   ```
2. Add it under the right heading, or start a new `##` heading if it doesn't fit an existing category.
3. Run `mkdocs serve` locally (see above) to sanity-check formatting before opening the PR.
