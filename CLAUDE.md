# UUeird — Claude Code Guidelines

## Branch & PR Workflow

- All work happens on `dev` or a feature branch cut from `dev`
- `main` is the production branch — merges to `main` trigger a GitHub Pages deploy
- Open PRs in **draft mode** by default: `gh pr create --draft --base main`
- Tests run locally, not on PRs: once `npm test` passes on the pushed commit, mark the PR ready with `gh pr ready`
- For risky changes such as dependency upgrades, also run the suite in CI: `gh workflow run test.yml --ref <branch>`
- Never push directly to `main`

## Plan Board

- The plan lives on the tada board `uueird` (https://app.tada-ai.app), read and edited via the `tada` MCP server in `.mcp.json`
- `/tada` picks up the next In Progress story; `/release` ships it and moves the ticket to done once deployed

## Testing

- Tests live in `tests/site.spec.ts`, run with `npm test`
- Tests run against the local dev server (auto-started by Playwright config on port 4322)
- Run the full suite locally before pushing: `npm test`. Nothing runs it automatically, and the deploy only builds
- After a Playwright update, run `npx playwright install` to get the matching browsers
- Tests cover Chromium, Firefox, and WebKit
- Use `main h1` (not bare `h1`) in locators — Astro's dev toolbar injects extra h1s in the page

## Content Collections

- Release data lives in `src/content/releases/` — one JSON file per release
- Schema is defined in `src/content.config.ts`
- To add a new release: drop a new JSON file in `src/content/releases/` with fields:
  - `title`, `artist`, `artwork` (Bandcamp CDN URL)
  - `date` (YYYY-MM-DD, sourced from Bandcamp release page)
  - `bandcamp_embed` — `{ type: "album" | "track", id: "numeric_id" }`
  - `links` — object with any of: `bandcamp`, `spotify`, `apple_music`, `soundcloud`, `amazon_music`, `beatport`
- Releases are sorted newest-first by `date` on the releases page
- Shows live in `src/content/events/`, one JSON file per show, named `YYYY-MM-DD-<slug>.json`, with `title`, `date` (YYYY-MM-DD), `venue`, `location` and an optional `ticket_url` (usually Eventbrite)
- The events page moves a show from Upcoming to Past in the browser once its date has passed in Atlanta

## Code Style

- No comments unless the why is non-obvious
- No emojis
- Prefer editing existing files over creating new ones
- No backwards-compat shims or unused code — delete it

## Deploy

- Push to `main` → GitHub Actions builds Astro → deploys to GitHub Pages
- Custom domain: uueird.com (CNAME file in `public/` ensures domain survives deploys)
- The `public/CNAME` file must not be deleted
