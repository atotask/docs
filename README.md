# Atotask Docs

Product documentation for Atotask, served at https://docs.atotask.com by GitHub Pages.

## Edit a page

Pages are Markdown files. GitHub builds the site with Jekyll on every push to `main`; there is no build step to run.

- `index.md`: docs home
- `start/`: getting started (SaaS or on-premise, access, help)
- `wimr/`, `flow/`: product guides
- `toolbox/`, `openmaccleaner/`: free tools

Each page starts with front matter:

```yaml
---
title: Page title
lede: One sentence under the title.
---
```

To add a page, create the file and add it to `_data/nav.yml`, which drives the sidebar and the previous/next links.

Styles: `{: .route}` above a numbered list draws it as steps on the A-mark route. A blockquote whose first line is bold is a note; add `{: .warn}` after it for a yellow warning.

## Layout

- `_layouts/doc.html`: page frame (top bar, sidebar, pager, footer)
- `assets/docs.css`: styles, using the same tokens as atotask.com
- `CNAME`: `docs.atotask.com`. DNS is a CNAME record `docs → atotask.github.io.` at Hostinger.
