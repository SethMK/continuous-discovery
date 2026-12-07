# Continuous discovery on public data

Four n8n workflows read a product's GitHub releases and community forum once a week. Claude, called from inside n8n, updates an Opportunity Solution Tree with what it found. The site shows the tree and lets you step back through every earlier week.

Live at [discovery.sethsendom.com](https://discovery.sethsendom.com). The product I pointed it at is n8n itself.

![The overview: outcome, signal sources, opportunities and candidate solutions](assets/overview.png)

## What this is, and what it is not

It is a demonstration of a method. The tree is inferred by a model from public posts and changelogs. Nobody was interviewed, nothing here was tested with users, and it is not a roadmap. The site says so at the top of every page.

It is a personal project. It has no connection to n8n GmbH or to Teresa Torres, whose Opportunity Solution Tree it borrows.

## How it works

| Workflow | Schedule (Sunday) | What it does |
|---|---|---|
| `release-scanner` | 06:00 | Reads n8n's GitHub releases and splits each one into single changes |
| `community-feedback-scanner` | 07:00 | Searches the community forum, scores and de-duplicates the threads |
| `ost-synthesizer` | 09:00 | Sends last week's tree and the new evidence to Claude, which returns the next tree |
| `release-mapper` | 10:00 | Asks Claude which shipped changes plausibly address which opportunity |
| `discovery-error-reporter` | on failure | Writes the failed run to the log the site shows |

The workflows post to a small API (a Cloudflare Worker with a D1 database). The site is static files that read from it.

![The explorer: one card per weekly snapshot, the tree, and the changes shipped that week](assets/tree-explorer.png)

## Rules I gave it

Most of the work went into what the model is allowed to claim.

- The tree is evolved, never regenerated. Each week starts from last week's tree and keeps node IDs, so the history can be compared.
- An opportunity the evidence stops supporting goes dormant and stays visible. It is not deleted.
- The score on a node is signal strength from forum threads, on a scale of 1 to 10. It is never called priority, and shipping activity cannot move it.
- A shipped change "plausibly addresses" an opportunity. It never "solves" one.
- A change may "match an earlier report" only if the report was posted before the release. The API checks the dates and drops any match that fails.

The reasoning behind the last three is in [docs/](docs/).

## What it produced

As of the last run, on 20 September 2026:

- 11 snapshots of the tree, from 27 July to 20 September 2026
- 20 opportunities, 8 candidate solutions and 3 assumption tests in the latest tree
- 175 releases read and 715 forum observations stored

The runs were not unbroken. No snapshot was written between 20 August and 11 September. After that gap I added the error reporter, so that a failed run shows up on the site. Nothing has run since 20 September.

## What is in this repo

- `workflows/`: the five n8n workflows, as exported. They expect `ANTHROPIC_API_KEY` and `N8N_INGEST_SECRET` in the n8n environment, and they call my API, so they will not run unchanged elsewhere.
- `docs/`: two decision records, on re-observing forum threads and on keeping shipped changes outside the tree.

The API and site code are in a private repo.

## Stack

Self-hosted n8n, Claude through the Anthropic API, a Cloudflare Worker with D1, and Cloudflare Pages. I built most of it with Claude Code.

Built by [Marcin Kokott](https://linkedin.com/in/marcinkokott).
