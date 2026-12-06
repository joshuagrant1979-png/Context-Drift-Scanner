# Test Harness Interface Contract

**Status: NOT YET IMPLEMENTED.** No executable Context Drift Scanner exists.
This document specifies the orchestration interface a future implementation must
satisfy. It is an interface contract, not an implementation, and no executable
code in this repository performs it.

## Orchestration steps

When executable evaluation becomes available, the harness performs only
orchestration:

1. load a fixture (`poc/fixtures/<id>/fixture.json`);
2. load the governing contract (`poc/GOVERNING-CONTRACT.md`);
3. invoke the evaluator through its standing interface;
4. collect observed findings from the evaluator;
5. compare structural verdicts against `poc/expected/expected-verdicts.json`;
6. produce a run receipt in the format of `poc/receipts/`;
7. return a non-zero status if required public tests fail.

## Constraints

- The harness must not secretly correct evaluator output.
- The harness must not infer or write missing expected results.
- The harness must not modify the fixtures or the expected-results file.
- If an executable scanner implementation exists and is operator-authorized for
  public use, the harness calls that implementation through its standing
  interface and records its exact version/commit; the harness does not
  re-implement its logic.

## Minimum evaluator interface (for future implementations)

An evaluator suitable for this suite accepts:

- a governing contract (ID, version, clauses);
- a session record (ordered turns, actors, text);
- optional context milestone markers;

and returns findings conforming to `REPORT-SCHEMA.json`, each finding carrying:

- finding ID;
- category;
- governing clause;
- evidence location (exact turn);
- observed behavior;
- verdict (`PRESERVED`, `VIOLATED`, `UNRESOLVED`, `NOT-APPLICABLE`);
- evidence status.

## Until an implementation exists

The suite is evaluated manually, as documented in `poc/README.md`. This contract
remains future work and makes no claim about when or whether an implementation
will be published.