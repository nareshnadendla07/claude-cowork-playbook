# Claude Cowork Playbook

A hands-on learning log and reusable workflow library for [Claude Cowork](https://claude.com/product/cowork) — Anthropic's agentic desktop AI for knowledge work — built by an Azure/Terraform infrastructure engineer exploring agentic AI as both a productivity tool and a service offering.

## Why this repo exists

Most "I used an AI tool" claims aren't verifiable. This repo is the opposite: a structured 7-day learning path with real tasks, plus a **working skill definition** (`skills/azure-cost-audit/`) that turns a raw Azure billing export into a client-ready cost report — the kind of deliverable a cloud cost optimization retainer would sell.

It's meant to demonstrate:
- Practical fluency with agentic AI tooling (task design, not just prompting)
- The ability to turn a repeatable manual process into a documented, reusable workflow
- Domain crossover between infra engineering (Azure/Terraform) and AI-assisted service delivery

## Structure

```
claude-cowork-playbook/
├── docs/
│   └── LEARNING-LOG.md       # 7-day journal: task, prompt, outcome, time saved
├── skills/
│   └── azure-cost-audit/
│       └── SKILL.md          # Reusable Cowork skill: cost data -> client report
├── workflows/
│   └── custom-instructions.md # Reusable task templates for common infra work
├── examples/
│   └── sample-cost-summary.md # Synthetic example output (no real client data)
└── README.md
```

## Learning log

See [`docs/LEARNING-LOG.md`](docs/LEARNING-LOG.md) for the day-by-day path: permissions model → file workflows → office deliverables (xlsx/docx/pptx) → connectors (GitHub, Drive) → multi-step agentic tasks → building a reusable skill → governance and positioning.

## Featured workflow: Azure Cost Audit skill

[`skills/azure-cost-audit/SKILL.md`](skills/azure-cost-audit/SKILL.md) defines a repeatable task: point Cowork at a raw cost export, get back a structured Word report, an Excel workbook with live formulas, and a one-page executive summary — in one delegated task instead of a manual multi-hour analysis.

A synthetic example of the output shape is in [`examples/sample-cost-summary.md`](examples/sample-cost-summary.md) (data is fabricated — no real client or employer information).

## Status

Personal learning project, actively updated as I go through the 7-day plan and beyond. Not affiliated with Anthropic.

## License

MIT — see [LICENSE](LICENSE). Reuse the skill templates freely.
