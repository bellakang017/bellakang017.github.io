# bellakang017.github.io

Bella Kang's academic website, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme (v1) in a plum accent.

## Where things live

| To change… | Edit |
| --- | --- |
| Bio, photo caption, "Outside the lab" line and photo | `_pages/about.md` (`outside:` in the front matter) |
| Icons under the name | `_data/socials.yml` |
| Research theme columns on the home page | `_data/themes.yml` |
| Optional "selected research" list (off by default) | `_bibliography/papers.bib`; turn on with `selected_papers: true` in `_pages/about.md` |
| Research notes (one page each) | `_projects/verification.md`, `networks.md` |
| Research index page and collaborative research text | `_pages/research.md` |
| Experiences page (logo + short roles) | `_pages/experiences.md`; roles come from `_data/cv.yml`; logos in `assets/img/logos/` |
| Teaching page | `_pages/teaching.md` |
| CV page | `_data/cv.yml`; the PDF is `assets/pdf/Bella-Kang-Academic-CV.pdf` |
| Accent color, serif headings, plum top band | top of `_sass/_custom.scss` |
| Name, site description, URL | `_config.yml` |

Images go in `assets/img/`. The interactive network is `_pages/network-explorer.md`.
`iwg-handout-v10.html` is the workshop handout, kept at its old address.

## Deploy (GitHub Pages)

The site is built by GitHub Actions (`.github/workflows/deploy.yml`) and published to the `gh-pages` branch.

1. Push this folder to the `main` branch of the repo `bellakang017/bellakang017.github.io`.
2. Repo **Settings → Actions → General → Workflow permissions**: choose **Read and write permissions**, Save.
3. Open the **Actions** tab and wait for **Deploy site** to finish (about 3–5 minutes). It creates a `gh-pages` branch.
4. Repo **Settings → Pages → Build and deployment**: Source **Deploy from a branch**, Branch **gh-pages**, folder **/ (root)**, Save.
5. After a minute or two, the site is live at https://bellakang017.github.io/.

Every later push to `main` rebuilds the site automatically.

## Preview locally (optional)

```bash
bundle install
LANG=C.UTF-8 bundle exec jekyll serve   # then open http://localhost:4000
```
