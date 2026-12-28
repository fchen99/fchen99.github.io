# fchen99.github.io

Personal website of Feng Chen. GitHub Pages rebuilds it about a minute after each push to `main`.

| To change | Edit |
| --- | --- |
| Photo | Replace `assets/img/profile.jpg` (portrait, 4:5 works best) |
| CV | Replace `assets/cv/Feng_Chen_CV.pdf` (keep the file name) |
| Email, links, job title, "looking for" line | `_config.yml` |
| Homepage introduction | `index.html` |
| Research focus on the homepage | `_data/focus.yml` |
| Figures beside featured papers | `figure` in `_data/publications.yml`, images in `assets/img/papers/` |
| News | `_data/news.yml` |
| Publications (`featured: true` shows one on the homepage) | `_data/publications.yml` |
| Research pages (hidden, see `_data/navigation.yml`) | `research/` |
| Research sub-menu and topic summaries | `_data/research.yml` |
| Which papers a research page lists | `topics` in `_data/publications.yml` |
| Slides on the blog page | `_data/reports.yml` |
| Colors and fonts | `assets/css/style.css` |

## Write a blog post

Add `_posts/YYYY-MM-DD-short-title.md`:

```markdown
---
title: "My title"
description: One sentence shown in the post list.
topic: Power systems
math: true        # only if the post has equations
lang: zh-CN       # only if the post is in Chinese
---
Text here.
```

For equations, use `$$ ... $$` both inline and on their own lines (with a blank line before and after a displayed equation). Write `\vert` instead of `|` inside inline equations.

## Preview locally (optional)

Install Ruby, then run `bundle install` and `bundle exec jekyll serve`, and open http://localhost:4000.
