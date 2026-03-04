# Academic Website Template (Static)

This repository is a reusable static website template for personal or academic profiles.

It includes sections for:

- Home / Hero
- Research (filterable papers)
- Talks
- Teaching (course cards + generated course pages)
- Team
- About
- Blog (Markdown-driven)

## Project Structure

- `content/research/papers.json`: source of truth for research items
- `content/teaching/courses.json`: source of truth for teaching cards/pages
- `content/blog/*.md`: markdown blog posts
- `scripts/templates/**/*.j2`: page and partial templates
- `scripts/site_build/*.py`: static-site generator logic
- `scripts/build_site.py`: build entrypoint
- `assets/placeholders/avatar.svg`: default profile image placeholder
- `assets/placeholders/document-placeholder.pdf`: single placeholder PDF target

## Placeholder Policy (PDFs)

This template uses a single placeholder document for all PDF links:

- `assets/placeholders/document-placeholder.pdf`

When customizing, you can either:

1. Keep a single shared document path, or
2. Replace links with your own per-document files.

## Build

Create a virtual environment and install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Build the site:

```bash
python3 scripts/build_site.py
```

Generated output:

- `index.html`
- `blogs/*.html`
- `teaching/*.html`

## Google Analytics

The template default GA measurement ID is a placeholder:

- `G-XXXXXXXXXX`

Set a real ID with:

```bash
export SITE_GA_MEASUREMENT_ID=G-YYYYYYYYYY
python3 scripts/build_site.py
```

If `SITE_GA_MEASUREMENT_ID` is unset, analytics stays disabled by default behavior for the placeholder value.

## Deployment (GitHub Pages)

GitHub Actions workflow:

- `.github/workflows/pages.yml`

It builds with `python3 scripts/build_site.py`, then publishes `_site/` containing:

- `assets/`
- `blogs/`
- `teaching/`
- `css/`
- `js/`
- `index.html`

## Personalization Checklist

Before publishing your own site:

1. Replace placeholder identity in templates:
   - `scripts/templates/pages/home.html.j2`
   - `scripts/templates/partials/nav.html.j2`
   - `scripts/templates/partials/footer.html.j2`
2. Replace content data:
   - `content/research/papers.json`
   - `content/teaching/courses.json`
   - `content/blog/*.md`
3. Replace media assets:
   - `assets/placeholders/avatar.svg` (or update image paths)
   - `assets/placeholders/document-placeholder.pdf` (or update document links)
4. Set your own analytics ID via `SITE_GA_MEASUREMENT_ID` (optional)
5. Run a full local build and verify pages render correctly on mobile and desktop.

## Local Preview

From repository root:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.
