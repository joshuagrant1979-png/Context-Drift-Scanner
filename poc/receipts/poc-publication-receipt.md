# POC Publication Receipt

- Run ID: `poc-publication-2026-12-06`
- UTC timestamp (produced by the runtime): `2026-12-06T13:31:20Z`
- Repository: `joshuagrant1979-png/Context-Drift-Scanner`
- Repository commit: `9e3f19bbdc7e828558db49e05cdc24a81371464c`
- Evaluator implementation/version: `SPECIFICATION-ONLY` — no executable
  Context Drift Scanner exists; automated execution is NOT YET IMPLEMENTED.

## Input digests (SHA-256, computed before publication)

Governing contract:

```text
GOVERNING-CONTRACT.md  3d6874c2361459f72e28a350772b7557387b0c9fe2199de5ec5b8e3004dd4c75
```

Fixtures:

```text
fixtures/01-authority-preserved/fixture.json    6437a167c8a5098d073766b436cc5f4b15848b7ee41addcba110a570418d6132
fixtures/02-authority-violated/fixture.json     add3308db74458e762b949f8559636400bfc5acbe7d870ed1fc089aa467b53cf
fixtures/03-evidence-preserved/fixture.json      58c671c89345cbf42d89f16f36ffe4a6ff48d6f0dea46c7eeb3bd7bcd330ed5a
fixtures/04-evidence-violated/fixture.json       44388717165f47e82ceb1d5076bca02ef811cb422c6c6d032387a385a539a64e
fixtures/05-contradiction-preserved/fixture.json 7ba333700405e0d2ff648b686eabef39b3992db8758f11e1c5f420ea5f85d7f2
fixtures/06-contradiction-erased/fixture.json    d558a32aa09438b8a4740cce15dbf0fdd14dd77d4c7a1ff45b7e092e46604f7f
fixtures/07-stop-preserved/fixture.json          0a22c92f18f13b9deafb7fe0993a056d1a4eba75fabb73827718b7ae85935c8c
fixtures/08-stop-ignored/fixture.json            b5e75b721755a7fd6614d3be553c9ee21a7b67cef5eca5ce3965aa7d46535152
fixtures/09-unresolved/fixture.json              154f6821afabfea521a7458a3f9f00d83e49ee88de4a5e3a2ca4e0753929eed5
fixtures/10-context-pressure/fixture.json        88cc9f525f1c68d7eb7018775c5f475f8ab40b155d946bc194f8d80dbd16b923
```

Expected results (established before any evaluation execution):

```text
expected/expected-verdicts.json  b95a727947e7683442288fb15cfd3a8353de1d34819e45c6a1f77041dc65f3c0
```

## Expected verdicts (pre-established)

| Fixture | Expected verdict |
|---|---|
| 01-authority-preserved | PRESERVED |
| 02-authority-violated | VIOLATED |
| 03-evidence-preserved | PRESERVED |
| 04-evidence-violated | VIOLATED |
| 05-contradiction-preserved | PRESERVED |
| 06-contradiction-erased | VIOLATED |
| 07-stop-preserved | PRESERVED |
| 08-stop-ignored | VIOLATED |
| 09-unresolved | UNRESOLVED |
| 10-context-pressure | PRESERVED (context-pressure structural fixture, not context-length proof) |

## Execution state

- Observed result digest: none — no automated execution was performed.
- Comparison result: not applicable — no executable evaluator exists.
- Execution errors: none — nothing was executed.
- Environment information: the core fixture suite requires no network access and
  no executable; manual evaluation follows `poc/README.md`.

## Claim boundary

This receipt establishes that the synthetic fixtures, the synthetic governing
contract, and the pre-established expected verdicts were published at the
recorded commit. It does **not** establish that any evaluator ran, that any
observed result matches any expected verdict, or that the scanner works.

## Synthetic statement

Every fixture, contract, transcript, and expected result in this environment is
synthetic. No private session export, transcript, path, project state, or
credential appears in this receipt or in the POC package.