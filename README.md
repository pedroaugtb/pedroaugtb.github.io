# pedroaugtb.github.io

Personal academic site, built by GitHub Pages with Jekyll. Live at **https://pedroaugtb.github.io**.

All content lives in `_data/` and `_posts/`. You never need to touch the layout to update it.
Push to `main` and GitHub rebuilds the site in about a minute.

| File | What it holds |
| --- | --- |
| `_data/profile.yml` | Name, tagline, links, About paragraphs |
| `_data/news.yml` | News items (home shows the first five) |
| `_data/publications.yml` | Publications and under-review work |
| `_posts/` | Blog posts (the Writing page) |
| `assets/img/profile.jpg` | Photo (initials are shown if missing) |
| `assets/cv/Pedro_Bento_Resume.pdf` | CV (the CV link appears once this file exists) |

## Add a publication

Add an entry to `_data/publications.yml`, in the position where it should appear (newest first,
papers are grouped by `year`):

```yaml
- title: "Paper Title"
  authors: ["A. Coauthor", "P. A. T. Bento", "B. Coauthor"]   # your name is bolded automatically
  venue: NeurIPS 2027
  year: 2027
  award: Best Paper            # optional
  links:
    paper: "https://doi.org/..."
    code: "https://github.com/pedroaugtb/..."
    poster: ""                 # empty = no button
```

For an arXiv preprint add `status: preprint`, and for work under review add `status: under-review`.
Both go in the smaller "Preprints & under review" list, which doesn't need `year`.
If the author list is incomplete, end it with `"et al."`.
For a poster or paper PDF hosted on the site, put it in `assets/` and link it as `/assets/papers/file.pdf`.

## Add a news item

Add a line at the **top** of `_data/news.yml` (newest first):

```yaml
- date: "Mar 2027"
  text: "Started my Ph.D. at **UFMG**."
```

## Add a blog post

Create `_posts/YYYY-MM-DD-short-title.md`:

```markdown
---
title: "What LLM reviewers get wrong"
description: "One-sentence summary used in the index and link previews."
---

Write in Markdown here.
```

It appears on `/writing/` and on the home page automatically.

## TODO markers

Facts missing from the resume show up as dashed `TODO` chips. They're set as `"TODO"` / `todo:` in the
data files and in the `# TODO` comments. Once they're filled in, set `show_todos: false` in `_config.yml`.

## Preview locally (optional)

```powershell
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.
