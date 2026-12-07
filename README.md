# zbzhu99.github.io

Personal academic homepage of **Zhengbang Zhu**, built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme (v1.x).

## Where things live

| What                         | File                                                                                   |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| Bio, title, portrait         | `_pages/about.md` (front matter `hero:` + body)                                        |
| Home page layout             | `_layouts/home.liquid`                                                                 |
| Experience timeline          | `_data/experience.yml`                                                                 |
| Reviewing service            | `_data/service.yml`                                                                    |
| Publications                 | `_bibliography/papers.bib` (`selected = {true}` → home page, `tldr = {...}` → one-liner on home) |
| Venue badge links            | `_data/venues.yml`                                                                     |
| Social links                 | `_data/socials.yml`                                                                    |
| Site settings                | `_config.yml`                                                                          |
| Styling                      | `_sass/_custom.scss` (loaded by `assets/css/main.scss`)                                |
| Favicon / portrait           | `assets/img/favicon.svg`, `assets/img/prof_pic.jpg`                                    |

## Local overrides of theme files

These shadow files from the `al_folio_core` gem and are tracked in `.al-folio-overrides.yml`:

- `assets/css/main.scss`: upstream file plus `@use "custom";`
- `_layouts/bib.liquid`: upstream file plus a small block that never truncates the author list before my own name
- `_includes/hook/bib.liquid` is an official hook (not an override); it renders the TL;DR on the home page

After bumping gem versions, run `bundle exec al-folio upgrade overrides audit` and re-apply the small changes if upstream changed.

## Local preview

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the site in GitHub Actions (al-folio needs plugins that the built-in GitHub Pages builder does not support) and pushes the output to the `gh-pages` branch.
The workflow declares `permissions: contents: write`, so no repository setting change is needed for personal repos.
After the first successful run, set **Settings → Pages → Source** to the `gh-pages` branch.
