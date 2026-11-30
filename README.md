# jdromerom.github.io

Personal website of **Juan Romero**, Senior Data Scientist (AI for Science) at Equinor: <https://jdromerom.github.io>

Built with [Hugo](https://gohugo.io) and the [Hugo Blox](https://hugoblox.com) academic CV template, and deployed to GitHub Pages by `.github/workflows/deploy.yml` on every push to `main`.

## Where things live

| What | Where |
| --- | --- |
| Bio, role, social links, education, experience (with company logos), awards | `content/authors/admin/_index.md` |
| Company logos for the Experience timeline (square PNGs, transparent background) | `assets/media/logos/` |
| Homepage sections (skills, open-source software, section order) | `content/_index.md` |
| Publications (one folder per paper: `index.md`, `cite.bib`, optional `featured.jpg`) | `content/publication/` |
| CV download | `static/uploads/resume.pdf` |
| Navigation menu | `config/_default/menus.yaml` |
| Site settings (SEO, navbar, footer) | `config/_default/params.yaml` |
| Custom styles | `assets/css/custom.css` |
| Custom templates: `paper-card` view, `skill-groups`, `repo-cards`, `resume-list`, `resume-experience` blocks | `layouts/_partials/` |
| Link-preview image (1200×630) | `assets/media/sharing.jpg` |

### Adding a publication

Create `content/publication/<slug>/index.md` (copy an existing paper) and a `cite.bib`. Use `admin` in `authors` for your own name so it is highlighted. Set `featured: true` with a one-line `summary` and a 16:9 `featured.jpg` to show it under *Selected Publications*.

`publications.bib` is kept as a BibTeX record. The *Import Publications From Bibtex* workflow can generate pages from it, but it only runs when started manually from the Actions tab.

## Local preview

Requires Hugo extended (see `hugoblox.yaml` for the version), Go, and Node.js with pnpm.

```bash
pnpm install
hugo server
```
