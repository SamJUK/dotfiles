---
name: digest
description: Turn a large or complex result (a decision, plan, change review, findings, cost breakdown, progress tracker or quote) into a short visual page Sam can take in at a glance, using diagrams, charts, tables, checklists and code snippets instead of prose. Use when Sam says "artefact please", "easy to digest", "brain is fried", "visualise it", "exec summary", "too much text", "give me the rundown", or when a reply would otherwise be a long wall of text or ends in a decision only Sam can make.
---

# /digest

Sam reads these when tired, between projects. Success is: the answer in five seconds, the detail in two minutes, nothing to wade through.

## 1. Pick the medium

| Situation | Medium |
|---|---|
| Fits in ~25 lines of terminal | Chat. No page. |
| Anything else: decision, plan, findings, review, explainer, tracker | Local HTML page (default) |
| Quote or estimate | Local HTML page with live inputs in plain JS (rate, hours, contingency %) |
| Local code changes to review before committing | The session's diff review tool, not this skill |
| Sam asks for it public, shareable, on his phone, or as an artifact | Artifact (`db` capability for a tracker) |
| Sam asks to tune the wording before it is sent | Claude Doc (editable, commentable) |

Local is the default because most pages are only for Sam: nothing is stored remotely and macOS clears the files once unused. Write to `${TMPDIR}digest/<topic-slug>.html` and run `open` on it. Never publish an artifact or Claude Doc unless Sam asks; if he later wants a local page shared, publish that same file with `publish_files` rather than rebuilding it.

Never Notion unless asked. One page per topic: overwrite the existing file (or update the existing artifact) rather than making a new one.

## 2. Pick the page shape

Every page opens with a plain title ("Magento Update Options", "Acme Review") and the answer directly under it. No intro paragraph, no "This document covers...", no restating the brief.

| Shape | Top of page | Body |
|---|---|---|
| Decision | Recommendation + one-line why | Options table (cost, risk, effort, reversibility), a chart if a number drives it, "what you'd be signing up for" per option |
| Plan | Phase strip or Gantt | Flowchart of the sequence, a checklist per phase, code snippets showing what changes look like |
| Change review | Counts (files, lines, components) as stat tiles | Before/after diagram, grouped list of changes, risk flags, what Sam must check |
| Findings / incident | Severity + verdict | Timeline, evidence (real output, paths, numbers), fix per finding |
| Tracker | Done / in progress / blocked counts and a progress bar | Status table, blocker graph, "left for you" list |
| Cost / usage | Total and the biggest driver | Stacked bar or treemap of where it goes, trend line, levers ranked by saving |
| Explainer | One diagram of the mechanism | Short annotated steps |

## 3. Map content to a visual

Reach for the visual first and write prose only for what it cannot say.

| Content | Visual |
|---|---|
| Sequence, request flow, redirects | Mermaid `sequenceDiagram` with real URLs, headers, cache states |
| Process with branches | Mermaid `flowchart` |
| Architecture, data flow | Boxes and arrows (Mermaid or inline SVG), real names on every node |
| State machine, lifecycle | Mermaid `stateDiagram` |
| Timeline, phases, rollout | Mermaid `gantt` or a horizontal phase strip |
| Dependencies, what blocks what | Mermaid `flowchart` with blocked nodes highlighted |
| Options compared | Table, recommended row highlighted, ✓ / ✗ / ~ cells |
| Parts of a whole (cost, time, size) | Stacked bar or treemap. Not pie past three slices. |
| Change over time | Line chart |
| Ranked items | Sorted horizontal bar |
| Risk | Likelihood × impact grid |
| Before / after | Side-by-side columns or a diff block |
| Key numbers | Stat tiles, at most four in a row |
| Steps Sam must do | Checklist |
| What a fix looks like | Short code snippet, real file path as caption |

Diagram detail comes from the work, never placeholders: real hostnames, routes, segment names, config paths. Sam has asked for *more* specifics on diagrams, never fewer.

## 4. Texture rules (from Sam's feedback)

- Short. One or two lines of explanation, expanded only where it would otherwise be unclear.
- Problem and fix must look different: separate columns or a clear label, never one blended card.
- Only what is new. When building on an existing doc or audit, show the delta and say "anything not listed stands".
- No lede, no closing summary that repeats the body, no "next steps" padding.
- The personal writing rules apply: British spelling, no em-dashes, no banned words.
- Must not look like a generic AI report. Client-facing pages follow the brand of samdjames.uk (or the company's branding on work projects), not default styling. Ask if unsure which.
- Decisions Sam must make go in chat as well, each standing on its own (what, why it matters, recommendation).

## 5. Build

Before writing, read whatever design, chart and diagram guidance the session offers (skills, or the artifact tools' own guides). Mermaid from cdn.jsdelivr.net with a pinned version is fine. For an artifact, check what the artifact tools support for inputs and stored data first.

## 6. Check before handing over

- Cover everything below the title: can Sam act on the first screen alone?
- Every section is a visual, a table, a checklist or three lines at most.
- Every number, name and path is real and from this session.
- Phone width works, so the page holds up if it is later published.

Then reply with a clickable `file://` link to the page (or the artifact link) and at most three lines. Put anything Sam must do under `Left for you:`.
