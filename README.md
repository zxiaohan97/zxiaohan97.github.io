# Xiaohan Zhang

My research, bilingual blog and photography portfolio. Built with [Quarto](https://quarto.org/) and designed for GitHub Pages.

## Local preview

From this directory, run `quarto preview --no-browser`. Open the local URL printed in the terminal. Press Control+C to stop the preview.

For a quick look, open `docs/index.html` in Safari. MathJax needs an internet connection to display formulas.

## Editing

- `index.qmd` contains my profile, selected projects, publication and education.
- `blog.qmd` lists posts by date. Create `posts/<slug>/index.qmd` and use a header like the one below. Set `lang` to `zh-Hans` for Simplified Chinese or `en` for English. Use `$...$` for inline math and `$$...$$` for display math.
- `photography.qmd` groups photographs by subject. Add web-sized exports to `assets/photos/`, then add an image with a caption and alt text. Keep originals and private location metadata outside the repository.
- `assets/Xiaohan-Zhang-Resume.pdf` is the public résumé. Replace it under the same name to keep the download link.
- `_quarto.yml` controls navigation and the footer. `styles.css` controls typography and layout.

```yaml
---
title: "Title of the post"
date: 2026-12-17
lang: en
description: "One sentence for the blog index."
categories: [Mathematics, English]
---
```

## Publishing

Run `quarto render` after editing. Commit the sources and the generated `docs/` directory together. Keep the `.nojekyll` file. GitHub Pages serves the `/docs` folder from the `main` branch through **Settings → Pages → Deploy from a branch**.

A public repository also exposes source files and their history. Keep private notes outside the repository. A post marked `draft: true` is excluded from the published site, but its source is visible if committed.

[Quarto publishing guide](https://quarto.org/docs/publishing/github-pages.html#render-to-docs) · [GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart)
