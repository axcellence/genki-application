# Genki — Lead Web Engineer application

A vibe-coded job application, for the [Genki](https://genki.world) Lead Web Engineer role.

**Live:** https://axlcrawford.github.io/genki-application/ <!-- update if your repo/username differs -->

The brief invited "a vibe-coded job application, or whatever expresses your experience best." So rather than describe how I build with AI agents, I built something. This page *is* the application.

## What it is

A single self-contained `index.html` — no build step, no dependencies, no framework. It opens instantly and works offline. That's deliberate: the role values shipping carefully *and* fast, and the simplest thing that does the job well is usually the right one.

Inside:

- An interactive "your requirements → my evidence" checklist mapping the job spec to real experience
- A stack-fit section (your tools are largely my tools)
- A draggable "careful vs fast" slider that makes the case that those aren't opposites
- A note in the console for whoever opens dev tools

## How it was built

Drafted and iterated with the agentic tools I use daily — Claude Code, Codex and Cursor — with me steering the structure, copy and design, and reviewing every change. The point isn't that an agent wrote HTML; it's the workflow: move quickly, keep a human judgement loop on everything, and stay honest about what's a finished artifact versus a quick proof. This is the latter — a single-page application piece, not a production system.

## Run it locally

```bash
git clone https://github.com/axlcrawford/genki-application.git
cd genki-application
open index.html      # or just double-click it
```

That's the whole thing.

---

Axl Crawford · axl@proteanlabs.co.uk · [LinkedIn](https://linkedin.com/in/axlcrawford)
