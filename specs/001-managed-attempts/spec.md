# 001 Managed attempts

Status: implementation candidate

As a developer I can reproduce a permitted, refused or retried attempt
without a factory checkout. As an integrator I can detect a changed
observation before admitting an assembly. Follow the
[change](../../openspec/changes/extract-managed-attempts/proposal.md).

- FR-1 accepts one candidate.1 input from a file or standard input. Return
  a report, never execute work. A modeled refusal is valid evidence.
- FR-2 verifies a family or the entire local inventory and optionally checks
  the independent reader. Missing inputs and readers fail closed.
- FR-3 records public source correspondence and permits a consumer to revert
  to its previous assembly without changing the parent contract release.

Acceptance requires clean installation and offline execution, exact parity
for all 144 observations, and negative cases for invalid input, altered
expectations and unavailable verification.
