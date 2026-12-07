# labparton.github.io

Academic website of Thomas G. Parton, served by GitHub Pages (Jekyll, no remote theme).

- `index.html`: landing page (research summary, background, selected publications)
- `publications.html`: full list, generated from `_data/publications.yml`
- `_layouts/`, `_includes/`, `assets/css/style.css`: dark theme

**Adding a paper:** add an entry at the top of `_data/publications.yml`. Set `key: true` to also show it under
"Selected publications" on the landing page. "Parton, T. G." is bolded automatically.

**Local preview** (workstation): `~/envs/jekyll` (see `~/envs/README-jekyll.md`).
