# Workspace

Personal, local-first workspace for tracking career, contests, development projects, learning and certificates.

## Run
Open `index.html` in a modern browser, or serve this folder with `python -m http.server 8000`.
GitHub Pages: Settings → Pages → Deploy from a branch → main / root.

## Features
- Home with computed task counts, deadlines and per-area completion.
- Tasks: create/edit/delete/complete, search and filters.
- Calendar: real month navigation and task deadlines; click a day to add a task.
- Notes and saved HTTP(S) links: create/edit/delete.
- Five management areas, global search (Ctrl+K), mobile navigation, light/dark themes.
- JSON export/import with validation and explicit replacement confirmation.

## Data and security
This is a public static shell, not a private authenticated service. No API, analytics, external script, or user data in the repository. Browser localStorage is not encrypted, is not an access-control boundary, and is not synchronized across devices. Do not store secrets or sensitive personal information. Back up separately. The quick links only navigate when clicked.

## Design provenance
| Source | Applied principle | Implementation / adaptation |
|---|---|---|
| [Linear design refresh](https://linear.app/now/behind-the-latest-design-refresh) | De-emphasize navigation, improve scanning and hierarchy | Quiet sidebar, compact rows, restrained selection; custom adaptation |
| [Primer foundations](https://primer.github.io/design/foundations/) | Color, typography, spacing tokens | GitHub-like neutral colors and blue accent; CSS custom properties, 6px radius, 4/8px spacing rhythm |
| [Primer layout](https://primer.style/product/getting-started/foundations/layout/) | Split navigation/content layout | Persistent sidebar and responsive content pane |
| [Notion personal dashboard](https://www.notion.com/help/guides/personal-work-dashboard) | Bring tasks, tools and context together | Home panels, links, notes and upcoming deadlines |
| [Notion sidebar](https://www.notion.com/help/navigate-with-the-sidebar) | Clear home and task navigation | Grouped navigation by workflow |

This is an implementation derived from design principles, not an exact reproduction or official component-library installation. The Workspace title, exact arrangement, category names, original line icons, and local-first scope are implementation choices, not claims that the source products prescribe them. The initial data is deliberately empty; no fabricated progress or private data is published.

## Scope of v1
No login, server, external integrations, cloud synchronization, automatic contest collection, or public portfolio. This version is a working local-first workspace shell. Future features should be selected based on real usage and verified against references.

## Deployment
GitHub Pages: [official setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
