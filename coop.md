# AI Engineering Hub: The Token Cooperative

## 1. Vision and strategy

The Token Cooperative proposes a decentralized engineering effort to use
approved organizational AI capacity, such as GitHub Copilot and Azure AI,
to build tooling that solves shared engineering bottlenecks.

**AI-first execution:** An AI agent can draft code, run tests, and iterate in
an approved environment. The engineer scopes access, reviews the results, and
owns the decision to apply changes.

**Capacity and outcomes:** Coordinate work within each tool's entitlements and
budget; do not share credentials. Track AI usage and cost alongside outcomes
such as time saved, recurring tasks automated, and reuse by other teams.

1. **Analysis and planning:** Choose context and reasoning settings that fit
   the approved inputs, complexity, and budget. Capture the architecture and
   unresolved questions before implementation.
2. **Implementation:** Use smaller tasks and less expensive settings where
   they still produce verifiable results.

## 2. Document-driven AI

Before generating implementation code or scripts, document:

1. **Current state:** Map dependencies, bottlenecks, and gaps in the evidence.
2. **Plan:** Describe the proposed change, its risks, and how it will be
   verified and rolled back if needed.
3. **To-do list:** Break the plan into actionable tasks with checks for
   completion.

A human must review and approve the to-do list before implementation begins.
Check the plan against the applicable architecture standards and the
[security and privacy guidance](SECURITY.md).

## 3. Collaborative intake

The cooperative is opt-in. Ask colleagues where they repeatedly lose time:
CI/CD friction, testing delays, or navigating legacy code, for example.
Work with them to define a useful pilot and agree on how to tell whether it
helped. Use the [idea checklist](CONTRIBUTING.md) to capture the proposal.

## 4. Proposed engineering backlog

### A. Cross-application dependency analysis

- **Goal:** Map dependencies and shared patterns across four related
  applications and their infrastructure.
- **First step:** Start with an approved, read-only inventory. Compare
  interfaces and deployment dependencies across the applications without
  copying their repositories into this one.
- **Deliverable:** A dependency map and handoff notes identifying shared
  components and candidates for reuse.

### B. Azure AI integration and repository tooling

- **Goal:** Establish repeatable Azure AI integration patterns using one
  pilot repository.
- **First step:** Trial repository-level AI skills and IDE guardrails within
  an approved sandbox, with human review before changes are applied.
- **Deliverable:** Reviewed scaffolding, workflows, and guardrail guidance
  that architects can reuse.

### C. Synthetic relational data builder

- **Goal:** Unblock local performance testing with production-scale relational
  data that is generated from scratch, rather than masked production records.
- **First step:** Use an approved schema or fictional equivalent and define
  synthetic distributions. Keep real records and sensitive schema details
  out of prompts and fixtures.
- **Deliverable:** A repeatable generator targeting at least 500,000 rows,
  with checks for referential integrity and agreed testing requirements.

### D. ServiceNow deployment ticket drafting

- **Goal:** Reduce the time between a pull request and deployment by drafting
  more complete change tickets.
- **First step:** Confirm required fields with the Change Advisory Board (CAB)
  and use approved templates and redacted examples. Do not scrape private
  Microsoft Teams chats.
- **Deliverable:** A reviewed rulebook and a ticket draft for a human to
  verify and submit.

### E. Guided application scanning

- **Goal:** Identify security and performance issues in participating
  repositories.
- **First step:** Agree on scope with repository owners, then review code,
  dependencies, and configuration and profile performance in approved test
  environments.
- **Deliverable:** Prioritized findings with remediation recommendations and
  verification steps. Share sensitive findings privately.
