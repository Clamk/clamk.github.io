# clamk.github.io — Clem's hub

A personal launchpad: one page that links to my projects.
Live at **https://clamk.github.io/**.

> This site is public (GitHub Pages), but not indexed by search engines (`noindex`).
> Only add projects whose name and description you're happy for anyone with the link to see.

## Files

| File | What it is |
|---|---|
| `index.html` | The page. Plain HTML/CSS/JS, no build step. Reads `projects.json`. |
| `projects.json` | The curated project list — the only file edited day to day. |
| `archive/` | Retired files go here instead of being deleted. |

## Adding a project

Add an entry to the `projects` list in `projects.json`:

```json
{
  "name": "Project name",
  "description": "One line on what it does.",
  "home": "Clamk",
  "links": { "live": "https://…", "repo": "https://…", "docs": "https://…" },
  "status": "active",
  "tags": ["imaging"],
  "pinned": false
}
```

| Field | Required | Values |
|---|---|---|
| `name` | yes | Display name |
| `description` | yes | One line |
| `home` | yes | `Clamk` or `clamk-tools` — projects are grouped by this |
| `links` | yes | Any of `live`, `repo`, `docs`; omit ones that don't exist (e.g. no `repo` for private repos) |
| `status` | yes | `active`, `paused`, or `archived` (archived ones are folded at the bottom) |
| `tags` | no | Short lowercase words; they become the filter buttons |
| `pinned` | no | `true` puts it in the top "Pinned" row |

To retire a project, set `"status": "archived"` rather than deleting the entry.

## Testing locally

Opening `index.html` straight from disk won't load `projects.json` (browsers block it).
Run a tiny local server from this folder instead:

```
python -m http.server
```

then open http://localhost:8000.
