# elizabethalexandrov.github.io

Source for Elizabeth Alexandrov's quantitative finance site, built with [Quarto](https://quarto.org).

## Write a new article
1. Copy `articles/_template/` to `articles/<short-slug>/`.
2. Edit `index.qmd` (keep `draft: true` while writing).
3. Preview locally: `quarto preview`.
4. Go through `PUBLISHING_CHECKLIST.md`, remove `draft: true`, then commit and push.

## Local setup (Windows)
1. Install Quarto: https://quarto.org/docs/get-started/
2. `python -m venv .venv` then `.venv\Scripts\activate`
3. `pip install -r requirements.txt`
4. `quarto preview`

Articles with Python code are rendered on your computer; `freeze: auto` saves the results in `_freeze/`,
so commit that folder and the GitHub Action can publish without running Python.

## Publishing
Pushing to `main` runs `.github/workflows/publish.yml`, which renders the site into the `gh-pages` branch.
One-time setup: in the repository's Settings > Pages, set Source to "Deploy from a branch", branch `gh-pages`.
GitHub Pages on a free account needs the repository to be public.

## Custom domain
After buying the domain, add a `CNAME` file containing it (for example `alexandrov314.com`) to the repository root,
list it under `resources:` in `_quarto.yml`, and set the domain's DNS as described in
https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
