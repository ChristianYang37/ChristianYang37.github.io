# ChristianYang37.github.io

Source for Chiwun (Christian) Yang's academic homepage at [christianyang37.github.io](https://christianyang37.github.io/).

## Content map

- `_pages/about.md` — biography, research areas, open-source projects, honors, education, experience, and service
- `_papers/<slug>.md` — one record per work, shared by the homepage and the individual abstract pages
- `_layouts/paper.html` and `_includes/paper-*.html` — bibliographic metadata, authors, paper links and BibTeX
- `_config.yml` — site metadata and profile links
- `_data/navigation.yml` — top navigation
- `assets/css/main.scss` — theme imports and homepage-specific styles
- `images/` — profile, icon, and social-preview assets

The `/Blogs/` link points to a separately maintained Hugo blog hosted under the same GitHub Pages domain.

## Local preview

```bash
bundle install
bundle exec jekyll serve --livereload
```

Then open `http://127.0.0.1:4000/`.

## Adding a paper

Copy a similar record in `_papers/`. Keep the filename stable when a preprint is accepted so the URL at `/papers/<slug>/` continues to work. Set `order` for the homepage, use full author names in publication order, and include the complete author-written abstract. The page is generated from front matter, with inline math delimited by dollar signs.

Use the cited year or a full date in `YYYY/MM/DD` for `publication`. For arXiv preprints, use the first submission date, quote the arXiv number, and keep revision dates out of this field. Mark forthcoming work with `accepted: true`. When proceedings appear, update the same record with the official citation, DOI and pages as available. Keep the arXiv link and original submission date. External PDFs use regular links under the [Scholar inclusion guidelines](https://scholar.google.com/intl/en/scholar/inclusion.html#indexing).

## Providing the full text

For a version licensed for sharing, store the unmodified file at `papers/<slug>/paper.pdf` alongside the generated abstract. Set `pdf_version`, `pdf_date` and `pdf_license` together in its record. The template uses the Creative Commons 4.0 license slug and emits a same-directory `citation_pdf_url`. Preserve the original `publication` date. The stable PDF URL should always serve the version named on the page.

For the three hosted preprints, `_data/references/<slug>.json` contains the complete bibliography in paper order. Each entry has authors, year, title, source and an optional URL. Match the actual references against the versioned arXiv HTML and the cited entries in the source bibliography. Skip unused BibTeX entries. On revision, update the PDF, version details and reference list together, then compare the rendered bibliography with that version.

## Update checklist

1. Verify current roles, dates, and programme status before editing biography or experience.
2. Link peer-reviewed papers to official proceedings when available; use arXiv for preprints.
3. Keep unpublished projects, planned experiments, and unverified performance claims off the public site.
4. Run `bundle exec jekyll build` and inspect the generated links before publishing.
5. Update the `Last updated` line in `_pages/about.md` after a meaningful content change.

This site is based on [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io), which incorporates Minimal Mistakes and Academic Pages components under their respective licenses.
