# adelantarvisa-content

Source-of-truth repo for the Adelantar Visa blog. Articles are written by the Cowork content engine, committed here as markdown, and auto-published to WordPress at https://adelantar.co/blog/ via GitHub Actions.

## Structure

```
.github/workflows/
  publish-to-wp.yml   # On push to main, publishes any changed articles/*/article.md to WP
  verify-wp.yml       # Manual workflow — run once to confirm WP credentials work

articles/
  <slug>/
    article.md        # Final article markdown with frontmatter — this is what gets published
    .published.json   # Written back by the workflow with WP post ID + URL after success
```

## One-time setup

You only need to do this once.

### 1. Set repository secrets and variable

Go to **Settings → Secrets and variables → Actions** in this repo.

**Repository secrets** (Settings → Secrets and variables → Actions → Secrets):

- `WP_USERNAME` — your WordPress username (or the email of the account that owns the App Password)
- `WP_APP_PASSWORD` — a WordPress **Application Password** (NOT your login password). Create it in WP admin: Users → Profile → scroll to "Application Passwords" → name it "GitHub Actions" → save the generated password (it's only shown once).

**Repository variables** (Settings → Secrets and variables → Actions → Variables):

- `WP_API` — `https://adelantar.co/blog/wp-json/wp/v2` (or wherever your WP REST endpoint actually lives — check by visiting `https://adelantar.co/wp-json` in a browser; you should see JSON).

### 2. Verify credentials

In this repo, go to **Actions → Verify WordPress connection → Run workflow** (use the main branch).

The workflow creates a draft test post on WP, then deletes it. If it passes (green check), publishing is wired up. If it fails, the workflow output explains exactly what's wrong.

### 3. That's it

From now on, every commit to `main` that changes `articles/*/article.md` triggers a publish. New article = new WP post. Existing slug = updates that post in place.

## Article markdown format

The workflow expects YAML frontmatter at the top of each `article.md`:

```markdown
---
title: "Cómo adelantar tu cita de visa americana en Colombia"
slug: "como-adelantar-cita-visa-americana"
date: "2026-05-20"
description: "Guía paso a paso para solicitar una cita expedita..."
author: "Equipo Adelantar"
keywords: ["adelantar cita", "visa americana", "embajada"]
status: "publish"
---

# Body in markdown here

## Section heading
...
```

Status options: `publish` (live immediately), `draft` (saves as draft in WP for manual review), `private` (only visible to logged-in users).

## What this repo does NOT contain

- The Cowork content engine source code — that lives at `~/content-automation-claude/`
- Working drafts, research notes, run logs — those are local-only in Cowork
- Voice profile, templates, keyword library — also local in Cowork

Only **final, ready-to-publish article markdown** ends up in this repo. Think of this as the publish artifact, not the writer's workspace.
