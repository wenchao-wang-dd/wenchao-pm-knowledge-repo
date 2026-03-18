# Product Development Operating System

This repo is the shared operating system for your product team. It contains all the context an agent (or a new team member) needs to understand the team, the product, the projects, and how we work.

**To get started:** See `QUICKSTART.md` for a step-by-step setup guide.
**To customize:** See `CUSTOMIZE.md` for adapting this to your team's tools and workflow.

---

## Quick Orientation

**What is this product?** See `product/overview.md`.
**Who's on the team?** See `team/people.md`.
**What are we building?** See `roadmap/CLAUDE.md` for the living roadmap.
**What are the active projects?** See `projects/` — each project has its own folder with full context.

---

## Repo Structure

```
├── CLAUDE.md                  # THIS FILE — start here
├── README.md                  # What this repo is and how to use it
├── QUICKSTART.md              # Step-by-step setup guide
├── CUSTOMIZE.md               # How to adapt to your team's tools
├── team/
│   ├── people.md              # Org chart and roles
│   ├── rituals.md             # All recurring meetings
│   └── channels.md            # Slack channels (auto-generated from config/morning-sync.md)
├── product/
│   ├── CLAUDE.md              # PM workflows: briefs, PRDs, updates
│   ├── overview.md            # What the product is, how it works, strategy
│   ├── terminology.md         # Glossary of terms
│   └── metrics.md             # Metric definitions (no current values — see dashboards)
├── roadmap/
│   └── CLAUDE.md              # Roadmap sources, update workflow
├── projects/                  # One folder per active project
│   ├── _template/             # Template for new projects
│   └── _example/              # Fully worked example project
│   # Each project contains ALL its artifacts:
│   # README.md, CONTEXT.md, product-brief.md, designs.md,
│   # decisions.md, truths.md, rfc-frontend.md, rfc-backend.md,
│   # experiments.md, launch-checklist.md, analytics-spec.md, scratchpad.md
├── meetings/                  # Notes from recurring rituals
│   ├── weekly/                # Team sync (CLAUDE.md + dated notes)
│   └── leadership-forum/      # Strategic forum (CLAUDE.md + dated sessions)
├── engineering/               # Team-wide eng docs (NOT project-specific)
│   └── CLAUDE.md              # Eng contribution guide
├── design/                    # Team-wide design docs (NOT project-specific)
│   └── CLAUDE.md              # Design contribution guide
├── data-science/              # DS analyses and reference docs
│   ├── CLAUDE.md              # DS contribution guide
│   └── _template/             # Analysis template
├── config/                    # Machine-readable configs for automated workflows
│   └── morning-sync.md        # Source registry for /morning-sync skill
├── reference-docs/            # Static reference materials (PDFs, foundational research)
└── .claude/
    └── skills/                # Automation skills
        └── eng-task-management/
```

---

## Project Structure

Each project folder under `projects/` can contain:

| File | Purpose | Who Writes It |
|------|---------|---------------|
| `README.md` | Project overview, current phase, team, repos | PM seeds, anyone updates |
| `CONTEXT.md` | Product context, source doc links, key decisions summary | PM |
| `product-brief.md` | Product requirements and goals | PM |
| `designs.md` | UI/UX flows in text, with Figma links | Design |
| `rfc-frontend.md` | Frontend design doc | Frontend eng |
| `rfc-backend.md` | Backend design doc | Backend eng |
| `decisions.md` | Key decisions with supersession tracking | Anyone |
| `truths.md` | Research findings about data, systems, architecture | Eng, DS |
| `experiments.md` | A/B test tracking | PM, DS |
| `launch-checklist.md` | Ship review and launch gates | PM, Eng |
| `analytics-spec.md` | Instrumentation spec | PM, Eng |
| `scratchpad.md` | Exploratory work, mockups, scratch artifacts | Anyone |

Not every project needs every file. Early-stage projects may only have a README and CONTEXT.md. Files are created organically as the project matures — do not pre-create empty files.

## Project Lifecycle Phases

```
Product Brief → Designs → Feasibility → RFCs → Coding → Live
```

The current phase for each project is tracked in its README.md.

---

## How We Work

### Product Development Workflow

1. **Context gathering:** Pull from Google Docs, meeting notes, Slack, Figma
2. **Brief:** Written in Google Docs. Goes through brief review.
3. **Design:** Figma designs based on brief. Goes through design review.
4. **PRD:** Describes behavior and logic, not UI details (those are in Figma). Cross-checked against CONTEXT.md before completion.
5. **Eng RFC:** Engineering design doc. Can be drafted from full project context.
6. **Development:** Eng implements from RFC + Figma + codebase.
7. **E2E Testing → Ship Review → Launch**

### Recurring Workflows

