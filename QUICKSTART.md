# Quickstart Guide

Get your team's knowledge base running in 10 steps.

---

## Step 1: Clone the repo

```bash
git clone [YOUR_REPO_URL]
cd pm-dev-os
```

## Step 2: Fill in your team

Edit `team/people.md` with your org chart — who's on the team, their roles, and reporting lines.

## Step 3: Register your Slack channels

Edit `team/channels.md` with every Slack channel your team uses. Include channel IDs (you'll need these for automation later).

## Step 4: Document your meetings

Edit `team/rituals.md` with all recurring meetings — name, cadence, time, attendees, and the doc/tool used.

## Step 5: Describe your product

Write `product/overview.md` — what the product is, how it works, key milestones, current strategy. This is the single document that gives anyone full product context in 5 minutes.

## Step 6: Build your glossary

Edit `product/terminology.md` with every acronym, internal term, and domain concept your team uses. This is the first file new team members and agents should read.

## Step 7: Create your first project

```bash
cp -r projects/_template projects/your-project-name
```

Fill in `README.md` with the project overview, then add `CONTEXT.md` linking to your source Google Doc. See `projects/_example/` for what a filled-in project looks like.

## Step 8: Set up the morning sync

Edit `config/morning-sync.md` to map your Slack channels to project folders. This powers the `/morning-sync` skill that pulls context from the previous business day.

## Step 9: Connect your roadmap

Edit `roadmap/CLAUDE.md` with links to your roadmap spreadsheet and any other tracking tools. Define the update workflow so the agent knows how to propose changes.

## Step 10: Run your first weekly prep

Say "write top of mind for [date]" and the workflow in `meetings/weekly/CLAUDE.md` will gather context from your meeting notes, Slack channels, and calendar to draft the weekly meeting doc.

---

## You're Done

Your daily workflow now looks like this:

- **Morning:** `/morning-sync` pulls overnight activity from Slack + meetings, proposes repo updates
- **During the day:** Decisions, research findings, and design specs get added to project folders as work happens
- **Monday:** "write top of mind for [date]" drafts the weekly meeting doc from all accumulated context
- **Before leadership syncs:** "prep leadership forum for [date]" assembles a strategic briefing
- **After any meeting:** "digest the notes from [meeting]" extracts decisions and updates the relevant project files

The repo gets smarter over time. Every decision logged, every finding recorded, every meeting digested makes the next task faster.
