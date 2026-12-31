## Context

[The proposal](proposal.md) asks how the Foundry carries out a job that has already been
approved.

These rules began in openXfactory's [Foundry draft](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/proposal.md).
The [ratified component layout](https://github.com/opensoft/openXfactory/blob/main/openspec/changes/split-factory-components/design.md)
keeps shared rules in openXfactory and gives the Foundry its own repositories. On December
28, 2026 the owner split the draft the same way. A rule stays in openXfactory when
something outside the Foundry must follow it or rely on it. The rest moved here.

**Where omniGate is built.** omniGate has [its own
repositories](https://github.com/opensoft/openXfactory/pull/1414). openXfoundry selects
one tested release of it, and nobody else does. This repository holds the tested
combination of omniGate, a launcher and the machine side. The rules here about omniGate
stay here for now. Once both drafts are ratified, a separate change may move the ones that
only omniGate follows.

**Which rule wins.** The Foundry follows an exact revision of the shared Foundry and worker
rules. When a rule here disagrees with a shared one, the shared rule wins.

**What exists today.** This repository holds an
[offline replay of managed attempts](../extract-managed-attempts/proposal.md). It evaluates
recorded examples and starts nothing. Everything else in this design is proposed.

**Names used here.** **omniGate** admits jobs and keeps their records. **omniManager** runs
on each machine, called an **omniNode**. **openBot** runs the agents of one job there.
**Hermes** is the approval service in use today. The **owner** is the Foundry owner, the
person accountable for this Foundry. The **Formen** in this design are the Domain, Tenant and
Subject Formen of xMind. **Atlas W-127** is the example worker, which the worker draft
introduces. A **worker copy** is one installed copy of a worker on one node, with its own copy
number. The [shared design](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md)
explains permits, executors, launchers, rings, test attempts and isolation levels.

## Goals / Non-Goals

**Goals.** Place each job on a machine that qualifies and has a worker that fits. Keep one trustworthy
record of every attempt. Run agents where they cannot reach keys, other work or the machine.
Recover from lost records without a second start. Replace a launcher or a runtime with work
in flight.

**Outside this change.** Who approves a job or settles a held one, the time limits, the
isolation levels, the caller API and the launcher contract are shared rules. Worker identity,
memory and learning are in openXfactory's
[worker draft](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-worker-identity-and-learning/proposal.md). Deploying a service,
enrolling a machine and choosing a production runtime each need their own decision.

## Decisions

### 1. Keep placement and attempts in omniGate

omniGate picks the node and reserves its capacity in one transaction. If a replaceable part
did this, changing that part would mean migrating capacity and history. The omniManager on that
node then picks the worker copy, the executor and the agent, and omniGate checks the choice.
The [shared design](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#placement-and-evidence) says who decides what. The working steps are here.

| Step | What omniGate stores | If it fails |
| --- | --- | --- |
| 1. Place | The attempt, its node and the reservation, together | There is no attempt |
| 2. Permit | One single-use permit that leaves the worker open | The attempt closes as never started |
| 3. Choice | The accepted choice and the request for the check-out, together | omniManager may offer another one |
| 4. Check-out | The factory's answer | A refusal closes the attempt as never started. Without an answer omniGate asks again. |
| 5. Release | The redemption and the release of the input | The attempt closes as never started |

**Finding a node with a worker.** omniManager reports which worker copies it holds and which
are free. omniGate leaves out a node with no suitable copy left for the job. A copy is left when
more suitable ones are free than there are attempts on that node that still have to choose. So
two jobs do not wait for one copy. The report is a
hint. Only the check of the choice counts.

**Taking a worker copy.** omniGate accepts a choice only while the attempt is open. A choice that
arrives after a cancellation could otherwise leave a copy signed out with no job. An accepted
choice takes that copy, and no other attempt can take it. It is free again once the attempt has closed, its capacity is released and the factory has
confirmed the report of its end.

**Choosing again.** A refused choice reserves nothing. After the first choice omniManager may
offer at most three more, and the factory that the job belongs to may set a lower number. The owner chose three for omniGate's own
[first service](https://github.com/opensoft/omniGate-spec/pull/3).

**Handing the permit back.** When no copy fits, omniManager returns the permit unused. An
answer can be slow and not lost, so omniManager first closes the attempt in its journal and
refuses input that still arrives. The job does not return to that node until a copy there
becomes free, the node's report changes or an operator allows it. Otherwise the job could go
back and forth without end.

**When the worker is already named.** A clearing operation, a review decision or a crew's
record may name the worker. omniGate then picks only a node with a copy of that worker and
accepts no other.

**Signing the worker copy out and in.** omniGate asks the factory for the copy once it has
accepted the choice. A refusal closes the attempt. If no answer comes, the factory may still
have signed the copy out, so omniGate keeps the attempt open and asks again. If the job is
cancelled or a check fails before the input is released, the attempt closes as never started.
When an attempt has closed and its capacity is released, omniGate reports the end until the
factory confirms it. Otherwise that copy would stay signed out and could take no other job.

During a job the node works from a signed copy of the worker record with an end time.
omniGate sends a new copy after the factory has confirmed the check-out again. When the
copy ends, omniManager stops the work.

The [table of facts and their owners](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#placement-and-evidence) is in the shared design.

omniGate keeps its own attempt and reservation records. They use the Rings states:
offered, reserved, running, terminated and reclaimed. Every attempt names
[exactly one ring](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#rings-apply-from-the-first-job). The records hold
three more things.

- **Attempt number.** Number attempts upward within a job. omniManager
  checks the worker copy and its node binding as well as the number. Refuse a number
  equal to or lower than the highest in its journal, except to resume its own
  entry that never started. A repeated delivery can report the attempt's
  state but cannot start it again. Hold conflicting evidence.
- **One open attempt per job.** Keep an uncertain attempt open until its
  end is proven or a decision is recorded under the
  [shared rules](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#7-hold-what-is-uncertain). A later attempt needs proof of no input release or a fresh approval. With only an
  approval, it also [waits](#wait-before-another-attempt). A finished job gets no
  further attempt.
  Closing a record alone cannot make an unresolved host safe to reuse.
- **Execution record.** Record the factory worker reference, the worker copy and its
  version, node binding, executor, skill and qualification references, profile and
  policy revisions, launcher, class, input digests and approved work order digest.
  Pin the runtime, openBot, sandbox and approved set of agent configurations where
  applicable. Keep the persona revision, voice settings and observed instance
  records with the evidence. For a fixed command record its digest instead. Preserve
  verification references and the actual result with that attempt.

#### Wait before another attempt

An approver may allow another attempt while the first host is still cut off. Its work could
then still be running, so the job could run twice. omniGate therefore records the decision and
waits.

| Question | Answer |
| --- | --- |
| When does the wait end? | When the host proves the end, or when its time limits have run out |
| What is counted? | The offline limit, from omniGate's last answer to that host. An earlier run deadline, or an earlier end of the signed worker copy or temporary host record that omniGate last sent, ends the wait sooner. |
| What about a lease that ends earlier? | The host may have renewed it with the Enrollment Broker while omniGate could not reach it. Its end counts only once the broker confirms that the host got no later lease. |
| Why a margin? | The host may get that answer a little later, its clock may differ and a stop takes time. Its value still has to be fixed (task 2.2). |
| What if omniGate no longer knows when it last answered? | It counts from its own restart, which is later. |
| Does taking the host out of service help? | No. That releases capacity and does not shorten the wait. Revoking a lease or withdrawing a record does not either, because the host may not know of it. |

#### One worker across three jobs

```mermaid
flowchart TB
    accTitle: Atlas W-127 across three separate jobs
    accDescr: Atlas has one factory history. Job J-17 runs Claude Code with configuration A. Job J-18 reviews unrelated code with Codex under configuration B. Job J-19 runs a fixed command without an agent. Each job has its own approval and attempt.
    atlas["Atlas · W-127<br/>One worker"]
    a["J-17 · Write tests<br/>Configuration A"]
    b["J-18 · Review<br/>Configuration B"]
    c["J-19 · Run tests<br/>Fixed command"]
    ai["Instance I-31<br/>Claude Code"]
    bi["Instance I-52<br/>Codex"]
    cmd["Command digest<br/>No agent"]
    history["Atlas's history<br/>Three outcomes"]
    atlas --> a & b & c
    a --> ai
    b --> bi
    c --> cmd
    ai & bi & cmd --> history
    classDef config fill:#e0f5f3,stroke:#247770,color:#104a45
    classDef run fill:#edf1ff,stroke:#5269a7,color:#1d3157
    class a,b,c config
    class ai,bi,cmd run
    style atlas fill:#ffebc7,stroke:#a46621,color:#60370b
```

In `J-18` Atlas reviews **unrelated** code. If independent review is
required for `J-17`, using Codex, a different voice or another instance
cannot make Atlas independent. In `J-19` the fixed command needs its own
skill evidence, permit, limits and result. It has no persona or model to
test. The three jobs need no shared session or common host.

A worker may be idle with no running process, wallet or worker copy. Its
display name can change and a retired factory ID remains reserved.

A runtime may coordinate several instances for one approved attempt.
The work order fixes the allowed set of configurations, roles and limits
up front. Every instance stays on that node, shares the attempt's budget
and receives no additional rights. Record each instance under the same
attempt. A new instance cannot stand in for a retry or a second attempt.

#### Where a worker is

The owning factory and worker ID identify Atlas for assignment and history lookup. The
caller still needs permission for either operation. A separate draft will cover wallet
checks. Where a tool is a certified agent holder, changes to its declared composition
revoke its affected grants immediately. Fresh Foundry qualification cannot restore those
grants. Atlas keeps `W-127`. Refuse any profile whose required checks are unavailable.

The [candidate enrollment design](https://github.com/opensoft/openXfactory/blob/7f050ac31c8837fc726b313809e97fad2399d628/openspec/changes/add-ring-enrollment-binding/design.md#decisions)
makes worker IDs local to a host. Two hosts may each have `W1`. A factory must explicitly
link each worker copy to a verified broker binding. Never join on a display name or bare local
ID.

**Atlas may have several copies.** Node A may hold three copies and node B five. All of them
are Atlas, with one ID, one set of approvals and one history. Each copy has its own number,
binding and check-out and does one job at a time. The factory sets the largest number of
copies. A worker with an agent ID from openAgent can have only one copy signed out for now, so a
lost copy blocks that whole worker until its attempt is resolved. The [worker draft](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-worker-identity-and-learning/design.md#check-out-and-check-in) covers versions, withdrawal and what a copy learned.
An independently accountable copy needs a new factory ID and its own qualification.

**Each copy is in one place.** Require one unambiguous current location for a copy before it
takes a job. Before moving a copy, settle or hold its attempt, block new starts with it, prove
that the old location can no longer execute, have the owning factory record the new node and
verify the new binding. No
lease, permit, sandbox or job authority moves with it. The other copies keep working.

**If two nodes report the same copy.** A second report cannot create another worker or grant
another assignment. Hold new starts with that copy, reconcile the known attempts and verify
which binding can still execute. A disconnected node is unresolved until the existing recovery
rules establish the outcome. If both nodes present the same check-out and the factory's record
cannot show which is genuine, omniGate asks both to stop. A copied machine could otherwise work
beside the real one. Atlas's other copies stay usable, unless he has an agent ID from openAgent.

**Atlas cannot review himself.** Neither two copies nor two authorized instances on one node
count as independent reviewers of each other.

### 2. Join enrollment and health before placing work

Use the broker's binding to answer where a worker copy is authorized to run. Join the
latest authenticated observation for the same copy. A different host, a stale
report or a missing authority blocks that copy and says why. A health report
cannot move a binding.

**Worked example.** Node N has one lease covering two workers. W1 has a Linux CI
profile and W2 a simulation profile. Four processor units remain. Job J1 needs
three and the CI profile. omniGate places it on node N and reserves three units.
omniManager there chooses the free copy of W1. A two-unit simulation now waits even though
W2 is idle. The operator view shows the shared node and the reason. This example implies no
real machine, policy or job.

| Situation | Action |
| --- | --- |
| Launcher silent, permit redeemed | Ask omniManager. Its journal and report decide. |
| Cancellation requested | Refuse later redemption. Before a redemption the attempt closes as never started, unless input could already be read on the node. After one, wait for the host to prove the stop. |
| Result from a closed or lower-numbered attempt | Refuse the result and record it. Proof from the host that the work has ended still releases that attempt's own capacity. |

The shared design covers [held jobs and who settles them](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#7-hold-what-is-uncertain).

#### What operators can do

These proposed operations are for operators only. Callers never see them.

| Operator operation | Answers |
| --- | --- |
| `workers` | Which skills and qualifications are current? Which copies does this worker have, and which binding and observation locate each one? Is a copy free? Return reasons and references only in the operator's permitted scope. |
| `bindings` | Which launcher serves each host class, and which runtime serves each profile? |
| `freeze` | Stop new launches for a scope. Results, cancellations and health reports stay open. |
| `outstanding` | Which attempts are still open, on which node, launcher and runtime? Which jobs wait because a node returned them, or because an earlier run may still be going, and until when? |
| `cancel_attempt` | Close an attempt whose permit is not redeemed yet, such as one that still waits for a check-out. |
| `allow_again` | Let a returned job go to the same node again, for example after a missing approval was added. |
| `retire_host` | Take a lost host out of service once the offline limit has passed. This releases the capacity of its attempts and settles no held job. |

### 3. Keep the runtime contract local to the node

omniManager starts every executor under one local contract, the **executor contract**. openBot
is the first executor for agents that follows it, and a plain sandbox for a fixed command
follows it too. openBot starts the runtime under a second, smaller one. A third connects
[each agent](#connect-each-agent-through-an-adapter) to openBot. Only the Foundry uses these
three, so they start in this repository. A contract that another part of the factory needs
starts in openXfactory.

| omniManager gives the executor | The executor returns |
| --- | --- |
| A read-only input directory and an empty output directory | Output files with a manifest of digests |
| The approved work order, with the worker class, allowed actions and addresses, configuration digests, instructions, domain overlay and expected outputs. Beside it, a reference to the attempt. | A finish class of completed, refused, failed, stopped, unknown or cleanup failed, with instance evidence |
| Limits for time, processor, memory, storage and network | Usage it can measure |
| A question about the status of the work | Whether it has not started, is running or has ended |
| A stop signal with a grace period | Exit within the grace period, or the host ends it |

openBot gives the runtime its instructions, roles, limits, a stop signal and two
connections: the action gate and the key broker. The runtime works on project files
only through the gate.

Keep reusable credentials, host credentials, leases and permits outside
the sandbox and all tool inputs. A trusted
openBot gate receives the verified limits and an attempt reference.
The agent cannot use that reference to act for Atlas outside the attempt.
When authority ends, stop the affected work, deny further actions and
keep unresolved capacity held. The shared design says
[which keys an agent may use](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#choose-the-agent-and-model-for-a-job).

- **Selection.** A job asks for a skill and a worker class. The worker
  profile names the approved runtime. A job may also ask for an agent and model
  from the [approved lists](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#choose-the-agent-and-model-for-a-job). It cannot choose the machine,
  worker, executor or launcher.
- **Omnigent's role.** Omnigent divides the work of one attempt among agents,
  runs their checks and assembles the result. The
  [domain overlay](https://github.com/opensoft/openXfactory/blob/2aab853247b674a759939366645a1eb2cab06f6c/contracts/omnigent/README.md) still supplies worker
  classes, permissions and prompts. A runtime that cannot honor the overlay a
  worker class requires is refused for that class.
- **Changing runtimes.** The new runtime applies to new attempts. The affected
  worker profile must be qualified again. Its enrollment and lease stay as they
  are.
- **More than one node.** In this version an attempt runs on one node. A runtime
  cannot start work elsewhere. A later change may let a runtime return a request
  for a child job, which would pass through admission like any other job.

#### Run agents inside openBot

[openBot](https://github.com/opensoft/openBot) is the planned product that
contains an agent's work on a node. It has two bots inside it. **safeBot** runs the
standard class and **dangerBot** runs the privileged sandbox and node maintenance classes.
Its first release is for machines the organization owns.

**Every agent runs inside openBot,** even one that brings a sandbox of its own. The owner
decided this on December 30, 2026 and decides again after
[a trial](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#every-agent-runs-inside-openbot) that compares openBot with Claude Code alone. The rule
binds this Foundry. The shared rules list the checks that every executor has to pass, and
another Foundry may allow another executor that passes them.

omniManager starts openBot for one attempt. openBot then starts the approved
runtime under the contract above. Changing the runtime leaves openBot alone.
Updating openBot means qualifying the worker profile again.

The **omniWorker** uses openBot as a tool. Claude Code and Codex are
examples of **agent harnesses**. The runtime can be Omnigent or a single
command that starts one agent. An **action executor** carries out each
permitted operation inside the action sandbox.

| Part | Job |
| --- | --- |
| Agent runtime | Coordinates the instances authorized for this attempt |
| Harness | Assembles approved instructions and context, invokes the model through the broker and requests actions through the gate |
| Action gate | Checks and records each requested action before the action executor runs it |
| Key broker | Uses model keys for the agent without revealing them, and stops at the spending cap |
| Action executor | Runs allowed commands, file changes and browser actions inside the sandbox |

The runtime and the action executor run in **separate isolated environments**. The
gate and key broker run outside both.

| Environment | Holds | Can reach |
| --- | --- | --- |
| Runtime, with its agents | Instructions only. No project files, keys or host folders. | The action gate and key broker for this attempt |
| Action executor | The attempt's copy of the project | Only addresses named in the work order. Not the gate, key broker or host. |

If the gate cannot decide or record, the action does not run. The agent cannot call the action
executor directly. Agents such as Claude Code and Codex also bring their own command and file
tools. The agent's [adapter](#connect-each-agent-through-an-adapter) turns those off or routes
them through the gate. A runtime that cannot do either is refused for that profile. The
separation gives the guarantee. A hook that can be skipped, or that lets an action run when it
fails, does not count. The key broker also refuses tools that run at the model provider, unless
the work order allows them.
Programs started by an allowed command are not checked one by one, so the executor's
environment and network limits must contain them. Nor may such a program control the
executor by changing its settings or access checks, or by sending it commands.
openBot confirms this in every attempt before the first action.

A **fixed command** needs no agent and may use a plain sandbox without openBot. That
sandbox has the same limits as the action executor's environment and the same tested
settings.

This separation costs an extra environment for each attempt. Agents also lose their
built-in tools, which may lower the quality of their work. The trial measures that, together
with the time and the cost.

Two rules apply to every execution class except node maintenance, which works on the host
itself and has [its own controls](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#9-treat-node-maintenance-as-a-separate-rare-job-type):

- **No environment can reach the host's network services.** Blocking the internet is
  not enough, because the host's own addresses may still answer. The runtime's gate
  and key broker connections are the only exceptions.
- **Executor and gate logs are sensitive.** They can contain the text of commands. Only
  people allowed to read the job's evidence may read them, and they never go to a
  shared log or a vendor.

safeBot starts from the Apache 2.0 source of OpenSandbox. openBot and dangerBot are
the organization's own designs. None has been qualified for use yet.

An action executor from another product may run without its original server
only if the gate replaces every safety check that server performed. Build
the executor from pinned source with clear license terms. Require no vendor
license check. The executor cannot schedule, approve or record jobs on
behalf of the factory.

#### Connect each agent through an adapter

Every agent needs an adapter, inside openBot or outside it. openBot does not remove that work.
It lets all agents share one set of safety checks: the gate, the key broker and the spending
cap exist once, and each adapter connects its agent to them.

| An adapter does | An adapter never does |
| --- | --- |
| Starts its agent with the approved instructions, model and settings | Start an agent version that it was not tested with |
| Turns off the agent's own command and file tools, or routes them through the gate | Let one of the agent's own tools act without the gate |
| Sends each model call to the key broker | Hold a key or call a provider itself |
| Returns the agent's outcome and the usage it can measure | Change the gate, the key broker or a safety limit |

- **When a runtime starts the agents.** Omnigent may start several agents in one attempt. Each
  one still goes through its own adapter.
- **Release and tests.** The adapters are part of an openBot release. Each is tested with that
  release against exact versions of its agent. These tests come before the owner allows the
  release, so they are no Foundry jobs. The evidence names the release, the adapter and the
  agent version, and openBot refuses any other version.
- **What an update costs.** A new version of an agent waits for these tests and a new openBot
  release. That release then needs what every changed openBot version needs: the
  [isolation tests](#8-prove-isolation-and-reuse-sandboxes) again on each machine and a new
  qualification of the worker profile. Collect updates into planned releases.
- **One adapter first.** Claude Code comes first. One for Codex waits until a job needs it. It
  probably also needs a second request format in the key broker. That is a change to openBot
  with its own tests, and not a task for an adapter.

### 4. Keep the spending balance and the costs

The approved cap covers the whole job. Each permit carries only what is left.
An attempt with unknown usage counts as having spent its full allowance. Before
each call the broker sets aside the most that call can cost and refuses a call
that could pass the cap.

The key broker measures usage by attempt, agent and model where a provider reports
it. omniManager returns those totals with the result, and omniGate keeps them
with the attempt. Omnigent may add detail and analysis. Its figures do not replace
this record, so cost history survives a runtime change. Mark missing or estimated
costs as such.

### 5. Support any workload through profiles

A new kind of work adds and qualifies a worker profile. It does not change the
launcher, omniGate or the caller API.

| Workload | Runs | Typical needs |
| --- | --- | --- |
| Coding | An agent | A repository copy and no merge rights |
| Build and test | A fixed command, with no agent | A clean Linux or Windows environment |
| Browser or desktop | An agent with a display | A temporary profile and limited addresses |
| Simulation | A model or program | Processor, memory and approved data |
| Environment building | dangerBot | A privileged sandbox |

Work without an agent uses the same permit, limits and records. On a governed host,
each new operation still needs its own entry in the clearing register.

### 6. Recover from a restored or lost record

A restored database can forget that a permit was used. A **recovery number**, kept
outside omniGate's database, prevents a second start.

1. After a restore, a switch to another copy or a lost host journal, start frozen.
2. Raise the recovery number. Every permit issued under a lower number is refused. A lost
   host journal raises it for that host only.
3. Compare omniGate's records with host journals, Hermes, clearing and the factory's
   check-outs. Hold an attempt that only the factory knows. Report its end once the
   node's journal proves that nothing started, or once the hold is settled. Otherwise
   that worker copy would stay signed out for good.
4. Hold every job that cannot be accounted for. Then reopen.

A host that has lost its journal leaves service until it has been checked.

### 7. Replace either part for new attempts only

```mermaid
flowchart LR
    accTitle: Changing a launcher or runtime
    accDescr: New launches are frozen. Open attempts finish under their original bindings or are held. The binding changes and a canary must pass before work reopens.
    freeze["Freeze<br/>new launches"] --> list["List open<br/>attempts"]
    list --> drain["Finish, cancel<br/>or hold each one"]
    drain --> change["Change<br/>the binding"]
    change --> canary["Run one<br/>canary job"]
    canary --> open["Reopen"]
    style freeze fill:#fff0da,stroke:#a46621,color:#60370b
    style open fill:#e0f5f3,stroke:#247770,color:#104a45
```

A held attempt keeps its original launcher, runtime, node and capacity through
the change. Rollback is another change in the opposite direction. Never restore
an old database to roll back, because that would erase results and withdrawals.

Changing a launcher leaves runtimes, profiles and leases alone. Changing a
runtime leaves launchers and leases alone. Changing both at once for the same
scope is refused, so a failed canary has one possible cause. The canary is a
[test attempt](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#test-attempts-come-before-evidence) and the only new launch during the freeze.

### 8. Prove isolation and reuse sandboxes

The shared design sets the [isolation levels and who decides them](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#match-the-isolation-to-the-risk).
omniGate compares the approved rules with the facts of the job: its rights, whose code it
runs, its data, its network access and its keys.

**How a node earns a level.** It passes the escape tests for that level with its exact
Windows, WSL or virtual machine, image, openBot and omniManager versions and its exact
sandbox settings. A change to any of them or to the tests, or an expired result, removes
the level until the tests pass again. omniManager runs the tests on its node and omniGate
judges the results. The owner approves the tests. A passed result counts for 30 days if
nothing changes. It covers only the setup that was tested. The first level 1 tests cover
containers without a network, so a job that needs an approved address waits for the network
tests.

The [level 1 tests](escape-tests-level-1.md) are approved. At level 1 a waiting security
update also blocks a pass, and after 7 days it removes the level.

**What WSL does not separate.** Linux systems in WSL 2
[share one virtual machine and kernel](https://learn.microsoft.com/windows/wsl/about).
An administrator inside WSL can open any Windows file that
[the Windows account can open](https://learn.microsoft.com/windows/wsl/enterprise).
Level 2 therefore has its own rules.

- One standard Windows account serves one sandbox at a time. It holds no other work,
  keys or credentials and cannot open another account's files.
- Mounted Windows drives and Windows programs are turned off inside WSL. An
  administrator there could turn them back on, so the account is the real limit.
- Network limits are applied outside WSL, where the sandbox cannot change them.
- The escape tests must show that one account's WSL cannot reach another's.
- The agent runs outside that account. Linux systems in one WSL 2 virtual machine [share a
  network and kernel](https://learn.microsoft.com/windows/wsl/about), so an administrator
  in one could reach the other. At level 3 the agent runs outside the virtual machine for
  the same reason. With client or other protected data it gets a virtual machine of its
  own.

#### Build and reuse a sandbox

A test environment often takes several jobs to build and use. Each job keeps its
own approval, permit and attempt. They share a **sandbox record** owned by
omniGate, which holds the owner, scope, node, recipe digest, limits, expiry,
state and snapshot digests.

1. **Build.** An agent in a privileged job may work out the recipe. A second job
   rebuilds the sandbox from it with a builder that runs no agent. Whoever approves
   that rebuild job also approves the recipe, because the approval names its digest.
2. **Verify.** A separate check compares the rebuilt sandbox with the recipe.
   omniManager then takes a snapshot and records its digest.
3. **Use.** Standard jobs run tests in fresh copies of that snapshot. A job may
   use only sandboxes in its own scope.
4. **Destroy.** At expiry, or earlier on request, omniManager stops the
   sandbox and deletes its disks. Evidence and usage records remain.

A sandbox holds its own capacity from creation until proven destruction. Jobs
using it draw on that capacity and are not charged to the node twice. Expiry
stops new jobs, stops running ones and starts cleanup. A node that cannot prove
cleanup keeps the capacity held. Snapshots contain no credentials, and the
contents of one scope never enter a snapshot used by another.

### 9. Prepare a node for repair and check it afterward

The shared design says [who reviews and approves a
repair](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#9-treat-node-maintenance-as-a-separate-rare-job-type).
The node is emptied before the diagnosis. The other steps follow once a repair is approved.

1. **Empty the node.** omniGate stops placement there and waits until no other attempt
   is open or still holds capacity. omniManager removes or seals other work's data,
   sandboxes and credentials. If the diagnosis leads to no repair, the node can return
   to work when it ends.
2. **Confirm recovery.** Record a tested restore point or a confirmed way to
   rebuild the node.
3. **Repair.** omniManager redeems the permit and grants temporary rights.
   It sends activity records off the node as they happen. The rights end with
   the job or the window, whichever comes first. An administrator on the node
   could read a model key held there, so the key broker runs off the node. The repair
   also uses its own key, with a low limit, and that key is revoked when the job ends.
4. **Verify before reuse.** A check that runs off the node, and that the repair
   agent does not control, confirms the node's configuration, enrollment, security
   tools and omniManager. Placement resumes only if it passes. Otherwise rebuild the node.

## Dependencies on other decisions

This draft changes none of these. Each belongs to its own owner and record.

| Decision or contract | What this design needs |
| --- | --- |
| [Shared Foundry rules](https://github.com/opensoft/openXfactory/pull/1404) | The rules this design carries out. The owner reviews the two drafts together. The links here name [one exact revision](https://github.com/opensoft/openXfactory/commit/6161a530b5ab395c17177df27917428bcef563b3) of them. Select a released version before any live work. |
| [omniGate's own repositories, PR #1414](https://github.com/opensoft/openXfactory/pull/1414) | A tested omniGate release that openXfoundry selects. Before a selection, that release passes the minimum list of tests that openXfactory keeps, and the whole combination passes here. The owner ratified that change on December 29, 2026. omniGate's [first service](https://github.com/opensoft/omniGate-spec/pull/3) is ratified for standalone tests only. It already lets omniManager choose the worker. It must also make a further attempt [wait](#wait-before-another-attempt), which is raised in [its issue 7](https://github.com/opensoft/omniGate-spec/issues/7). |
| [Worker draft](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-worker-identity-and-learning/proposal.md) | Worker IDs, copy numbers, qualifications and live check-outs that omniGate can read before placement, when it checks a choice and at redemption. A repeated request or report changes nothing. |
| [Model key draft](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/add-broker-held-model-credential/proposal.md) | Permission for a key broker to hold the model key. openBot cannot be used before then. |
| [openBot](https://github.com/opensoft/openBot) | A pinned release with a tested action gate, key broker, sandbox and adapter for Claude Code. openBot follows the runtime rules here and refers to them by revision. It does not include this repository, so the two never depend on each other in a loop. |
| Connect design | omniGate holds participation, capacity and reservations in place of the Omnigent control plane. The owner agreed on December 29, 2026. |
| [Enrollment successor, PR #1389](https://github.com/opensoft/openXfactory/pull/1389) | One lease for each host installation with a set of host-local workers, so that several workers and several copies of one worker can share a node |

On December 29, 2026 the owner accepted every row, with updates to the drafts of openBot,
safeBot and dangerBot so that they match the runtime rules here. An accepted row keeps the
need in this design. It does not say that the other part is ready. The adapter in openBot's row
comes from the owner's choice of December 30.

## Risks / Trade-offs

| Risk | Mitigation and cost |
| --- | --- |
| omniGate becomes a point of failure | No new starts. Bound any ongoing work by revocation, authority checks and the offline limit. Hold uncertain attempts. |
| A restored omniGate database has forgotten a start | Start frozen, raise the recovery number and compare records before reopening. Restarting takes longer. |
| A sandbox lasts longer than its job and wastes capacity | Require an owner, limit and expiry. Show unproven cleanup to operators. |
| The factory's worker record is down and attempts wait for a check-out | Their capacity stays reserved until their permits expire. An operator can see them with `outstanding` and close them earlier with `cancel_attempt`. |
| omniManager keeps choosing workers that omniGate refuses | A limited number of choices for each attempt. A returned job does not go straight back to the same node, not even when its own refused worker copy is free again. |
| Dropping a product's server also drops its safety checks | Require the action gate before the worker qualifies. openBot must maintain the gate as its sources change. |
| Provider usage reports are late or missing | Set aside the most each call can cost, charge unknown calls in full and mark estimates. A provider-side limit is still needed. |
| A runtime cannot honor every overlay | Qualify it per worker class and refuse the rest. |
| An update of an agent breaks its adapter | Start only tested versions. A new version waits for a tested openBot release. |
| The rules here drift from the shared rules | The shared rule wins. A reviewed change selects each new version. |

## Migration Plan

The [shared migration plan](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#migration-plan) sets the stages and their exit evidence for the
whole system. This draft adds what openXfoundry does in the first stage.

1. Write the executor, runtime and adapter contracts, omniGate's records and the operator view as
   candidate documents. They are internal to the Foundry.
2. Test them offline with two fake launchers and two fake runtimes, using the tests below.
3. Release the result here. openXmuscle and openXfactory select it later, each in its own
   reviewed change.

To go back, a consumer selects the earlier revision. Nothing here touches a live service.

### Acceptance tests

Use synthetic identities and a fixed clock. Count starts and input releases with
an observer that neither launchers nor runtimes control. Tests of the shared rules are in the
[shared design](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#acceptance-tests).

| Test | Required evidence |
| --- | --- |
| Every launcher with every runtime | The same client, request and output checks pass for all four combinations. One start per accepted job. |
| Launcher switch with work in flight | Open attempts finish under the old launcher. New ones use the new launcher. Runtime, profile and lease records are unchanged. |
| Runtime switch with work in flight | Open attempts keep their runtime digest. Launcher and lease records are unchanged. |
| One worker, three tool choices | Separate qualified Claude Code, Codex and fixed-command attempts leave one history. An expired qualification prevents placement. |
| Instance accounting | Two instances share one authorized attempt, one reservation and one spending limit. A third unapproved configuration cannot start. A fixed command records no instances. |
| Two local workers called W1 | Lookups use the full binding. An ambiguous mapping, stale generation or unfinished move produces no start. |
| Atlas has copies on two nodes | One worker in the lookup, with each copy and its state. Three free copies do three jobs at once, with one start each. |
| Two attempts choose the same worker copy | One choice is accepted and one check-out is requested. The other choice is refused and releases nothing. |
| A job is cancelled while omniManager is choosing, and the choice then arrives | Refused. No copy is taken and no check-out is requested. |
| Two jobs wait for the only free copy on a node | One is placed there. The other waits or goes elsewhere. |
| A node uses up its choices, or no copy fits | The permit comes back unused with proof that nothing started. One release. The job does not return to that node until something there changes or an operator allows it. |
| The signed worker copy ends during a job | omniManager stops the work, with or without contact to omniGate. The worker copy stays checked out. |
| Credential change or revoked authority | No new worker ID, no key disclosure, no action beyond the authorized attempt. |
| omniGate restored to a time before a redemption | It starts frozen. The old permit is refused. Zero second starts. |
| omniGate restored to a time before a check-out | An attempt that only the factory knows is reported as ended once the node's journal proves that nothing started. That worker copy is checked in once. |
| Host rebuilt without its journal | Zero starts until the host has been checked |
| The factory refuses a check-out | No redemption and no input, even if a saved copy says the worker copy is free. The attempt closes as never started and the reservation is released once. The job does not return to that node just because the refused copy is free again. |
| The factory does not answer a check-out, or its answer is lost | No input. The attempt stays open and the same request is repeated until an answer, a cancellation or the end of the permit. One check-out at most. |
| A check fails or the job is cancelled after the check-out and before the redemption | No input. The attempt closes as never started. One release and one check-in. |
| Two running nodes present one check-out, and the factory's record cannot show which is genuine | Both are asked to stop. Neither gets a new start for that worker copy. The other copies stay usable, for a worker without an agent ID. |
| The report of an ended attempt is lost | It is repeated until the factory confirms it. The worker copy is checked in once and stays taken until then. |
| Two jobs race for the last capacity | One reservation succeeds. Recorded use stays within the host and ring limits. |
| Cancellation races completion | One final outcome. Capacity is released once, after proof. |
| Runtime tries to reach a service or another node | Blocked by the host and recorded |
| Runtime cannot honor a required overlay | Refused before placement |
| Action executor runs without its product's server | The job finishes without contacting that server or its vendor. |
| A node could start Claude Code alone in its own sandbox | It starts only inside openBot |
| omniManager starts openBot and a plain sandbox | Both follow the executor contract. The same start, status, limit, stop and result checks pass for each. |
| A node holds an agent version that its adapter was not tested with | openBot refuses it. Zero model calls and zero actions. |
| An agent keeps a command or file tool that its adapter can neither turn off nor route | The adapter fails its test. The agent is not allowed. |
| A release adds an adapter for a second agent | Both agents pass the same gate checks. The tests for a changed openBot version run again. |
| Agent bypasses the action gate, a hook fails, or the gate cannot record | No action runs |
| An agent asks for a tool that runs at the model provider | Refused before the call unless the work order allows it |
| An agent uses its own built-in command tool | The call passes through the action gate or does not run |
| A planted test key is used | It appears in no input, log, result or snapshot |
| The next call could pass the spending cap | The broker refuses it and the attempt reports why |
| A second attempt follows one that spent money | It receives only what is left of the job's cap |
| Runtime changes | Earlier cost records remain and new ones use the same fields |
| A node's isolation evidence expires, or its WSL version, image, sandbox settings or openBot version changes | No new job at that level until the tests pass again |
| A job needs a network and the node's tests covered none | The job waits |
| A fixed command would start in a sandbox with untested settings | It does not start |
| An administrator inside a WSL sandbox tries other accounts' files, omniManager or another sandbox | Blocked and recorded. Only files that Windows shares with every account can be read. |
| A program started by the job tries the gate, key broker, host or an unlisted address | Every connection fails |
| A program started by the job tries to control the action executor | Refused. The executor still accepts actions only from the gate. If openBot cannot confirm this first, no action runs. |
| The agent runtime looks for files, folders or other connections | It finds only its gate and key broker connections. Each blocked try is recorded. |
| A command contains private text | The text appears only in logs limited to readers of that job's evidence |
| Tests reuse a sandbox | The snapshot came from an agent-free rebuild of the approved recipe. Each test starts from the verified snapshot digest. Changes made by one are absent from the next. |
| Sandbox expires with a job running | The job stops, cleanup runs and capacity returns once, after proof. |
| Activity records stop during a repair | The window closes and the node stays out of service |
| Verification fails after a repair | No placement until the node is rebuilt or passes |
| The host of a held job proves that its work has ended | Capacity is released once. The job neither closes nor runs again until someone decides. |
| Another attempt is approved 20 minutes after omniGate last answered the host | With a 60-minute limit and no earlier end, zero starts for the next 40 minutes and the margin, unless the host proves the end first |
| A finished job is submitted again unchanged | The old receipt comes back. Zero starts. |
| The host's known lease ends during such a wait, before the offline limit | The wait runs to the offline limit, unless the Enrollment Broker confirms that the host got no later lease. Zero earlier starts. |
| omniGate restarts during such a wait and has lost the time of its last answer | The offline limit is counted from the restart. Zero earlier starts, unless the host proves the end first. |
| A rule here would allow what a shared rule refuses | Refused, with a record of the difference |
| A launcher reports another node than omniGate chose | The permit cannot be redeemed there. Zero inputs released. |
| Clearing, a review decision or a crew has already named the worker | A copy of that worker gets the job, or it waits. Nobody else receives it. |
| A security update has waited 7 days at level 1 | No new job at level 1 until the node is updated and passes again |
| Another attempt on the node is closed but still holds capacity | Neither a diagnosis nor a repair starts |
| An approved repair succeeds | Administrator rights have ended, the repair's own key is revoked, the records are off the node and the independent check passed before new work. |
| Launches are frozen during live work | No new launch except the canary. Results, cancellations and health reports are accepted. |
| The canary of a change fails | Launches stay frozen until a canary passes. |
| A recipe differs from the one that the rebuild job's approval names | No rebuild and no snapshot |
| A snapshot is unverified, holds a credential or belongs to another scope | Refused |

## Settled Questions

The owner settled these on December 28, 2026 (Pacific time). The
[shared design](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#settled-questions) lists every earlier answer.

| Question | Answer |
| --- | --- |
| Which rules belong here? | Eight that only the Foundry itself carries out, and the working half of six that are split |
| Where does the rule on openBot and the agent runtime go? | Here, as a whole. openBot follows this specification. |
| When do the rules move? | Before either draft is ratified |
| What must a machine pass for level 1? | The approved [list of 32 tests](escape-tests-level-1.md), with no unclear answer |
| What if a security update is waiting? | No pass at level 1. After 7 days the machine loses the level. |

The owner settled this on December 29, 2026 (Pacific time), after a
[review of every scenario](review/scenario-review.md).

| Question | Answer |
| --- | --- |
| Which permits stop working when a host loses its journal? | Only that host's. A loss at omniGate stops every open permit. |

The owner confirmed these later the same day.

| Question | Answer |
| --- | --- |
| Do openBot, safeBot and dangerBot follow the runtime rules here? | Yes. Their own drafts are updated to match, and openBot does not include this repository. |
| Who holds the ring and capacity records? | omniGate |

The owner settled this on the same day, after a final read of all the drafts together.

| Question | Answer |
| --- | --- |
| Who approves a sandbox recipe? | Whoever approves the job that rebuilds the sandbox from it |

The owner settled this on December 30, 2026 (Pacific time).

| Question | Answer |
| --- | --- |
| May a held job run again while its first machine could still be working on it? | No. It [waits](#wait-before-another-attempt) until that machine proves the end or its time limits have run out. |

No question about these rules is open. The level 1 test programs still have to be built. The
tests for levels 2 and 3 still have to be written and approved.

### The later choice of worker

The owner changed how a worker is chosen on the evening of December 29, 2026 (Pacific time) and
answered the last two rows on December 30. The shared design lists [all of these
answers](https://github.com/opensoft/openXfactory/blob/6161a530b5ab395c17177df27917428bcef563b3/openspec/changes/define-foundry-orchestration/design.md#the-later-choice-of-worker). The rules here were changed to match them.

| Question | Answer |
| --- | --- |
| Who picks the node, and who picks the worker? | omniGate picks the node. The omniManager there picks the worker copy and the executor. |
| May one worker have several copies at work? | Yes, on one node and on several |
| How often may omniManager choose again after a refusal? | Three times, so it has four choices at most. A factory may lower this. The owner accepted this for omniGate's first service, and the rule here follows it. |
| May an agent run outside openBot? | Not for now. The owner decides again after the trial. |
| How do agents connect to openBot? | Each through [its own tested adapter](#connect-each-agent-through-an-adapter), which is part of the openBot release. Claude Code comes first. |

The owner agreed to the detailed rules on December 30, 2026 (Pacific time), from a summary of them. These belong here.

| Question | Answer |
| --- | --- |
| When is a worker copy free again? | Once the factory has confirmed the end of its job |
| When may a returned job go to the same node again? | When something about the worker copies there has changed, or an operator allows it. The release of its own refused copy is no change. |
