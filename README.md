# Soheyla Feyzbakhsh: academic website

Personal academic website built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll) and published at https://soheyla90.github.io.

## Where to edit things

| What                   | File                                     |
| ---------------------- | ---------------------------------------- |
| Home page (title, research interests, grants, honours) | `_pages/about.md` |
| Publications (BibTeX)  | `_bibliography/papers.bib` (`selected = {true}` puts a paper on the home page) |
| Short bio              | `_pages/bio.md`                          |
| Travel (upcoming and past) | `_pages/travel.md`                   |
| Research team (photos in `assets/img/team/`) | `_pages/research-team.md` |
| Teaching               | `_pages/teaching.md`                     |
| Research visits        | `_pages/research-visits.md`              |
| Seminars at Imperial   | `_pages/seminars.md`                     |
| Conference organisation| `_pages/organisation.md`                 |
| Outreach               | `_pages/outreach.md`                     |
| ☰ menu (which pages)   | `_pages/more.md`                         |
| Profile photo          | `assets/img/prof_pic.jpg`                |
| Email / social links   | `_data/socials.yml`                      |
| Site name, URL, theme  | `_config.yml`                            |

The deploy workflow (`.github/workflows/deploy.yml`) only runs when started by hand from the Actions tab, so pushing to `main` does not publish anything.

## Local preview

```bash
bundle install && npm ci
bundle exec jekyll serve   # http://localhost:4000
```

Template documentation is in `docs/`.
