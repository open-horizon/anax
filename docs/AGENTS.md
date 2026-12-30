# Documentation Publishing Workflow for the anax repository

## Source of Truth

Edit documentation only in this repository:

- **`docs/`** — staged by the docs portal at `/docs/anax/docs/`
- **`agent-install/README.md`** — staged by the docs portal as `/docs/anax/docs/overview.md`

## Publishing (Pull-at-Build)

The [open-horizon.github.io](https://github.com/open-horizon/open-horizon.github.io) MkDocs Material portal **pulls** this repository's `docs/` tree and `agent-install/README.md` at docs build time. This repository does **not** push docs back to `open-horizon.github.io`.

Do **not** document or reintroduce push-based CopyDocs / `andstor/copycat-action` workflows (such as the retired `copydocs.yml` or `copyagentreadme.yml`).

## YAML Front Matter Rules

The portal builds the left navigation sidebar from front matter across first-party and staged child-repo pages:

| Keep | Drop (unused by MkDocs / portal) |
| --- | --- |
| `title` (nav label) | `layout` |
| `parent` (nav hierarchy) | `has_children` |
| `nav_order` (nav order) | `has_toc` |
| Optional: `description`, `copyright`, `years`, `lastupdated` | |

Do **not** add `repo_url`, `repo_name`, `repo_stars`, or `repo_forks` in source files — the portal injects those at build time.

## Markdown Guidelines

- Write plain, MkDocs Material–friendly Markdown.
- Do **not** use Jekyll Liquid placeholders (e.g., `{{site.data.keyword.*}}`), Liquid tags (e.g., `{% include ... %}`, `{% raw %}`), or Kramdown attribute markers (e.g., `{: codeblock}`, `{: #id}`, `{:target="_blank"}`).
- **Exception for custom heading IDs:** Where an existing custom heading ID differs from the slug MkDocs generates from the heading text (and other pages link to it, such as `managed_workloads/#edge-service-vars`), preserve the anchor with an explicit HTML anchor tag (for example, `<a id="edge-service-vars"></a>`) directly beside or above the heading.
- Prefer relative links that work inside this repository's `docs/` tree.
