# Learning Log

Each entry: what I learned, the exact task I gave Cowork, what came back, and a time-saved estimate vs. doing it manually. Fill in the `Outcome` and `Time` rows as you go — that's what makes this a portfolio piece instead of a plan.

---

## Day 1 — Mental Model & Permissions

**Learned:** Cowork vs. Chat vs. Code. Folder-scoped file access. Isolated VM for code/shell execution. Plan-then-execute loop.

**Task given:**
> Look at the files in input/ and tell me what you'd do with them before doing anything.

**Outcome:**
_(fill in what it planned, whether the plan was sensible)_

**Time saved:** n/a (orientation day)

---

## Day 2 — File & Document Workflows

**Learned:** Direct local file read/write. Turning scattered notes into structured docs.

**Task given:**
> Read everything in this folder and produce a single structured Markdown summary organized by root cause / resolution / open questions.

**Outcome:**
_(fill in)_

**Time saved (manual estimate vs. actual):** ___ min manual → ___ min with Cowork

---

## Day 3 — Office Deliverables (xlsx / docx / pptx / pdf)

**Learned:** Native skills for Excel (with live formulas), Word, PowerPoint, PDF.

**Task given:**
> Analyze this cost data and produce a Word report covering total spend, breakdown by service with percentages, top 3 cost drivers, and month-over-month trend, plus an Excel workbook with the underlying calculations as live formulas.

**Outcome:**
_(fill in — note whether you had to correct any formula logic)_

**Time saved:** ___

---

## Day 4 — Connectors & Cross-App Work

**Learned:** MCP connectors (GitHub, Google Drive, etc.), direct integration preferred over screen automation.

**Task given:**
> Pull my recent commits/PRs on [repo] and summarize what changed in the AVD/network modules this week.

**Outcome:**
_(fill in)_

**Gap noted:** No native Azure DevOps connector as of this writing — bridged via manual export.

---

## Day 5 — Multi-Step Agentic Tasks

**Learned:** Automatic subtask breakdown and parallelization; writing outcomes, not step-by-step prompts.

**Task given:**
> Here are my Terraform plan outputs and error logs from the last week of AVD troubleshooting. Identify the root cause chain, produce a timeline, and draft a short postmortem with recommendations to prevent recurrence.

**Outcome:**
_(fill in — note where its reasoning was genuinely useful vs. where you overrode it)_

---

## Day 6 — Build a Reusable Workflow

**Learned:** Custom instructions and Skills for repeatable workflows.

**Result:** Built [`skills/azure-cost-audit/SKILL.md`](../skills/azure-cost-audit/SKILL.md) — tested end-to-end on two different datasets.

**Time to run full audit:** ___ min (this is the number to quote in a pitch)

---

## Day 7 — Governance, Limits, Positioning

**Learned:** Security model (VM isolation, folder-scoped access, egress settings, review-before-consequential-action). Current limits (research preview, no Azure DevOps connector, screen control still preview).

**Output:** This repo, plus one updated line on resume/LinkedIn describing the specific, measurable workflow built this week.

---

## Running notes / gotchas

_(Keep adding to this as you use Cowork beyond the 7 days — the running list of "things that tripped me up" is often the most useful part of a repo like this to other engineers.)_
