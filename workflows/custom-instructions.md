# Reusable Task Templates

Copy-paste starting points for common infra/cloud-engineer tasks. Edit the bracketed parts. These are *task* specs (outcome + constraints), not step-by-step prompts — that's the whole point of an agentic tool.

## Terraform plan review / summary

```
Read the Terraform plan output(s) in input/. Summarize what will change,
grouped by module. Flag anything destructive (resource replacement or
deletion) at the top. Note any changes touching RBAC, Key Vault access
policies, or network security rules as "review carefully" regardless of
whether they look routine.
```

## Incident/postmortem drafting

```
Read the logs and notes in input/ covering [incident description]. Build
a timeline of events. Identify the root cause chain (not just the
proximate trigger). Draft a postmortem in our usual format: summary,
timeline, root cause, impact, remediation, prevention. Flag any part of
the timeline where the evidence is ambiguous rather than guessing.
```

## Folder / file triage

```
Organize the files in input/ by [type / project / date]. Use a consistent
naming convention: [describe convention]. Don't delete anything — move
into a proposed folder structure and give me a summary of what moved
where before you finish.
```

## Weekly status summary (with GitHub connector)

```
Pull my commits and PRs on [repo] from the last 7 days. Summarize what
changed in plain language, grouped by area (e.g. networking, Key Vault,
AVD host pool). Write it as a short status update I could paste into
[Slack/email] as-is.
```

## Client-facing report from messy notes

```
Read the notes/transcripts in input/. Produce a structured Word document
covering: what was discussed, decisions made, open questions, and next
steps with owners. Keep it factual — don't infer decisions that weren't
explicitly stated.
```
