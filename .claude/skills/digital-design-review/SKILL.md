---
name: digital-design-review
description: Route a DIGITAL website review request to the right combination of specialist reviewer agents (UX designer, UX writer, fresh-eyes reader), with screenshot capture for live routes. Use when asked to review, audit, or critique a page, section, experimental mockup, or pasted design image — especially when something feels awkward, generic, robotic, too promotional, or visually disconnected.
---

# DIGITAL design review router

Decides which reviewers run and in what order, then synthesizes their findings through
`digital-editorial-review`'s acceptance gates. This skill does not review anything itself.

## Step 0 — Resolve the target

Classify the request into one input type:

| Input | Examples | Capture needed |
|-------|----------|----------------|
| Live route | `/`, `/projects/shades/`, `/about` | yes |
| Source/content file | `app/(apple)/_content/shades.ts`, `lib/data/involvement.ts` | yes if the section renders; otherwise read-only review |
| Pasted image or mockup file | screenshot, `design-lab/renders/…png`, Figma export | no — the image IS the evidence; compare it against live capture only if user asks "does the build match" |
| Design-lab route | `design-lab/…` paths in the dev server | yes |

If the target is ambiguous, ask one question. Never review the wrong page.

## Step 1 — Lock gate

Locked routes: `/projects/sidekick/` (`docs/design/sidekick.DESIGN.md`), `/projects/brain/`
(`docs/design/brain.DESIGN.md`). Review is allowed; **proposals are not** — label every
finding "requires Head Designer sign-off" and stop short of copy rewrites.

## Step 2 — Capture (skip for pasted-image inputs)

Spawn `review-capture` (Task tool) with the route and an output dir
`design-lab/renders/review-<YYYYMMDD>-<slug>/`. It returns screenshot paths at
desktop/tablet/mobile, console errors, a11y snapshot, and CTA link targets. Wait for it —
the lens agents consume its artifacts; never run browsers from three agents at once.

If capture fails (no dev server, broken build), fall back to a read-only source review and
say so.

## Step 3 — Dispatch lens agents in parallel

| Request shape | Agents to spawn |
|---------------|-----------------|
| Wording feels off ("robotic", "AI-sounding", "too slogan-y") | `review-ux-writer`, `review-fresh-eyes` |
| Layout/IA/CTA question ("does this section work", "is this clear") | `review-ux-designer`, `review-ux-writer`, `review-fresh-eyes` |
| Full mockup / new design review | all three; `review-ux-designer` also loads `design-taste-frontend` |
| Draft copy needs a verdict before commit | `review-ux-writer` only |
| "Does the build match this mockup image" | capture first, then all three compare image vs screenshots |

Every Task prompt must include:

1. The target (route + content file paths + screenshot paths from capture).
2. The skill/governance files to read **first** — agents do not inherit this session's
   loaded skills:
   - `review-ux-designer`: `.claude/skills/digital-product-ux-auditor/SKILL.md`,
     `DESIGN.md`, `docs/design/BRAND.md` (add `.claude/skills/design-taste-frontend/SKILL.md`
     for new-design reviews).
   - `review-ux-writer`: `.claude/skills/digital-natural-voice/SKILL.md`,
     `docs/design/BRAND.md`, the route's governing spec.
   - `review-fresh-eyes`: **nothing** — cold read is the point. Give it only the section's
     screenshots and its copy file.
3. "Read-only: report findings, never edit files."
4. `Output style: follow ~/.claude/rules/common/subagent-output.md (i-have-adhd)`

## Step 4 — Synthesize

Follow `digital-editorial-review`'s output contract (read
`.claude/skills/digital-editorial-review/SKILL.md` if unsure):

1. Current excerpt / screenshots and position on page.
2. Structural issues vs copy issues, with file evidence.
3. Lens findings, disagreements, and how evidence resolved them.
4. Three structurally different directions (not three taglines).
5. Preferred version written continuously + why it flows.
6. Rejected alternatives and synthetic-sounding words.
7. Unknowns, test criteria, files affected if implemented.

Score against the four gates — **Facts, Reader, Flow, Design**. A failed gate means
"approved" is off the table; state what remains.

## Step 5 — Handoff (never edit production from a review)

- Copy fixes the user approves → `brand-voice-strategist` writes → `brand-guardian`
  verifies → commit (record in `TODO.md` Dev Build table).
- Structural fixes → propose diff to user first; locked routes need Head Designer sign-off.
