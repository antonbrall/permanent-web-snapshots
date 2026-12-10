# Permanent Web Snapshots

This project is dedicated to the preservation of web content, ensuring its permanence for use in my Obsidian notes. It leverages the power of Jekyll, a static site generator, for building the website, and bun/postcss/tailwind for styling.

## Deploying

The site deploys on Netlify (Ubuntu 24.04 "Noble" build image). Build settings live in `netlify.toml`; the Ruby and Node versions come from `.ruby-version` and `.nvmrc`.

## Adding snapshots with SingleFile

SingleFile uploads straight into the `snapshots/` folder on `main`, so no extra step is needed to move files. In SingleFile's options, under *File name*, set the template to:

```
snapshots/%if-empty<%replace<{page-title}| |_>|No title>_{datetime-iso}.{filename-extension}
```

Every upload is a commit to `main`, which triggers a new Netlify deploy.

Never commit the exported SingleFile settings file: it contains the GitHub token.

## Local development

To compile CSS with Bun:

```bash
bun install
bun run build-css
```

To run Jekyll locally:

```bash
bundle install
bundle exec jekyll serve -w
```
