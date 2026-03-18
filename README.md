# Product Development OS

A plug-and-play operating system for product development teams. Clone this repo, fill in your team's context, and start shipping faster.

## What Is This?

Product context is scattered across Google Docs, Slack threads, Figma files, meeting notes, and people's heads. This repo structures all of it into a single source of truth that both humans and AI agents can use.

Three layers work together:

1. **Shared context** — `team/`, `product/`, `roadmap/` give anyone full context about the team, the product, and where things stand
2. **Project lifecycle** — `projects/` uses templates to move work from brief → design → RFC → code → launch with standardized artifacts at each phase
3. **Automation** — CLAUDE.md workflows and `.claude/skills/` turn structured context into action (morning syncs, meeting prep, RFC drafting, PR creation)

## Who Is This For?

- **Product managers** who want a system for managing product context, not just a folder of docs
- **Engineers** who want clear RFCs, decision logs, and data findings per project
- **Designers** who want a place to contribute design specs and edge cases alongside product and eng artifacts
- **Data scientists** who want structured analysis outputs that feed back into product decisions
- **New team members** who need to get up to speed fast

## How to Start

See `QUICKSTART.md` for a step-by-step setup guide, or jump straight to `CLAUDE.md` for the full system overview.

## How Projects Work

```
projects/
├── _template/          # Copy this to start a new project
├── _example/           # A fully worked example to learn from
├── your-project-1/     # Each project gets its own folder
└── your-project-2/     # with standardized artifacts
```

Each project folder contains everything about that project: brief, designs, RFCs, decisions, research findings, experiments, and launch checklist. One folder, all context.
