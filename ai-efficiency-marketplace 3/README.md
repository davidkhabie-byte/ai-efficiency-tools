# AI Efficiency Tools — Marketplace

A shared catalog of AI efficiency skills for the team. Add the marketplace once,
install a kit, and get new skills automatically as they're published.

## What's inside

- **ai-efficiency-kit** — AI skills to speed up everyday work. Starts with
  **What's-On-Deck**, a read-only daily digest across Jira, Basecamp, Gmail, and Slack.

## For the maintainer (David): publish this

This folder IS the marketplace. To make it live so teammates can self-install:

1. Create a new **GitHub repository** (e.g. `your-org/ai-efficiency-tools`).
2. Upload the entire contents of this folder to the repo root — the
   `.claude-plugin/` folder and the `ai-efficiency-kit/` folder must sit at the
   top level of the repo.
3. That's it — the marketplace is live.

## For teammates: install

In the Claude desktop app / Claude Code, run:

```
/plugin marketplace add your-org/ai-efficiency-tools
/plugin install ai-efficiency-kit@ai-efficiency-tools
```

Then just say **"what's on deck"** to run the digest. (Connect Jira, Basecamp,
Gmail, and Slack for full results; any tool not connected returns an empty section.)

## Pushing updates

When a new skill is added to the kit:

1. Bump the version in both `ai-efficiency-kit/.claude-plugin/plugin.json` and
   this marketplace's `.claude-plugin/marketplace.json` (e.g. 0.1.0 → 0.2.0).
2. Push the changes to the GitHub repo.
3. Teammates get the update by running `/plugin marketplace update` (or on the
   next auto-refresh).

> Note: versions are pinned. If you push changes without bumping the version
> number, existing users won't see the update.
