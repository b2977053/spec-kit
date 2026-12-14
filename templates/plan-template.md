# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `__SPECKIT_COMMAND_PLAN__` command; its definition describes the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: [e.g., Python 3.11, Swift 5.9, Rust 1.75 or NEEDS CLARIFICATION]

**Primary Dependencies**: [e.g., FastAPI, UIKit, LLVM or NEEDS CLARIFICATION]

**Storage**: [if applicable, e.g., PostgreSQL, CoreData, files or N/A]

**Testing**: [e.g., pytest, XCTest, cargo test or NEEDS CLARIFICATION]

**Target Platform**: [e.g., Linux server, iOS 15+, WASM or NEEDS CLARIFICATION]

**Project Type**: [e.g., library/cli/web-service/mobile-app/compiler/desktop-app or NEEDS CLARIFICATION]

**Performance Goals**: [domain-specific, e.g., 1000 req/s, 10k lines/sec, 60 fps or NEEDS CLARIFICATION]

**Constraints**: [domain-specific, e.g., <200ms p95, <100MB memory, offline-capable or NEEDS CLARIFICATION]

**Scale/Scope**: [domain-specific, e.g., 10k users, 1M LOC, 50 screens or NEEDS CLARIFICATION]

## Error Handling and Recovery

<!--
  ACTION REQUIRED: Classify the feature's relevant failure scenarios in all four
  categories below. Replace the prompts with concrete decisions; mark a category
  not applicable only with a reason. "Log the error" alone is never sufficient.
  Specify the operation, trigger, response to the caller, state and side effects,
  log severity, and validation scenario for each applicable failure.
-->

| Category | Required design decisions |
|----------|---------------------------|
| Transient errors | Identify retryable failures (e.g., network timeout or deadlock). Use bounded exponential backoff with jitter or a circuit breaker; define timeouts, limits, and exhaustion/open-circuit behavior. Log warnings. Preserve state while retrying; use fallback or propagate failure when recovery is exhausted. Define idempotency, rollback, or reconciliation for uncertain outcomes before retrying side effects. |
| Permanent infrastructure errors | Identify non-retryable configuration, credential, connection, or storage failures. Fail the affected operation fast without blind retries, define its resulting state and caller error, log at error/fatal level, and define an actionable alert and its operational recipient. |
| Fatal / panics | Identify failures that make process state unsafe (e.g., memory corruption or inconsistent core state). Stop using the affected state and safely terminate the process rather than continue. Specify best-effort fatal diagnostics and the external supervisor's restart and recovery behavior, including what happens if no supervisor is available. |
| Validation / domain errors | Identify invalid inputs and violated business rules. Reject them without business-state changes or terminating the service; define a readable caller diagnostic and stable error code (e.g., HTTP 4xx where applicable), plus info/warning audit logging. |

For each applicable scenario, define observable checks for the response and
state transition, including recovery exhaustion and negative paths. Do not log
secrets or sensitive input; distinguish logs from alerts. If a capability such
as alerting or process supervision is not available, record the deployment
dependency and unresolved decision rather than claiming it exists.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

[Gates determined based on constitution file]

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (__SPECKIT_COMMAND_PLAN__ command output)
├── research.md          # Phase 0 output (__SPECKIT_COMMAND_PLAN__ command)
├── data-model.md        # Phase 1 output (__SPECKIT_COMMAND_PLAN__ command)
├── quickstart.md        # Phase 1 output (__SPECKIT_COMMAND_PLAN__ command)
├── contracts/           # Phase 1 output (__SPECKIT_COMMAND_PLAN__ command)
└── tasks.md             # Phase 2 output (__SPECKIT_COMMAND_TASKS__ command - NOT created by __SPECKIT_COMMAND_PLAN__)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
# [REMOVE IF UNUSED] Option 1: Single project (DEFAULT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [REMOVE IF UNUSED] Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
