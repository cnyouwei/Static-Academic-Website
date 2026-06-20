# Static Academic Website Template

A small, data-driven static site for a personal or academic website: all content
lives in JSON (and markdown for blog posts), and one command renders the whole
website. Everything shipped here is placeholder content — replace it with your own.

```
python3 build.py        # one click: full website in dist/
```

## How it works

```
data/*.json + data/blog/*.md ──► builder/ (load → validate → render → verify) ──► dist/
```

| Path | What it is |
| --- | --- |
| `data/profile.json` | Name, titles, links, bio, education, research interests, GA id |
| `data/papers.json` | Every paper: authors, venue, volume/pages, status, abstract, links |
| `data/talks.json` | Conference and invited talks |
| `data/teaching.json` | Course cards + published course pages |
| `data/team.json` | Current and former students |
| `data/blog/*.md` | Blog posts (markdown with front matter) |
| `templates/site/` | Jinja2 HTML templates (base + pages + partials) |
| `builder/` | The generator: `data.py` (load/validate), `site.py` (render), `checks.py` (verify) |
| `static/` | CSS + JS copied verbatim into `dist/` |
| `assets/` | PDFs, avatar, downloadable materials (copied into `dist/assets/`) |
| `dist/` | Build output (gitignored) |
| `CV.tex` / `CV.pdf` | The CV, maintained by hand; the committed PDF is copied into `dist/` |

The bundled `assets/placeholders/` holds a generic avatar (`avatar.svg`) and a
generic PDF (`document-placeholder.pdf`) that every placeholder link points at.
Swap these for your own files and update the paths in `data/`.

## Setup (once)

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Everyday commands

```bash
python3 build.py            # build the website + run all checks
python3 build.py --serve    # build, then preview at http://localhost:8000
```

Every build validates the data first (missing fields, broken local links,
duplicate ids fail loudly) and verifies the output afterwards (every paper
present on the page, every local link resolving inside `dist/`).

## Common edits

**Set up your profile** — edit `data/profile.json` (name, title, email, links,
bio, education, research interests). Set `site.ga_id` to your Google Analytics
measurement id, or leave the `G-XXXXXXXXXX` placeholder to disable analytics.

**Add a paper** — append an entry to `data/papers.json`:

```jsonc
{
  "id": "short-unique-slug",
  "type": "working",            // working | journal | conference | thesis
  "year": 2026,
  "title": "Paper Title",
  "topic": "Your Topic",        // used for the topic filter
  "authors": ["Coauthor Name", "Your Name"],
  "status": "Under review",     // working papers only
  // for publications instead of status:
  // "venue": "Journal Name", "volume": "74", "number": "2", "pages": "1-20",
  "selected": false,            // true => appears in Home "Selected Papers"
  "abstract": "...",            // inline math with $...$ is fine
  "links": [{ "label": "arXiv", "url": "https://arxiv.org/abs/..." }]
}
```

Your own name(s) listed in `highlight_authors` are wrapped so they stand out in
author lists. Optional authorship metadata: `student_authors`, `alphabetical`,
`corresponding`.

**Add a blog post** — create `data/blog/YYYY-MM-DD-slug.md`:

```md
---
title: My New Note
slug: my-new-note
date: 2026-02-10
eyebrow: Research Notes
summary: One-sentence summary shown on the homepage.
tags: [topic-one, topic-two]
---

Markdown body. Math ($x^2$), code fences, tables, and ```mermaid blocks all work.
```

**Add/maintain a course** — edit `data/teaching.json`. `published: true`
generates `teaching/<slug>.html`; `false` shows a Coming Soon card.

**Talks** — edit `data/talks.json` (`by_coauthor: true` renders the `*` mark).

**Students** — edit `data/team.json` (`status: current|former`; former students
support `thesis` and `placement`).

**Update the CV** — edit `CV.tex`, compile it however you like (e.g.
`latexmk -pdf CV.tex`), and commit the refreshed `CV.pdf`. The build copies the
committed PDF into `dist/CV.pdf`, which the hero "CV" chip links to.

## Deployment

Build with `python3 build.py` and deploy the generated `dist/` directory to any
static host (GitHub Pages, Netlify, etc.). Public URLs: `/index.html`,
`/blogs/<slug>.html`, `/teaching/<slug>.html`, `/assets/...`, `/CV.pdf`.

Analytics: the GA measurement id lives in `data/profile.json` (`site.ga_id`) and
can be overridden with the `SITE_GA_MEASUREMENT_ID` env var. The placeholder
`G-XXXXXXXXXX` (and `localhost`) disables the analytics snippet automatically.

## Design notes

- Styling lives in a single `static/css/site.css`, organized by design tokens
  (light + dark themes) → base → components → sections. Only widely-supported
  CSS is used; `backdrop-filter` is a progressive enhancement behind
  `@supports`, so the site renders consistently on Safari/Firefox/Chrome/mobile.
- JavaScript is dependency-free and page-scoped: `static/js/site.js` (theme,
  nav, scrollspy, analytics) plus `js/pages/research.js` (filters, search,
  topic grouping, lazy MathJax) and `js/pages/blog_post.js` (TOC highlight,
  copy buttons, Mermaid, highlight.js — all lazy-loaded only when needed).
- Theme preference is stored in `localStorage` under `site-theme` and
  `site-theme-source`.
