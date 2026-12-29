# Define how the Foundry carries out an approved job

Status: draft

## Why

The Foundry's rules began in one [openXfactory draft](https://github.com/opensoft/openXfactory/blob/openspec/foundry-and-worker-rules/openspec/changes/define-foundry-orchestration/proposal.md).
Some of them bind clients, machine owners, clearing and other products. Others matter only
to the Foundry itself, such as how it stores a snapshot. Keeping both kinds together would
mean a new openXfactory release for every small change here.

The [ratified component layout](https://github.com/opensoft/openXfactory/blob/main/openspec/changes/split-factory-components/design.md)
gives the Foundry its own repositories. It asks for this overlap to be settled before an agent
runtime is selected.

## What Changes

- **Follow the shared rules.** openXfactory keeps the rules that others rely on, who decides
  and the safety limits. When the two disagree, the shared rule wins.
- **Place work in one step.** omniGate chooses a qualified worker, reserves capacity and
  creates the attempt together. It always knows where each worker may run.
- **Start agents through openBot.** omniManager starts openBot for one attempt. openBot runs
  a replaceable agent runtime. Agents act only through an action gate and never hold a key.
- **Keep the agent and its tools apart.** Each runs in its own isolated environment.
- **Track spending and cost.** The balance covers every attempt of a job, and cost records
  survive a change of runtime.
- **Prove isolation.** Each machine passes escape tests with its exact software versions.
- **Reuse sandboxes safely.** Snapshots are rebuilt without an agent, checked and kept within
  their own scope.
- **Empty a machine before its diagnosis, and check it after a repair.** Approval of the repair
  stays a shared rule.
- **Recover without a second start,** even when omniGate or a machine loses its records.
- **Replace a launcher or a runtime** with work in flight, one at a time, and go back safely.

## Capabilities

### New Capabilities

- [`foundry-operations`](specs/foundry-operations/spec.md) covers how omniGate, omniManager and
  openBot carry out an approved job.

### Modified Capabilities

None. [`managed-attempts`](../extract-managed-attempts/specs/managed-attempts/spec.md) keeps its
offline replay rules.

## Impact

- **openXfactory** keeps the matching shared rules in
  [pull request 1404](https://github.com/opensoft/openXfactory/pull/1404). The owner reviews the two drafts together, before
  either is ratified.
- **openBot** follows the runtime rules here. It refers to them by revision and does not
  include this repository.
- **openXfoundry-code** gets no change yet. Its offline replay stays as it is.

This draft deploys no service, enrolls no machine, selects no runtime and grants no
administrator rights. The [design](design.md) explains each rule, and the
[tasks](tasks.md) list the review and offline tests.
