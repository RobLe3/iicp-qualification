# IICP qualification

Public, source-linked reporting for IICP's pre-1.0 integration and qualification campaign.

## Current state

**[Read the current qualification report](reports/STATUS.md)** for accepted coverage, platform progress, the latest registered blocker and the next required gate. [Machine-readable status](reports/status.json), [receipt derivatives](reports/receipts.json) and [activity history](reports/events.json) support inspection without access to the private coordination repository.

Qualification asks whether the frozen candidate passes its declared finite set of support and edge-case assertions. It does not, by itself, establish independent interoperability, external certification or release readiness.

For the September–November chronology, read [Engineering progress: original qualification and later development changes](reports/QUALITY-PROGRESS-2026-09-TO-2026-11.md). It separates the frozen candidate’s results from fixes merged afterward and explains what still requires successor qualification.

## What this repository owns

This repository owns public reporting and its validation. It **does not own qualification acceptance**. Accepted counts are derived from the merged ledgers in the private `RobLe3/iicp.network` coordination repository and checked using that repository's existing validators.

The private local evidence archive remains separate. Original receipts, failed output, authorization records and journals are not imported here. Public records are deliberately minimized derivatives with source digests. Those digests identify original evidence; they do not make unavailable original content independently inspectable.

The public report distinguishes accepted evidence, passing-but-unpromoted work, diagnostics, CI, refusals and failures. Historical failures are not rewritten after a correction. The activity index initially contains selected verified records; a complete historical inventory and the later functional reference baseline are not yet delivered.

## Verify the public report

Use Python 3.13 and an isolated environment:

```sh
python3.13 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -B scripts/qualification_status.py check
.venv/bin/python -B -m unittest discover -s tests -v
```

This verifies schema, scope, hashes, generated text and internal accounting. It cannot reproduce the original workloads or validate private evidence that is not distributed here. Maintainer-side source verification additionally uses the pinned private checkout and retained records; see [reporting operations](REPORTING.md).

## Reporting defaults

After a relevant activity completes, the agent records its terminal outcome and runs source-aware reconciliation. Report-only changes can be published automatically under the reviewed, bounded policy. Code, schemas, authority bindings, new narrative and policy changes require review. See [the update policy](REPORTING.md) and [agent instructions](AGENTS.md).

An unchanged input set creates no commit. A reporting failure remains visible in the private handoff and must not interrupt a workload or delay cleanup. The public page is an **as-of record**, not a continuously running monitor.

## Ecosystem sources

