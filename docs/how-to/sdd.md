# How to understand Spec-Driven Development

Spec-Driven Development **flips the script** on traditional software development. For decades, code has been king — specifications were just scaffolding we built and discarded once the "real work" of coding began. Spec-Driven Development changes this: **specifications become executable**, directly generating working implementations rather than just guiding them.

## Core Philosophy

Spec-Driven Development is a structured process that emphasizes:

- **Intent-driven development** where specifications define the "*what*" before the "*how*"
- **Rich specification creation** using guardrails and organizational principles
- **Multi-step refinement** rather than one-shot code generation from prompts
- **Heavy reliance** on advanced AI model capabilities for specification interpretation

Spec Kit does not prescribe how teams preserve or mutate `spec.md`, `plan.md`,
and `tasks.md` after requirements change. See
[Persisting Specifications](persisting-specs.md) for the concepts and
[Evolving Specs in Existing Projects](evolving-specs.md) for the
existing-project evolution workflows.

When components expose interfaces to external consumers, use
[Contract-Driven Development](contract-driven-development.md) to
agree on their observable obligations before implementing each side. This
applies regardless of architecture or repository layout.

## Design error handling and recovery

An error-handling design must describe the system's response and state, not
just say "log the error". The implementation plan template prompts you to
classify relevant failures in four categories and explain why any category
does not apply:

| Category | Response and state | Diagnostics |
| --- | --- | --- |
| Transient | For retryable failures such as a timeout or deadlock, use bounded exponential backoff with jitter or a circuit breaker. Preserve state during retries; on exhaustion or an open circuit, fall back or propagate the failure. | Warning log. |
| Permanent infrastructure | For failures such as invalid configuration, expired credentials, or a full disk, fail the affected operation fast; do not blindly retry. Specify the resulting state and caller error. | Error/fatal log and an actionable alert to operations. |
| Fatal / panics | When core state is unsafe, stop using it and safely terminate the process rather than continue with potentially corrupted data. Specify recovery and restart by an external supervisor. | Best-effort fatal log before termination. |
| Validation / domain | Reject invalid input or business-rule violations without changing business state or stopping the service. Return a readable diagnostic and stable error code, such as an HTTP 4xx where appropriate. | Info/warning log for audit and tracing. |

Set retry and timeout limits, and make retries safe through idempotency,
rollback, or reconciliation when a side effect's outcome is unknown. A circuit
breaker needs explicit open and recovery behavior; it does not itself guarantee
a retry. Fatal logging and supervised restarts depend on the execution
environment and cannot be guaranteed after every crash. Identify the alert
destination, operational owner, and supervisor, or record the missing
deployment dependency. Do not include secrets or sensitive input in logs or
diagnostics.

Carry these decisions into implementation tasks and validation scenarios:
check the caller response, persisted state, and recovery or escalation for
each relevant failure, including exhausted retries. These are design
requirements for the feature being planned, not a claim that the Specify CLI
already provides an alerting service or supervisor.

## Development Phases

| Phase | Focus | Key Activities |
|-------|-------|----------------|
| **0-to-1 Development** ("Greenfield") | Generate from scratch | <ul><li>Start with high-level requirements</li><li>Generate specifications</li><li>Plan implementation steps</li><li>Build production-ready applications</li></ul> |
| **Creative Exploration** | Parallel implementations | <ul><li>Explore diverse solutions</li><li>Support multiple technology stacks & architectures</li><li>Experiment with UX patterns</li></ul> |
| **Iterative Enhancement** ("Brownfield") | Brownfield modernization | <ul><li>Add features iteratively</li><li>Modernize legacy systems</li><li>Adapt processes</li></ul> |

## Experimental Goals

Our research and experimentation focus on:

### Technology Independence

- Create applications using diverse technology stacks
- Validate the hypothesis that Spec-Driven Development is a process not tied to specific technologies, programming languages, or frameworks

### Enterprise Constraints

- Demonstrate mission-critical application development
- Incorporate organizational constraints (cloud providers, tech stacks, engineering practices)
- Support enterprise design systems and compliance requirements

### User-Centric Development

- Build applications for different user cohorts and preferences
- Support various development approaches (from vibe-coding to AI-native development)

### Creative & Iterative Processes

- Validate the concept of parallel implementation exploration
- Provide robust iterative feature development workflows
- Extend processes to handle upgrades and modernization tasks
