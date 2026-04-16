# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About this project

This is a **Mintlify documentation site** for **Plum by Xoxoday** — a rewards and incentives SaaS platform. The site covers user-facing help content and developer API documentation.

- Pages are MDX (or Markdown) files with YAML frontmatter
- Site structure and navigation are defined entirely in `docs.json`
- Drafts are excluded via `.mintignore` (`drafts/` and `*.draft.mdx`)

## Commands

```bash
# Install Mintlify CLI (one-time)
npm i -g mint

# Run local preview at http://localhost:3000
mint dev

# Check for broken links
mint broken-links

# Update Mintlify CLI
mint update

# Install Mintlify product knowledge skill for AI tools
npx skills add https://mintlify.com/docs
```

## Architecture

### Navigation is configured in `docs.json`

All page routing, tab structure, and sidebar groups are declared in `docs.json`. Adding a new page requires both creating the MDX file **and** adding its path to the appropriate `navigation.tabs[].groups[].pages[]` array in `docs.json`. Pages not listed in `docs.json` will not appear in the nav.

### Three top-level tabs

1. **Help Center** — End-user guides: getting started, campaigns, sending awards (reward codes, links, points, gift cards, perks, charity, airmiles, lounge), account settings, integrations (HubSpot, Salesforce, Zoho, Zapier, SurveyMonkey, Qualtrics), FAQs, security
2. **API Guides** — Developer-facing narrative docs: authentication, quick starts, concepts (errors, rate limits, webhooks), go-live checklist
3. **API Playground** — Interactive OpenAPI-backed reference for four APIs (Reward Link, Reward Points, Rewards, Storefront Integration)

### OpenAPI specs

Four YAML specs power the API Playground tab:
- `spec.yaml` — Main Rewards Platform API
- `reward-link-spec.yaml` — Reward Links API
- `reward-points-spec.yaml` — Reward Points API
- `storefront-spec.yaml` — Storefront Integration API

API Playground pages in `docs.json` reference these specs via `openapi` frontmatter fields; changes to spec files are reflected automatically.

## Writing style

- Active voice, second person ("you")
- Sentence case for all headings
- One idea per sentence; lead with the user's goal
- Bold for UI elements: **Settings**, **Save**
- Code formatting for filenames, commands, paths, and inline code references
- Consistent terminology — don't alternate between synonyms for the same concept