- [Protocol and capability boundary](https://github.com/RobLe3/IICP/tree/main/pre1)
- SDKs: [Python](https://github.com/RobLe3/iicp-client-python), [TypeScript](https://github.com/RobLe3/iicp-client-typescript), [Rust](https://github.com/RobLe3/iicp-client-rust)
- Directories: [PHP](https://github.com/RobLe3/iicp-directory-php), [Rust](https://github.com/RobLe3/iicp-directory-rust)
- [Management](https://github.com/RobLe3/iicp-management)

Publication, deployment, adoption, qualification and certification remain separate states. Nothing here authorizes a workload, cloud allocation, evidence promotion, release or deployment.

## PRE-1 qualification evidence

The finite integration campaign is complete; release readiness remains separate.
See [verified qualification status](https://github.com/RobLe3/iicp-qualification/blob/main/reports/STATUS.md)
and its reporting-policy limitations. Historical inventory is not complete.

Read the [final integration qualification summary](reports/FINAL-QUALIFICATION-SUMMARY.md)
for scope, platform distinctions and public verification limits.

## Documentation-agent handoff

Start with the [portable heritage corpus](reports/qualification-heritage/START_HERE.md)
for the source-linked baseline, coverage, reviewed findings and limitations.
Its manifest and offline verifier bind the packaged snapshot; obtain the expected
manifest digest from the reviewed publication rather than trusting a digest
computed from an unverified copy.

[Heritage tooling](HERITAGE.md) describes bounded inventory and private/public
separation. The corpus is a dated documentation foundation, not a complete private
archive or qualification authority. Historical completeness remains false.
Inventory work is tracked in [root issue #1676](https://github.com/RobLe3/iicp.network/issues/1676).

## Stabilization-readiness observations

The [3 November bounded successor supplement](reports/qualification-closeout/2026-11-03-stabilization-successor/README.md) records two passing controlled Rust Node transitions and their limits, preserves the earlier diagnostic failures, and retains all ten owner questions. It adds no qualification credit and does not close the Windows assurance or historical-inventory gaps.

## Post-qualification engineering inputs

[Read the reviewed-input package checkpoint](reports/postprocessing-final/2026-11-04/README.md) for normalized assertions, bounded engineering findings, DMSC source bindings and retained historical accounting. Its delivery progress is separate from historical completeness and release readiness.

## Stabilization observations

[The bounded 4 November findings](reports/stabilization/2026-11-04/README.md) preserve a diagnostic-disclosure failure and locally tested, unmerged correction. They do not alter qualification credit or close the remaining owner questions.

## Rust diagnostic correction

[Governed merge and successor qualification boundary](reports/stabilization/rust185-governed-closure-2026-11-04/README.md) records the narrow registration diagnostic fix, preserved failed validation and remaining candidate-impact gates.

## Post-processing continuation

[Staged milestone plan and documentation-agent supplement](reports/postprocessing-next/2026-11-05/README.md) separates completed inputs from pending lifecycle diagnostics and analysis. This additive plan is under review; it does not alter the sealed corpus or qualification results.

## Reviewed criterion and DMSC assessments

[The 5 November assessment package](reports/postprocessing-assessments/2026-11-05/README.md) distinguishes 41 reviewed criterion dispositions from 20 supported criteria, and 27 reviewed DMSC assessments from unestablished external interoperability. This additive package is under publication review.

## Lifecycle diagnostic follow-up

[The reviewed 5 November lifecycle supplement](reports/stabilization/2026-11-05-lifecycle/README.md) separates the instrumented CLI result, SUP76 recovery and a failing FALLBACK availability observation. It preserves the original uncertain results, unexecuted cases and unresolved owner requirements. These diagnostics add no qualification credit.

See the [reviewed FALLBACK successor closeout](reports/stabilization/2026-11-05-fallback-successor/README.md) for bounded corrected outcomes, preserved original failures and remaining relay-eligibility limits.

## Post-certification source-semantic checkpoint

[Read the 5 November source and recorded-proof analysis](reports/postcert/2026-11-05-source-semantics/README.md) for exact test-body limits, Directory assertion-depth differences and existing accepted case-proof linkage. This is an informative supplement, not a frozen executable baseline or new qualification credit.

## Selected confidentiality and identity assertions

[Read the reviewed capability-source slices](reports/postcert/2026-11-05-capability-slices/README.md) for selected confidentiality and identity-lifecycle predicates, exact source links and public coordinate-count verification. Shared fixtures do not imply identical assertion coverage or actual process restarts. This is partial source analysis, not a new qualification result or frozen reference baseline.

## Successor-source and owner-boundary audit

[The 6 November source and owner audit](reports/postcert/2026-11-06-source-owner-audit/README.md) compares six pinned component sources, preserves intermediate changes and separates six owner questions from whole-issue completion. It grants no artifact equivalence, qualification credit or execution authority.

## SDK network and readiness assertion scope

[The reviewed network/readiness source supplement](reports/postcert/2026-11-06-sdk-network-readiness/README.md) connects twelve existing SDK cases to catalog obligations, exact source assertions and recorded assignments. It distinguishes schema-invalid response checks from truncation, DNS classifiers from resolver tests, and initial token recovery from the complete public-route lifecycle. It adds no execution, qualification credit or frozen-baseline claim.

## Node-configuration assertion scope

[The node-configuration source capsule](reports/postcert/2026-11-06-node-configuration/README.md) distinguishes nine existing saved-identity and runtime-policy assertions. Missing files, missing required fields, malformed JSON, injected write failures, directory collisions and read-only staging are not interchangeable conditions. The capsule adds source context for 576 previously published coordinates, not new execution or qualification credit.

### Executable reference preparation

[Offline rate-helper reference slice](reports/postcert/2026-11-06-rate-helper-witnesses/README.md) preserves five exact source fragments and fixed synthetic controls. It is not a frozen baseline or new qualification evidence.

### Successor policy determination

[Conditional successor requirements](reports/postcert/2026-11-06-successor-policy/README.md) distinguish artifact-row retention from candidate-bound certification. This is an informative determination, not execution authority.

## Capability and selection reference slice

[Bounded helper observations](reports/postcert/2026-11-06-capability-selection/README.md) distinguish matching/selection checks from unexecuted Directory wire and storage obligations, preserve an observed diagnostic difference, and document local environment and private-evidence limits. They add no qualification credit.

## Enclosing capability contract evidence

[Directory registration/preservation and SDK selection paths](reports/postcert/2026-11-07-enclosing-capability/README.md) distinguish five accepted assignment bodies from complete capability conformance, retain a measured name-guard difference, and keep static source, pure unit observations and original qualification credit separate.

## Actual SDK caller reference

[The reviewed caller slice](reports/postcert/2026-11-07-sdk-callers/README.md) records fifteen ordinary local outcomes across the three SDK submit implementations, including authorized selection and refusal controls. Synthetic transport, retained bootstrap failure and environment limitations remain explicit. This adds no qualification credit or complete-baseline claim.

## Directory registration witnesses

[Read the reviewed PHP/Rust kernel observations](reports/postcert/2026-11-07-directory-kernels/README.md) for distinct SQLite, in-memory and MySQL method evidence, preserved failed attempts and fresh-connection limits. These zero-credit observations are not a complete capability baseline or cross-platform equivalence claim.

## Capability assertion depth

[Read the source-linked assertion bridge](reports/postcert/2026-11-07-capability-assertions/README.md) for selected requirements, bounded observations, partial checks and missing witnesses across the three local Directory profiles. The offline semantic replay introduces no new qualification gate or credit.

## Six-component owner audit

[The dated owner-body audit](reports/postcert/2026-11-07-owner-audit/README.md) indexes 276 public issue bodies and 17 selected correction-source joins. Closed tracker state and source inclusion do not establish complete defect clearance, new qualification credit or historical completeness.

## SDK release and recovery assertion depth

[The reviewed three-SDK source analysis](reports/postcert/2026-11-07-release-recovery/README.md) distinguishes selected metadata, injected-failure and persistence assertions across 19 case definitions. It adds source traceability, not qualification credit or complete offline-install, rollback or recovery guarantees.

## Materialized assertion context

[The source-bound execution-context successor](reports/postcert/2026-11-07-materialized-assertions/README.md) completes the declared 147-definition source-reference index and distinguishes raw fixtures from staged consumers and installed probes. Read it before treating earlier raw-source limits as complete descriptions of accepted execution. It adds no qualification credit or complete-baseline claim.

## Lifecycle obligation reference

[The source-bound lifecycle obligation supplement](reports/postcert/2026-11-07-lifecycle-obligations/README.md) separates the proposed profile, explicit opt-in amendment, fixture consumers and admitted scenario selectors. It maps partial semantic predicates without treating source presence, cancellation reports or pure accounting decisions as newly executed qualification.

## Stabilization successor decision inputs

[The dated source and qualification decision](reports/postcert/2026-11-07-successor-decision/README.md) separates six qualified sources, later public development changes and seventeen unselected artifact slots. It preserves candidate-bound qualification and the remaining source, regression, review and execution gates; it does not launch or freeze a successor.

## Functional-reference assembly

[The obligation-oriented reference reader](reports/postcert/2026-11-07-functional-reference/README.md) joins all 147 reviewed definitions to existing evidence while keeping raw predicates, staged context, scope limitations and 22 supported/conditional versus six boundary dispositions separate. This is a proposed original-candidate reference, not a frozen successor or new qualification credit.

## Reference reproducibility supplement

[Reviewed obligation crosswalk and artifact availability](reports/postcert/2026-11-08-reference-reproducibility/README.md) joins nine existing slices without replaying them and records 15/17 original artifact byte identities at examined locators. It does not establish complete preservation, a frozen successor or new qualification credit.

## Additional historical correction-source joins

[Seven reviewed source joins](reports/postcert/2026-11-08-correction-source-joins/README.md) extend the selected register to 27 owner records: 24 correction-source inclusions and three development-only corrections. They add no body-review coverage, native execution, qualification credit or whole-issue acceptance.

## Retained original-artifact and historical validation supplement

See the [reviewed retained-evidence supplement](reports/postcert/2026-11-08-retained-execution-proof/README.md) for the additive17/17 current-byte result and bounded database/native-artifact provenance. This does not establish complete historical custody or a frozen successor.

## Original materialization and reference scope

The [original29-file materialization verification](reports/postcert/2026-11-08-original-materialization/README.md) adds package/build-companion closure and clarifies remaining runtime and successor gates. It changes no accepted qualification or release authority.

## Original restoration-input audit

[Typed identities and retained original metadata](reports/postcert/2026-11-08-restoration-inputs/README.md) separates hash roles, ten retained macOS bindings and environment/runtime metadata from unproved runtime restoration. It preserves unresolved historical locators without changing qualification credit.

## Remaining component-owner contracts

[Evidence classes, runtime bounds and accepted package context](reports/postcert/2026-11-08-owner-contract-evidence/README.md) explains the nineteen unchecked clauses without treating them as nineteen product defects or changing release requirements.

## Directory semantic and operational boundaries

[Shared fixture definitions, actual accepted-adapter scope and separate operational gates](reports/postcert/2026-11-08-directory-contract-semantics/README.md) reconcile six owner conjunctions without new execution, credit or checkbox completion.

## Finite catalog source alignment

[Source properties, effective context and precise evidence gaps](reports/postcert/2026-11-08-finite-catalog-semantics/README.md) cover the36 existing scenarios without changing accepted credit or publishing controlled catalog wording.

## Required callers and current release dependencies

[Required caller guards, finite recovery/authority predicates and the refreshed dependency horizon](reports/postcert/2026-11-08-caller-source-and-release-horizon/README.md) preserve existing credit and separate source findings from actual runtime evidence.

### Executed finite reference witnesses

[Five local witness groups / 14 unit methods](reports/postcert/2026-11-08-executable-reference-witnesses/README.md) now supplement the source/design review. Their explicit limits, zero qualification credit and controlled-archive reproduction boundary remain separate from original qualification and corrected-baseline freeze.

### Reference continuity and credential witnesses

[The additive reference supplement](reports/postcert/2026-11-08-reference-continuity/README.md) links existing observations, records three bounded opt-in ticket-v2 verifier methods, and checks three frozen SDK package metadata bindings. It adds no qualification credit, default-v1 assurance, historical-completeness declaration or corrected-successor freeze.