| Workflow | Trigger | Details |
|----------|---------|---------|
| Weekly meeting prep | "write top of mind for [date]" | See `meetings/weekly/CLAUDE.md` |
| Leadership forum prep | "prep leadership forum for [date]" | See `meetings/leadership-forum/CLAUDE.md` |
| Roadmap updates | "update the roadmap" | See `roadmap/CLAUDE.md` |
| Meeting digestion | "digest the notes from [meeting name]" | Pull transcript, suggest repo updates |
| Morning sync | `/morning-sync` | See `config/morning-sync.md` |

### Meeting → File Mapping

When digesting a meeting, use this table to route information to the right files:

| Meeting | Primary Output | Secondary Updates |
|---------|---------------|-------------------|
| Team weekly | `meetings/weekly/[date].md` | Relevant project CONTEXT.md, decisions.md |
| Leadership forum | `meetings/leadership-forum/[date]/` | `product/overview.md`, `roadmap/`, relevant project CONTEXT.md |
| Eng standup | Relevant project CONTEXT.md | — |
| Design review | Relevant project designs.md, CONTEXT.md | — |
| DS sync | Relevant project truths.md | `data-science/` if analysis discussed |
| External team sync | Relevant project CONTEXT.md | — |

For meetings not in this table: surface content and let the PM decide where it goes.

---

## Document Conventions

### Decision Tracking
When a newer decision supersedes an older one in `decisions.md`, strike through only the title using `~~title~~`, update the body to reflect the current state, and add: "**Superseded by:** [date + title of newer decision]". See `projects/_example/decisions.md` for a worked example.

### Research Findings (truths.md)
`truths.md` accumulates research findings incrementally as they are discovered. Don't batch findings at the end — add them as you learn them.

### Google Docs as Source of Truth
Google Docs are the living source of truth. Markdown files in this repo are point-in-time snapshots. Always link the source Google Doc at the top of any CONTEXT.md or brief, and note that the Google Doc may contain comments and updates not reflected in the markdown. When prompted to refresh a file, re-read the Google Doc and update the markdown.

### Channels Registry
`team/channels.md` is auto-generated from `config/morning-sync.md`. Morning-sync is the single source of truth for Slack channels, IDs, and project mappings. When channels change in morning-sync, regenerate channels.md to match. Do not manually edit channels.md independently.

### Freshness Timestamps
Key reference files should carry a `> Last reviewed: YYYY-MM-DD` line at the top. This helps readers assess staleness without checking git blame. Recommended for: `product/overview.md`, `product/metrics.md`, `product/terminology.md`, `team/people.md`, `team/rituals.md`, and any roadmap/goaling files.

### Knowledge Propagation
When digesting new information (meeting notes, briefs, Slack, docs), check it against existing files (`product/overview.md`, `roadmap/`, relevant project CONTEXT.md) and update any files that are now stale. Don't just accumulate — self-correct.

### Conflict Resolution
Projects have multiple source-of-truth files that may diverge as decisions evolve. When you find conflicting information across files:
1. Surface both versions with the file and section where each appears.
2. Ask the PM which is correct before proceeding.
3. After resolution, update all conflicting files so the conflict doesn't recur.

`decisions.md` tracks superseded decisions explicitly and is usually most current, but always confirm.

### Task Diagrams (eng-roadmap.md)
Projects with active eng work use Mermaid flowcharts in `eng-roadmap.md`. Four node states:

| State | Style |
|-------|-------|
| Not started (unblocked) | No style directive |
| Blocked | `fill:#ffe0e0,stroke:#ffaaaa,color:#000000` |
| In Progress | `fill:#fffde0,stroke:#ffeeaa,color:#000000` |
| Complete | `fill:#e0f5e0,stroke:#aaddaa,color:#000000` |

When a task completes, auto-unblock dependents: check each downstream task's prerequisites, and if all are now complete, remove its blocked styling.

---

## Ownership & Contributing

### PM
- Maintains: CLAUDE.md, product/, roadmap/, team/
- Seeds new project folders with CONTEXT.md
- Writes briefs and PRDs
- Runs weekly meeting prep and leadership forum prep

### Engineering
- **Within projects:** Contribute rfc-frontend.md, rfc-backend.md, decisions.md, truths.md
- **Team-wide:** Add rituals and channels to team/, document on-call and incidents
- See `engineering/CLAUDE.md` for contribution guide

### Design
- **Within projects:** Contribute designs.md, Figma links, design notes, edge cases
- **Team-wide:** Document Figma structure conventions
- See `design/CLAUDE.md` for contribution guide

### Data Science
- Push analysis artifacts to `data-science/`
- Contribute to experiment readouts in meeting notes
- Contribute to project-level truths.md when data findings are relevant
- See `data-science/CLAUDE.md` for contribution guide
