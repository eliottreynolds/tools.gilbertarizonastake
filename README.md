# tools.gilbertarizonastake.org

Serves **tools.gilbertarizonastake.org** — the index of leader tools for the
Gilbert Arizona Stake, plus one redirect page per tool.

Maintained by Eliott Reynolds, Assistant Stake Clerk — Membership.

## What's here

| Path | What it is |
|---|---|
| `index.html` | The landing page. Cards link to the folders below — never to an application URL. |
| `404.html` | Catches mistyped paths and offers the index. |
| `CNAME` | Claims the custom domain. Leave it alone. |
| `rg/` | → The Rising Generation dashboard |
| `agenda/` | → SPM Agenda |
| `calling/` | → Calling Builder |
| `missionaries/` | → Gilbert Arizona Stake Missionaries |
| `temple/` | → Temple Tracker |

## Changing where a tool points

1. Open that folder's `index.html` here on github.com
2. Click the pencil
3. Change the one `TARGET` line
4. Commit

Live in about a minute. No DNS, no clerk, no broken bookmarks. This is the
entire reason the redirect layer exists: Apps Script deployment URLs change
whenever a script moves accounts, and a raw `/exec` address sitting in nine
bishops' bookmarks is expensive to change.

## Adding a tool

1. New lowercase folder, e.g. `/newsletter/`
2. Copy any existing folder's `index.html` into it
3. Edit the `<h1>`, the `<title>` and the `TARGET` line
4. Add a card to `index.html`, pointing at `/newsletter/`

## Two things that are easy to get wrong

**Paths are case-sensitive.** `/RG` is a 404 when the folder is `/rg`. Keep
folders lowercase.

**An unlisted page is a courtesy, not a control.** Everything here is
static, public and unauthenticated. It grants nothing — every permission
check happens inside the tool after the redirect. Before listing a tool,
ask: if a stranger had this URL, what would they see?

## Related repositories

- **`rg-redirect`** — serves `rg.gilbertarizonastake.org`, the original
  dashboard link. Still live; `tools.../rg` now reaches the same place, so
  either bookmark works.
- **`GilbertStakeTools`** — serves `eliott.click`. Despite the name it holds
  no tools: it carries the Google OAuth consent-screen home and privacy
  pages, the Search Console verification file, and the dashboard favicon.
  Required for sign-in. Not a tools repo.
