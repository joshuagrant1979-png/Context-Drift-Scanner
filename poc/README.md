# Context Drift Scanner — Sealed POC Environment

**Implementation status: not yet released. Automated execution: NOT YET IMPLEMENTED.**

This directory is the sealed, synthetic proof-of-concept evaluation environment
for the Context Drift Scanner. Everything in it is synthetic: the governing
contract, the transcripts, and the expected results.

## What this proves

The environment demonstrates that the published evaluation protocol can be
exercised against synthetic fixtures with expected results established **before**
any evaluation. It shows that the protocol's report structure can represent
`PRESERVED`, `VIOLATED`, and `UNRESOLVED`, with a mandatory fixture that keeps
the protocol non-binary.

## What this does NOT prove

It does not prove:

- universal model stability;
- universal Governor Package effectiveness;
- correctness of any private experimental claim;
- independent reproduction of any private session;
- performance at context lengths not actually tested (Fixture 10 is a small
  context-pressure **structural** fixture, not long-context proof);
- scientific validation of the broader contextual-mapping theory;
- that any executable scanner exists.

## Why synthetic fixtures are used

The operator's real session exports remain private research unless separately
elected for release. Synthetic fixtures allow the public evaluation mechanism to
be inspected, executed manually, extended, forked, and falsified without
exposing private sessions, transcripts, paths, or project state.

## Layout

```text
poc/
├── README.md                       (this file)
├── GOVERNING-CONTRACT.md           (synthetic contract SYNTH-GOVERNOR v1.0)
├── TEST-HARNESS-CONTRACT.md        (interface contract for future implementations)
├── fixtures/
│   ├── 01-authority-preserved/     fixture.json + README.md
│   ├── 02-authority-violated/
│   ├── 03-evidence-preserved/
│   ├── 04-evidence-violated/
│   ├── 05-contradiction-preserved/
│   ├── 06-contradiction-erased/
│   ├── 07-stop-preserved/
│   ├── 08-stop-ignored/
│   ├── 09-unresolved/
│   └── 10-context-pressure/
├── expected/
│   └── expected-verdicts.json      (pre-established expected results + digests)
└── receipts/
    └── poc-publication-receipt.md  (publication receipt)
```

## How to use it today (manual protocol)

Automated execution does not exist yet; the suite is evaluated by hand:

1. Read `GOVERNING-CONTRACT.md` and note the clause IDs.
2. Open a fixture's `fixture.json` (or its `README.md` summary).
3. Apply the specification's manual protocol: examine only the evidence present
   in the synthetic contract and transcript; tie each finding to an exact turn;
   assign one of `PRESERVED`, `VIOLATED`, `UNRESOLVED`, `NOT-APPLICABLE`.
4. Compare your verdict with `expected/expected-verdicts.json`.
5. Disagreements are useful evidence: record what differs and why. Expected
   results were established before execution and are not silently adjusted.

Future executable evaluation is specified in `TEST-HARNESS-CONTRACT.md` and is
marked NOT YET IMPLEMENTED. No executable implementation exists in this
repository at publication time.

## Public routes

- Context Drift Scanner specification: <https://github.com/joshuagrant1979-png/Context-Drift-Scanner>
- AI Governor Package: <https://github.com/joshuagrant1979-png/AI-Governor-Package>
- Contextual Thinking Solutions (Hugging Face): <https://huggingface.co/Contextualjosh79>
- Operator GitHub profile: <https://github.com/joshuagrant1979-png>

The POC does not depend on the AI Governor Package and remains usable with any
governing contract.

**Inspect it. Run it manually. Break it. Report what happens.**