# clamk.github.io — Clem's hub

A personal launchpad: one page that links to my projects.
Live at **https://clamk.github.io/**.

> This site is public (GitHub Pages), but not indexed by search engines (`noindex`).
> Only add projects whose name and description you're happy for anyone with the link to see.

## Files

| File | What it is |
|---|---|
| `index.html` | The page ("Morning frost" design; "Night frost" in dark mode). Plain HTML/CSS/JS, no build step. Reads `projects.json`. Has a "+ New repository" button (opens github.com/new). |
| `projects.json` | The curated project list — the only file edited day to day. |
| `archive/` | Retired files go here instead of being deleted. |

## Adding a project

Add an entry to the `projects` list in `projects.json`:

```json
{
  "name": "Project name",
  "symbol": "Pn",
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
| `symbol` | no | Two letters shown on the tile, e.g. `Ss`. Defaults to the initials of the name |
| `description` | yes | One line |
| `home` | yes | `Clamk` or `clamk-tools` (kept for reference; not shown on the page) |
| `links` | yes | Any of `live`, `repo`, `docs`. The card opens `live` (else `repo`); a small "code" link shows when `repo` differs. Omit `repo` for private repos |
| `status` | yes | `active`, `paused`, or `archived` (archived ones are folded at the bottom) |
| `tags` | no | Short lowercase words (not shown yet; kept for future search/filtering) |
| `pinned` | no | `true` lists it first |

To retire a project, set `"status": "archived"` rather than deleting the entry.

## Testing locally

Opening `index.html` straight from disk won't load `projects.json` (browsers block it).
Run a tiny local server from this folder instead:

```
python -m http.server
```

then open http://localhost:8000.
