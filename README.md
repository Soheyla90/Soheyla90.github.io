# Soheyla Feyzbakhsh: academic website

Personal academic website built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll) and published at https://soheyla90.github.io.

## Where to edit things

| What                   | File                                     |
| ---------------------- | ---------------------------------------- |
| Bio, research interests, sidebar info | `_pages/about.md`         |
| Publications (BibTeX)  | `_bibliography/papers.bib` (`selected = {true}` puts a paper on the home page) |
| News                   | `_news/*.md` (one file per item)         |
| CV                     | `_data/cv.yml`, PDF link in `_pages/cv.md` |
| Research team          | `_pages/research-team.md`                |
| Teaching               | `_pages/teaching.md`                     |
| Profile photo          | add `assets/img/prof_pic.jpg`, then set `image: prof_pic.jpg` in `_pages/about.md` |
| Email / social links   | `_data/socials.yml`                      |
| Site name, URL, theme  | `_config.yml`                            |

Every push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch.

## Local preview

```bash
bundle install && npm ci
bundle exec jekyll serve   # http://localhost:4000
```

Template documentation is in `docs/`.
