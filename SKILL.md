---
name: phase-gated-real-acceptance
description: Plan and execute multi-stage pipeline refactors with real-input stage gates, first-failure isolation, provenance-preserving artifacts, and anti-gaming acceptance. Use for complex AI/data workflows with recurring upstream defects or misleading green tests; do not use for small isolated fixes.
---

# Phase-Gated Real Acceptance

Use this workflow when a system crosses several dependent stages and downstream behavior can conceal upstream defects.

## Establish the contract

Before editing code:

1. Write the single intended production path from input to user-visible output.
2. Name optional, legacy, shadow, fallback, and diagnostic paths separately. Do not let them silently contribute formal results.
3. Define what is explicitly out of scope for the current round.
4. Identify the real input, real data snapshot, normal product entrypoint, and user-visible acceptance surface.
5. Define immutable run identity and provenance fields sufficient to prove every stage used the same input and data snapshot.

For a new plan, use [references/execution-plan-template.md](references/execution-plan-template.md). Adapt the phases to the actual dependency graph; do not copy a fixed phase count.

## Build gates from dependency order

Split the path at boundaries where an observable artifact can prove the next stage received correct input. For every phase specify:

- input artifact and provenance;
- output artifact and required invariants;
- allowed modules to change;
- downstream modules that must not change;
- real integration test;
- exit condition;
- known failure routing.

Always repair the earliest failing phase. A later prompt, model pass, filter, deduplication layer, or quality gate must not compensate for a missing or incorrect upstream artifact.

## Execute one phase

Use this exact control loop:

1. Reproduce the failure with the fixed real input.
2. Preserve the failed run and identify the first incorrect artifact.
3. Record the phase-local change boundary before editing.
4. Fix the root cause only in the responsible phase.
5. Run focused unit and contract tests.
6. Run the same real phase integration test without changing input, assertions, data snapshot, or expected semantics.
7. Inspect the produced artifact itself, including representative source evidence; counts alone are insufficient.
8. Check that previously passed upstream artifacts did not change unexpectedly.
9. Mark the phase passed only when all completion evidence exists.

Do not proceed when the phase gate fails. If two repair attempts for the same root cause fail, stop and write a blocker report instead of adding another fallback or special case.

## Require four completion layers

A capability is complete only when all four are demonstrated:

1. **Implementation:** the component exists and focused tests pass.
2. **Production wiring:** the normal API, worker, or job path actually calls it with the intended flags.
3. **Real artifact:** a real run contains the component's actual input and output with traceable provenance.
4. **Correct outcome:** evidence, routing, and user-visible result match the acceptance contract.

Report partial states literally. "Implemented but not wired," "wired but not verified," and "ran but failed acceptance" are not completion.

## Protect test truthfulness

- Keep expected answers and evaluation labels unavailable to production code until after the run finishes.
- Do not add identifiers, values, names, or branches that apply only to the acceptance sample.
- Do not replace real parsing, retrieval, data, model calls, or product entrypoints with business mocks in final acceptance.
- Do not weaken assertions, reduce candidates, change thresholds, skip cases, or retain only the successful rerun to create a green report.
- Treat invalid tests and failed functionality as separate outcomes.
- Validate semantic identity, source evidence, route, and conclusion; existence and item counts are supporting evidence only.

## Separate business judgment from diagnostics

Define explicit outputs for:

- confirmed business findings;
- confirmed compliant or not-applicable trace;
- evidence-complete but indeterminate items for human review;
- missing data, parsing, structure, service, or model failures for system diagnostics.

Do not expose system failures as business findings. Do not let a model invent deterministic values or conclusions when structured evidence is absent. In mixed decisions, restrict the model to the semantic or applicability choice and let deterministic code perform arithmetic and comparison.

## Verify the real product path

Stage scripts can validate individual gates, but final acceptance must start from the normal product entrypoint and reach the surface the user actually sees. Verify that production defaults do not silently select a legacy route that differs from the accepted path.

After the first full pass, repeat the same fixed run with the same data snapshot. Deterministic identities, evidence, and conclusions must remain stable; permitted model wording variation must not change object, attribute, route, or evidence references.

## Report after every run

Always state:

- what changed and which phase owned it;
- the exact run/artifact location;
- passed, failed, missed, duplicated, and extra cases;
- the first failing phase for every miss;
- whether each issue is code, source data, external service, configuration, or acceptance-data related;
- regressions in previously passed phases;
- actions required from the user;
- the next step and its stop condition.

Use only these phase states: `not_started`, `in_progress`, `passed`, `blocked`.

