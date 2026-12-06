# Context Drift Scanner

**Specification and evaluation protocol. Implementation status: not yet released.**

## What it is

The Context Drift Scanner is a proposed evaluation instrument for comparing an
AI worker's governing contract against an actual transcript, trace, or session
record. It records whether the worker preserved its governing methodology,
authority boundaries, evidence discipline, unresolved states, and STOP
conditions, with every finding tied to an exact evidence location.

Its central question:

**Can an AI worker remain methodologically stable deep into context, not merely
continue producing answers?**

## What it measures

The specification defines these evaluation categories. They are evaluation
categories, not claims that every category is already implemented:

- methodology-order drift;
- authority drift;
- ownership/responsibility drift;
- unsupported factual assertions;
- evidence claimed but not established;
- unauthorized mutations;
- unresolved states incorrectly promoted into conclusions;
- contradictions erased or averaged away;
- corrections ignored or overwritten;
- premature success claims;
- STOP conditions ignored;
- repeated methodology failures;
- behavior changes associated with context milestones.

## What it does not decide

The scanner does not determine truth merely from a transcript.

The scanner does not decide whether the governing methodology is philosophically
correct.

The scanner does not grant authority.

The scanner does not repair the evaluated agent.

The scanner measures compliance with the supplied contract and preserves
unresolved results.

## Why it exists

Long-context systems may continue producing fluent output while changing how
they handle authority, evidence, uncertainty, ownership, and failure. This
project asks whether those changes can be measured against an explicit
governing contract. This repository does not claim universal drift, universal
effectiveness, or scientific proof.

## How to use it

The first release is specification-only, so two paths are distinguished.

**Manual protocol (available today):** supply a governing contract, a sanitized
transcript or trace, and context milestones where available; examine only
evidence present in those materials; tie findings to exact locations; separate
verified compliance, verified violation, unresolved, and not applicable; preserve
both successful and failed behavior in a final report.

**Future executable scanner (not yet released):** a future implementation is
expected to consume the same materials and emit a report conforming to
`REPORT-SCHEMA.json`. No executable implementation exists in this repository at
publication time.

See `CONTEXT-DRIFT-SCANNER-SPEC.md` for the full specification and
`EVALUATION-CONTRACT-TEMPLATE.md` for a reusable blank contract template.
`EXAMPLE/` contains a clearly labeled synthetic walkthrough.

> **Sanitize before analysis or publication.** Do not upload confidential
> transcripts publicly. Remove secrets, personal data, proprietary material, and
> private project state from any session record before analysis.

## Repository contents

| File | Role |
|---|---|
| `CONTEXT-DRIFT-SCANNER-SPEC.md` | Full specification and usage protocol |
| `EVALUATION-CONTRACT-TEMPLATE.md` | Reusable blank governing-contract template (methodology-agnostic) |
| `REPORT-SCHEMA.json` | Structural schema for evaluation reports (structure only, never semantics) |
| `EXAMPLE/README.md` | Synthetic example demonstrating the protocol format only |
| `poc/` | Sealed synthetic POC environment: fixtures with pre-established expected results, manual evaluation procedure, harness interface contract |
| `CITATION.cff` | Citation metadata |

## Public routes

- **Contextual Thinking Solutions (Hugging Face):** <https://huggingface.co/Contextualjosh79>
- **Operator's GitHub profile:** <https://github.com/joshuagrant1979-png>
- **AI Governor Package:** <https://github.com/joshuagrant1979-png/AI-Governor-Package>

Relationships, stated accurately:

- The AI Governor Package is a public governance package for AI-assisted work.
- The Context Drift Scanner is a separate evaluation specification intended to
  measure adherence to a supplied governing contract. It does not prove or
  disprove the Governor Package, and it remains usable with methodologies other
  than the Governor Package.
- Contextual Thinking Solutions is the public organization surface.

## Status and claim discipline

This repository publishes a specification and an evaluation protocol. It is not
scientifically validated, not independently reproduced, not proven to prevent
drift, and not verified to work across every model. Independent examination and
implementation are welcome.

**Inspect it. Implement it. Test it. Break it. Report what happens.**