# Define how the Foundry carries out an approved job

Status: draft

## Why

The Foundry's rules began in one [openXfactory draft](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/proposal.md).
Some of them bind clients, machine owners, clearing and other products. Others matter only
to the Foundry itself, such as how it stores a snapshot. Keeping both kinds together would
mean a new openXfactory release for every small change here.

The [ratified component layout](https://github.com/opensoft/openXfactory/blob/main/openspec/changes/split-factory-components/design.md)
gives the Foundry its own repositories. It asks for this overlap to be settled before an
agent runtime is selected. omniGate has [repositories of its
own](https://github.com/opensoft/openXfactory/pull/1414), and openXfoundry selects one
tested release of it.

## What Changes

- **Follow the shared rules.** openXfactory keeps the rules that others rely on, the rules for
  digital workers, who decides and the safety limits. When the two disagree, the shared rule
  wins.
- **Place work in one step.** omniGate chooses a machine with a worker that fits, reserves
  capacity and creates the attempt together.
- **Let the machine choose the worker.** omniManager picks a free worker copy there. omniGate
  checks the choice, takes that copy for the attempt and asks the factory to sign it out before
  it releases any input. One worker may have several copies, on one machine or on several.
- **Start agents through openBot.** Every agent runs inside openBot for now, and the owner decides
  again after a trial. omniManager starts openBot for one attempt. openBot runs
  a replaceable agent runtime. Agents act only through an action gate and never hold a key.
- **Give each agent its own adapter.** It connects the agent to openBot's gate and key broker, is
  part of an openBot release and is tested against exact agent versions. Claude Code comes
  first.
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
- **omniGate** will carry out many of these rules. They stay here until both drafts are
  ratified. A separate change may then move the ones that only omniGate follows to its own
  specification.
- **openXfoundry-code** gets no change yet. Its offline replay stays as it is.

This draft deploys no service, enrolls no machine, selects no runtime and grants no
administrator rights. The [design](design.md) explains each rule, and the
[tasks](tasks.md) list the review and offline tests.
