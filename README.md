# Barrie Astronomy website

A static site for GitHub Pages with a Jekyll-powered blog. The existing GitHub Actions workflow builds and deploys the site automatically when changes are pushed to `main`.

## Preview the static pages locally

From the repository root, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

This previews the static HTML pages. Jekyll renders the blog during the GitHub Actions deployment when changes are pushed to `main`.

## Write a blog post

Create a Markdown file in `_posts` using the naming format `YYYY-MM-DD-short-title.md`:

```markdown
---
layout: post
title: "Your post title"
date: 2026-12-04 19:00:00 -0500
excerpt: "A short summary for the blog index."
---

Write the post here using Markdown.
```

Commit and push the post to `main`; GitHub Actions will build and publish it. The blog index is at `/blog/`.

The site links to the official Barrie Astronomy website for current event details. Confirm dates and locations there before attending.
