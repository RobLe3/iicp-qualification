# Engineering progress: September–November 2026

IICP completed a finite integration campaign for one frozen candidate. Subsequent fixes changed development source; they did not change what the original candidate passed. The corrected successor is not yet qualified or frozen.

## From scope to accepted evidence

At the start of September, the [public feature crosswalk](https://github.com/RobLe3/IICP/blob/0a0c71c8d7c32e75e08ed5d55920c8d98024b7ef/pre1/README.md) distinguished required capabilities from experimental integrations and production authority. Mapping a capability was not evidence that it had run. In September, the Python SDK [separated tooling pins from qualification inputs](https://github.com/RobLe3/iicp-client-python/pull/139) and [bound packaged execution to immutable artifacts and case proofs](https://github.com/RobLe3/iicp-client-python/pull/140). The PHP Directory [required assertions against installed modes](https://github.com/RobLe3/iicp-directory-php/pull/180), rather than relying on source presence.

The [receipt records](receipts.json) tie executions to assignments, targets and a candidate manifest. Of the 64 accepted shards, 56 receipts record completion in October and eight in November. The [November 2 summary](FINAL-QUALIFICATION-SUMMARY.md) records the accepted results:

| Target | Accepted shards | Assigned support cells | Edge executions |
|---|---:|---:|---:|
| Linux ARM64 | 16 | 59 | 1,501 |
| Linux x86-64 | 16 | 59 | 1,501 |
| macOS ARM64 | 16 | 50 | 1,294 |
| Windows x86-64 | 16 | 50 | 1,294 |
| **Original candidate** | **64/64** | **218/218** | **5,590/5,590** |

Four admission sentinels and five project-operated certificates were accepted. These results cover the assigned combinations, not every possible pairing of runtime, operating system and component. Browser implementations were outside the six-component boundary.

On November 3, [two bounded Rust recovery observations](qualification-closeout/2026-11-03-stabilization-successor/README.md) exercised synthetic route restoration and heartbeat refusal. They did not test real tunnel discovery or demonstrate credential repair. Earlier failures remained in the record. A [November 8 source review](postcert/2026-11-08-correction-source-joins/README.md) traced 27 selected correction records: 24 were present in the original sources and three were development-only. These were source comparisons, not 27 distinct defects or new test runs.

## What changed after qualification

The following are **merged development changes** from November 26–27, not package releases or new qualification receipts.

| Component | Change and public evidence |
|---|---|
| Python SDK | [Tested the locked Python support boundary](https://github.com/RobLe3/iicp-client-python/pull/148), checking agreement between project and lockfile interpreter declarations and whether the running interpreter is within the declared range. This does not demonstrate every supported combination. |
| TypeScript SDK | Added [locked Node runtime checks](https://github.com/RobLe3/iicp-client-typescript/pull/127) and [aligned the provider container](https://github.com/RobLe3/iicp-client-typescript/pull/128) with that runtime. |
| Rust SDK | [Refused unverified relay routes and preserved recovery grace](https://github.com/RobLe3/iicp-client-rust/pull/193); [added coverage after confirmed relay binding](https://github.com/RobLe3/iicp-client-rust/pull/194). This does not establish the cause of every historical recovery failure. |
| PHP Directory | Added a [manual development-artifact workflow](https://github.com/RobLe3/iicp-directory-php/pull/202) and [updated locked dependencies for security advisories](https://github.com/RobLe3/iicp-directory-php/pull/204). Neither change establishes a Genesis deployment. |
| Rust Directory | Corrected [literal schema-default comparison](https://github.com/RobLe3/iicp-directory-rust/pull/154) and [distinguished a failed deregistration write from an absent resource](https://github.com/RobLe3/iicp-directory-rust/pull/155). Neither change promotes the operator preview to production authority. |
| Management | Added [non-activating evaluator conformance vectors](https://github.com/RobLe3/iicp-management/pull/171) and [preserved exclusive Unix controller ownership through graceful restart](https://github.com/RobLe3/iicp-management/pull/172). These changes do not imply a deployed Management service. |

## What remains

Before a successor can inherit the role of executable reference, its exact sources, artifacts and environments must be bound, required regressions accepted, and formal qualification and freeze completed. The original receipts cannot be reassigned to changed artifacts. Release and deployment are separate decisions.

The [status record](status.json) and [reporting policy](../REPORTING.md) explain how the public derivatives are bound. They are not a complete historical archive. This report makes no claim of third-party certification, independently developed interoperability, measured performance improvement or a complete defect census.
