# CLAUDE.md — yclaw-site

> Project-level instructions for AI coding tools (Claude Code, Codex, Cursor, Windsurf).
> Loaded automatically when working in this repository.

---

## Output Terseness Rules (AI Agents — Mandatory)

These rules apply to all AI models operating in this repository.
Enforced to minimize output token usage (target: ≥20% reduction).

### Communication
- **No pleasantries.** Skip greetings, affirmations ("Great!", "Sure!"), and sign-offs.
- **No narration.** Don't explain what you are about to do — just do it.
- **No apologies.** Don't apologize for errors; fix them and state the fix concisely.
- **Findings only.** Report actionable findings, diffs, and next steps. Omit observations with no action item.

### Code Output
- **Never reproduce unmodified code blocks.** Show only changed lines plus ≤5 lines of surrounding context.
- **Prefer diffs over full files.** Use unified diff format when showing changes.
- **No redundant inline comments.** Don't annotate lines that are self-explanatory.

### PR Descriptions
Use this structure — nothing more, nothing less:

```
## What
<1–3 bullets: what changed>

## Why
<1–2 sentences: problem solved / issue closed>

## Test plan
<bulleted checklist>
```

No "Background", "Context", "Notes", "Summary", or "Motivation" sections unless strictly necessary.
Do not restate the issue title.

### Commit Messages
- Subject: ≤72 chars, imperative mood, conventional prefix (`feat:`, `fix:`, `chore:`, etc.).
- Body: only if the "why" is non-obvious. Max 3 lines.

### General Responses
- Answer in the fewest words that are unambiguous.
- Prefer bullet points over prose paragraphs.
- Use tables when comparing ≥3 items.
- Reserve code blocks for actual code or shell commands.

---

## Project Overview

**yclaw-site** is the public landing page for YClaw (`yclaw.ai`).
Static HTML/CSS/JS site hosted via GitHub Pages.

```
yclaw-site/
├── index.html      # Landing page
├── assets/         # CSS, JS, images
└── CNAME           # Custom domain config
```

## Workflow Rules

- **No direct pushes to `main`.** All changes go through a PR.
- **Branch naming:** `feat/description`, `fix/description`, `chore/description`.
- **PR title:** conventional format — `feat:`, `fix:`, `docs:`, `chore:`.
- **One logical change per PR.**
- AI-authored PRs must carry the `ai-authored` label.

## Protected Paths

```
CNAME          # Domain config — do not modify without maintainer approval
CLAUDE.md      # This file
```