# Phase-Gated Execution Plan Template

Use this template to create the project plan. Replace placeholders with project facts and remove sections that do not affect decisions.

## 1. One outcome

```text
real input
  -> stage A artifact
  -> stage B artifact
  -> stage C decision
  -> persisted result
  -> user-visible surface
```

State the one production path being established. List optional or legacy paths and whether they are disabled, diagnostic-only, or explicitly invoked.

## 2. Fixed acceptance inputs

| Item | Fixed value | Provenance field |
|---|---|---|
| Real sample | `<path or ID>` | `<input hash>` |
| Data snapshot | `<snapshot ID>` | `<snapshot hash>` |
| Configuration | `<config>` | `<config hash>` |
| Code | `<revision>` | `<commit>` |
| Product entrypoint | `<API/job/UI>` | `<run ID>` |

The evaluator may read expected answers only after the production run completes.

## 3. Non-goals and forbidden compensation

- Out of scope: `<features not being added>`
- Forbidden downstream compensation: `<model, fallback, filter, dedup, prompt or special case>`
- Allowed reliability handling: `<timeout isolation, bounded retry, diagnostics>`

Reliability handling may record or retry failures; it must not create, delete, or alter business conclusions.

## 4. Phase table

| Phase | Input | Output artifact | Allowed changes | Forbidden changes | Real test | Exit gate |
|---|---|---|---|---|---|---|
| P0 | `<real input>` | `<artifact>` | `<modules>` | `<downstream>` | `<command/path>` | `<semantic invariants>` |

Create phases from actual dependency boundaries, not from a preferred number.

For each phase add:

### Px: `<name>`

- Purpose:
- First known failure:
- Required source evidence:
- Expected output fields and semantics:
- Rejection/diagnostic reasons:
- Previously passed artifacts that must remain unchanged:
- Exit gate:
- Stop condition:

## 5. Four-layer completion matrix

| Capability | Implementation | Production wiring | Real artifact | Correct outcome | Status |
|---|---|---|---|---|---|
| `<capability>` | `<evidence>` | `<call path>` | `<run artifact>` | `<acceptance result>` | `not_started` |

Never collapse the four columns into a single "done" flag.

## 6. Test layers

| Layer | Purpose | Business mocks allowed? | Can prove final completion? |
|---|---|---|---|
| Unit | Pure transformations and reasons | Yes | No |
| Contract | Real schema/data compatibility | No substituted business fields | Phase only |
| Real phase integration | Real input and snapshot through one stage | No | Phase only |
| Product end-to-end | Normal entrypoint to user-visible output | No | Yes |

Define semantic assertions for representative acceptance items. Do not rely only on counts, status codes, or file existence.

## 7. Run artifacts

List the artifacts emitted during execution. Each must carry or resolve to:

```text
run_id
input_hash
upstream_artifact_hash
code_revision
config_hash
data_snapshot_id
generated_at
```

Artifacts reconstructed after the run are not valid acceptance evidence.

## 8. Failure routing

| First failing phase | Allowed repair | Forbidden repair |
|---|---|---|
| Parse/extract | Parser and extraction boundary | Retrieval threshold or model prompt |
| Identity/target | Identity and target compiler | Downstream filtering |
| Retrieval | Index, scope and structural gate | Full-input model rediscovery |
| Pairing/package | Compatibility and package granularity | Final quality gate |
| Deterministic decision | Units, operator, formula and routing | Model final answer |
| Result routing | Output mapping and persistence | Changing upstream conclusion |

Adapt rows to the actual pipeline.

## 9. Two-attempt blocker report

When the same root cause fails after two focused repair attempts, stop and report:

- blocked phase and failed gate;
- real run and artifact locations;
- confirmed and uncertain root-cause facts;
- both attempted repairs and observed results;
- options, impact, and risk;
- effect on previously passed phases;
- decision required from the user.

## 10. Per-run report

```text
Phase:
Change boundary:
Real run ID:
Passed:
Failed/missed:
Duplicates/extras:
First failing artifact:
Cause category:
Regression check:
User action required:
Next step:
Stop condition:
```

## 11. Final acceptance

Require:

- every phase gate passed;
- normal production entrypoint used;
- every accepted result traceable to source evidence;
- diagnostics excluded from business findings;
- no silent fallback or skipped failure;
- repeated fixed-input run stable;
- truthful report includes all failed and invalid runs.

