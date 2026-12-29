## Purpose

Say how omniGate, omniManager and openBot carry out an approved job. The shared
`foundry-orchestration` rules in openXfactory say what callers, launchers, node owners and
approvers can rely on, and who decides. The rules here say how the Foundry keeps those
promises.

**omniGate** admits jobs and keeps their records. **omniManager** runs on each machine, which
is called an **omniNode**. **openBot** runs the agents of one job on that machine. An
**omniWorker** is a persistent digital worker. The Foundry owner, node owner, approval
service, permit and isolation levels mean what the shared rules say.

## ADDED Requirements

### Requirement: Shared rules come first

The Foundry SHALL follow the shared `foundry-orchestration` rules at one exact
openXfactory revision. When a rule here and a shared rule disagree, the shared rule
SHALL apply. Nothing here SHALL change who approves a job, who settles a held job, a
time limit, an isolation level or what clearing decides.

A temporary host record SHALL take the place of a lease or a broker's binding here only
as the shared rules allow. A test attempt SHALL skip only the evidence that the shared
rules let it skip.

#### Scenario: A rule here would allow more

- **WHEN** a rule here would allow something that a shared rule refuses
- **THEN** the Foundry refuses it and records the difference for the Foundry owner

#### Scenario: The shared rules change

- **WHEN** openXfactory publishes a new version of the shared rules
- **THEN** the Foundry keeps following its selected version until a reviewed change selects the new one

### Requirement: Placement and capacity belong to omniGate

omniGate SHALL choose the worker for each attempt and SHALL reserve capacity in
the same transaction that creates the attempt. A launcher or runtime SHALL NOT
choose, change or suggest a binding worker choice. Where a clearing operation
fixes the worker, omniGate SHALL confirm that worker or refuse and SHALL NOT
substitute another. Concurrent placements SHALL respect both the worker limit and
the shared host limit. omniGate SHALL own the attempt record.

omniGate SHALL ask the owning factory to sign out the chosen worker to the chosen node. It
SHALL issue no permit without that check-out, and a saved copy of the worker record SHALL
NOT count as one. When the factory refuses, or the job is cancelled before an answer
arrives, omniGate SHALL close the attempt as never started and release its reservation
once. While no answer arrives, omniGate SHALL keep the attempt and its reservation open and
repeat the same request.

When an attempt closes after omniGate asked for a check-out, omniGate SHALL report the end
to the factory, with references to any proposals that the worker returned. It SHALL repeat
the report until the factory confirms it.

#### Scenario: Two claims compete for the last slot

- **WHEN** two jobs concurrently target different workers sharing the last unit of node capacity
- **THEN** at most one reservation succeeds and the other job cannot start against that capacity

#### Scenario: A launcher reports a different node

- **WHEN** a launcher delivers or reports an attempt on a node other than the one omniGate chose
- **THEN** the permit cannot be redeemed there, no input is released and the mismatch is recorded

#### Scenario: Clearing has already fixed the worker

- **WHEN** a registered operation names one worker and that worker is unavailable
- **THEN** the job waits or is refused and no other worker receives it

#### Scenario: The factory refuses the check-out

- **WHEN** omniGate has reserved capacity and the factory's record shows the worker signed out to another node
- **THEN** no permit is issued, no input is released and the reservation is released once

#### Scenario: The factory does not answer

- **WHEN** omniGate has reserved capacity and no answer to its check-out request arrives
- **THEN** no permit is issued, the attempt stays open and omniGate repeats the request until the factory answers or the job is cancelled

#### Scenario: The report of an ended attempt is lost

- **WHEN** an attempt has closed and the factory has not confirmed the report
- **THEN** omniGate repeats the report and the factory checks the worker in once

### Requirement: Scoped worker location and availability

omniGate SHALL distinguish a worker profile, an enrolled omniWorker, its
omniNode and its execution environment. An authorized operator lookup SHALL
distinguish the broker's worker-to-host binding from the last reported host and
observation time. Eligibility SHALL require a currently authorized binding,
fresh matching health, a compatible and qualified profile, current evidence for
an isolation level that the shared rules allow for the job, policy and remaining
capacity on both worker and host. A role name, label, runner count or launcher
report alone SHALL NOT establish readiness.

A factory worker SHALL have at most one active node binding. The worker
MAY remain idle with no binding. Concurrent claims from different hosts
SHALL block new placement and permit redemption for that worker until
all conflicting execution authority is resolved. A copied persona,
wallet reference or skill release SHALL NOT create a second qualified
worker or an independent reviewer.

omniManager SHALL manage local workers, request lease renewal, report
authenticated health and enforce local limits. It SHALL stop an attempt's work
when the signed copy of the worker record ends. While the node has contact,
omniGate SHALL send a new copy only after the factory has confirmed the
check-out again. The factory SHALL map its worker to an authorized node,
installation where applicable, host-local worker ID and broker revision. A
location change SHALL block new starts until any open attempt is resolved, the
old location can no longer execute and a new binding and owner decision are
verified. A move SHALL NOT copy the old permit, lease, sandbox or grant.

#### Scenario: Local IDs repeat or a worker changes hosts

- **WHEN** two hosts each report local worker W1 or a reassignment leaves an old location unresolved
- **THEN** omniGate distinguishes the full bindings and refuses placement for any worker with an ambiguous or stale mapping

#### Scenario: Two nodes claim Atlas

- **WHEN** node A loses contact during an unresolved attempt and node B reports a binding for the same factory worker W-127
- **THEN** neither host receives a new start or inputs, unresolved capacity stays held and both reports remain linked to one worker while the old authority and attempt are reconciled

#### Scenario: Two workers share a node

- **WHEN** one installation lease covers two workers and only one has the requested profile and sufficient capacity
- **THEN** the operator lookup identifies the shared node and both workers and only the eligible worker may receive the job

#### Scenario: Health and enrollment disagree

- **WHEN** an authorized worker reports a different host or its last observation exceeds the applicable freshness limit
- **THEN** omniGate withholds the assignment, reports the discrepancy and keeps the broker's binding intact

#### Scenario: The signed copy ends while the node has contact

- **WHEN** the factory has not confirmed the check-out again before the signed copy ends
- **THEN** omniManager stops the work, even though the node still reaches omniGate, and the worker stays checked out until the attempt is resolved

#### Scenario: A QA worker is online

- **WHEN** the only available worker has a browser QA profile and a caller requests a general CI job
- **THEN** the request has no eligible worker and does not expand the enrolled worker's scope

### Requirement: Submission receipts, attempt numbers and held capacity

omniGate SHALL bind each submission to an authenticated scope, operation identifier and
immutable request digest. An authorized identical retry SHALL return the existing
receipt. Changed content under the same identity SHALL conflict. Attempt numbers within
a job SHALL only increase.

A held attempt SHALL track two questions separately: whether the work has ended, and
whether the job may close or run again. The shared rules say who answers the second.
Capacity SHALL be released only when the host proves that the work has ended, or when
the Foundry operator takes a lost host out of service.

#### Scenario: Submit response is lost

- **WHEN** a client repeats an identical accepted request and then changes the payload under the same operation identifier
- **THEN** the first retry returns the original job and the changed retry conflicts without a second attempt

#### Scenario: The work of a held attempt has ended

- **WHEN** the host proves that a held attempt's work has ended and nobody has decided its outcome
- **THEN** its capacity is released once and the job neither closes nor runs again

### Requirement: Stop requests and result checks

Cancellation SHALL be idempotent. omniGate SHALL distinguish a request to stop from a
confirmed stop and SHALL accept confirmation only from host evidence, an unredeemed permit
or proof that no permit was issued. It SHALL retain capacity until release is proven safe.

On a host outside the governed estate, omniManager SHALL report results directly to
omniGate. Before verifying an outcome omniGate SHALL verify the attempt number, original
worker, host binding, qualified profile, tools, scope, input and output digests, current
authority and required evidence. It SHALL preserve an audit record of late, duplicate or
conflicting outcomes without repeating effects.

#### Scenario: Cancellation races completion

- **WHEN** a cancellation is pending and the host reports completion
- **THEN** a single verified outcome records the ordering or the attempt stays held, with both events preserved

#### Scenario: A closed attempt presents a result

- **WHEN** a result carries a closed or lower attempt number or evidence from a different worker
- **THEN** the result cannot alter the accepted state, release an active reservation or authorize any downstream action

#### Scenario: A launcher claims the work finished

- **WHEN** a launcher reports completion and the host has reported nothing
- **THEN** omniGate records an observation and the job does not complete

### Requirement: Agent instances belong to one attempt

Each agent instance SHALL be one execution of a bound configuration within a
single authorized attempt. The restricted record SHALL distinguish each
instance by an attempt-scoped ID and link it to the worker, job, node,
configuration, start, termination or unresolved state and evidence. Multiple
instances SHALL share the attempt's reservation, approved action limits and
spending cap. They SHALL NOT create another permit, retry, independent
reviewer or authority. A fixed command SHALL record its digest and require
skill qualification without any agent instance, persona or behavioral
assessment. For an escape test, the approval that the shared rules require
SHALL take the place of that qualification.

#### Scenario: A runtime coordinates two agents

- **WHEN** the approved runtime starts two authorized instances in one attempt for Atlas and requests an unapproved third configuration
- **THEN** two distinct instance records link to one attempt and one budget, the third start is refused and neither instance counts as an independent worker

#### Scenario: One worker completes three different assignments

- **WHEN** Atlas W-127 writes tests with Claude Code instance I-31 for J-17, reviews unrelated code with Codex instance I-52 for J-18 and runs a fixed test command for J-19
- **THEN** three separately authorized attempts and two agent instances remain attributable to one worker, with independently verifiable evidence for the fixed command

### Requirement: Replaceable agent runtime

For an agent attempt, omniManager SHALL start openBot through a versioned local contract
that carries the inputs, approved work order, limits, an output location and a stop signal.
openBot SHALL refuse a work order whose digest differs from the redeemed permit. It SHALL
then run the approved agent runtime with its instructions, limits, a stop signal and
connections to the gate and key broker. A fixed command without an agent MAY use a plain
sandbox. omniManager SHALL then make the same digest check before it starts the command. A
plain sandbox SHALL have the same limits as the action executor's environment and SHALL use
a setup that has passed the escape tests. Before each agent start, openBot SHALL verify
that the actual components match the approved configuration. A mismatch SHALL prevent that
start. openBot SHALL use safeBot for standard agent work and dangerBot only for an approved
privileged sandbox or node maintenance job. A change of class SHALL require a new approved
job. The gate SHALL receive an opaque attempt-scoped worker reference and verified limits.
No sandbox or agent SHALL receive a reusable credential, lease, permit or control-service
credential. The runtime SHALL return a finish class and outputs with digests. The worker
profile SHALL name the approved runtime by version and digest, and a caller SHALL NOT
choose its version. An agent or model request SHALL follow the requirement for agent, model
and spending choices. A runtime SHALL NOT receive a lease, a permit, or a credential for
omniGate, the approval service, the Enrollment Broker or a launcher. It SHALL NOT start
work on another node. A runtime that cannot honor the domain overlay required by a worker
class SHALL be refused for that class. Changing the runtime SHALL require a new
qualification of the affected profile and SHALL NOT require new enrollment.

An action executor is the component inside the sandbox that runs approved
operations for an omniWorker. It MAY run without its original control
service. In that case the external action gate SHALL replace all permission
checks and audit records of that service before qualification. The executor
SHALL be built from pinned source whose license permits this use and SHALL
require no vendor license key or connection. The gate SHALL fail closed.
An agent SHALL reach the executor only through the gate. Built-in command
and file tools SHALL be disabled or pass through the gate. Refuse a runtime
that can do neither. A hook that can be skipped or that fails open SHALL NOT satisfy
this rule. The key broker SHALL refuse tools that run at the model provider unless
the work order allows them.

The agent runtime and the action executor SHALL run in separate isolated environments. The
executor's environment SHALL reach only the addresses named in the approved work order. It
SHALL NOT reach the gate, the key broker or any service on its host, through any of the
host's addresses. The runtime's environment SHALL hold no workspace, key or host folder and
SHALL reach only the gate and key broker connections opened for its attempt. Both rules
SHALL apply to every execution class except node maintenance, which has its own controls.
At isolation levels 2 and 3 the agent runtime SHALL run outside the Windows account or
virtual machine that holds the action executor. The shared rules say when it needs a
virtual machine of its own. Otherwise it MAY run in a container. The node SHALL have
current evidence for the level of each environment.

A program that the executor runs SHALL NOT be able to control the executor. It
SHALL NOT change the executor's settings or access checks, or send it commands.
openBot SHALL confirm this in every attempt before the first action. When it
cannot, no action SHALL run.

Executor and gate logs SHALL be treated as sensitive. They
SHALL be readable only by those allowed to read the job's evidence and SHALL NOT be
sent to a shared log or a vendor.

#### Scenario: A standard or privileged tool asks for worker credentials

- **WHEN** an agent in safeBot or dangerBot requests the worker's reusable credentials or tries to reuse a reference in another attempt
- **THEN** the gate refuses the operation and no reusable credential or start permit enters tool inputs, outputs or snapshots

#### Scenario: The runtime changes for a worker profile

- **WHEN** an approved replacement runtime is qualified for a profile while an attempt is running
- **THEN** the running attempt keeps its original runtime, new attempts use the replacement and the worker keeps its identity and any still-valid enrollment

#### Scenario: A runtime cannot enforce a required permission

- **WHEN** a worker class requires an overlay rule that the selected runtime does not support
- **THEN** placement is refused before capacity is reserved or any input is released

#### Scenario: A runtime reaches outside its attempt

- **WHEN** a runtime tries to contact a control service, use another worker's workspace or start work on another node
- **THEN** the host blocks the action and records it with the attempt

#### Scenario: An action executor runs without its product's server

- **WHEN** a qualified action executor runs while its product's control service is absent
- **THEN** the attempt completes and every requested action has a decision recorded by the action gate

#### Scenario: An action executor's source or license is unclear

- **WHEN** a proposed action executor has no available source, unclear license terms or a vendor license check
- **THEN** its profile is not qualified and no job is placed on it

#### Scenario: The action gate is unavailable or bypassed

- **WHEN** the gate cannot decide or record an action, or an agent calls the action executor directly
- **THEN** the action does not run

#### Scenario: An agent uses its own command tool

- **WHEN** an agent tries to run a command with a tool built into the agent
- **THEN** the command passes through the action gate with a recorded decision or does not run

#### Scenario: A plain sandbox was not tested

- **WHEN** a fixed command would start in a plain sandbox whose settings differ from those that passed the escape tests
- **THEN** omniManager does not start the command

#### Scenario: A sandbox tries to reach its host

- **WHEN** a program started by an allowed command connects to the gate, the key broker, a service on any of the host's addresses or an address outside the work order
- **THEN** the connection fails

#### Scenario: A program tries to control the executor

- **WHEN** a program started by an allowed command tries to change the executor's settings or access checks, or to send it a command
- **THEN** the executor refuses and still accepts actions only from the gate

#### Scenario: The executor's protection cannot be confirmed

- **WHEN** openBot cannot confirm before the first action that the executor refuses such a program
- **THEN** no action runs and the attempt reports why

#### Scenario: The agent runtime looks for another way out

- **WHEN** an agent runtime tries to open a workspace file, a host folder or any connection other than its gate and key broker
- **THEN** the attempt fails and no project file or key is exposed

#### Scenario: A command contains private text

- **WHEN** an action executor or the gate logs a command and a user without access to the job's evidence requests that log
- **THEN** the request is refused and the text appears in no shared log

### Requirement: Spending balance within the cap

Before each call the key broker SHALL set aside the most that call can cost and SHALL
refuse a call that could pass the job's spending cap. A call whose cost is unknown SHALL
be charged in full. Each permit SHALL carry only the amount left, and an attempt with
unknown usage SHALL count as having spent its full allowance.

#### Scenario: Spending reaches the cap

- **WHEN** the next model call could take the job past its spending cap
- **THEN** the broker refuses that call and the attempt reports the cap as the reason

#### Scenario: A later attempt inherits the remaining cap

- **WHEN** an earlier attempt spent part of the job's cap or its usage is unknown
- **THEN** the next permit carries only the amount left and a larger cap needs a new approval

### Requirement: Cost records outside the runtime

omniManager SHALL return measured usage for each attempt, by agent and model
where available, and omniGate SHALL keep it with the attempt. Missing or estimated
figures SHALL be marked. A runtime's own analytics SHALL NOT be the only cost record.

#### Scenario: The runtime is replaced

- **WHEN** a worker profile moves to another runtime
- **THEN** earlier cost records remain readable and new attempts record the same fields

### Requirement: New workloads use worker profiles

A new kind of work SHALL be added as a qualified worker profile without changing the
caller API or launcher contract. Work that uses no agent SHALL follow the same
permit, limit, record and result rules. A new operation on a governed host SHALL
still require clearing registration.

#### Scenario: A test job has no agent

- **WHEN** an approved build or test job runs a fixed command with no agent
- **THEN** it uses the same permit, limits and result record as an agent job

### Requirement: Isolation rules and escape tests

The approved rules that set a job's isolation level SHALL consider the job's rights, the
origin of its code, its data, its network access and its credentials.

The evidence that a node supports a level SHALL come from escape tests with the node's
exact operating system, isolation software, images, sandbox settings, openBot and
omniManager versions. The evidence SHALL say whether the sandbox could use a network.
omniGate SHALL NOT place a job that needs a setup for which the node has no current
evidence. A change to any of these or to the tests, or expired evidence, SHALL remove the
level until the tests pass again. omniManager SHALL run the escape tests on its node as a
test attempt, and omniGate SHALL judge the results.

At level 1, a node SHALL NOT pass while a security update for its operating system or
isolation software is waiting. omniManager SHALL look for such updates every day. When one
has waited for 7 days, the node SHALL lose level 1 until it is updated and passes again.

The tests for every level SHALL treat the code in the sandbox as hostile. They SHALL try
to reach the host, another sandbox and the agent runtime.

At level 2, the Windows account SHALL be a standard account that serves one sandbox at a
time. It SHALL hold no other work or credential and SHALL NOT be able to open the files
of another account or of omniManager. Limits on network access SHALL be enforced outside
WSL. The escape tests SHALL show that one account's WSL cannot reach another's.

#### Scenario: A node's software changes

- **WHEN** an update changes a node's WSL version after its escape tests passed
- **THEN** the node receives no new level 2 job until the tests pass again

#### Scenario: A sandbox setting changes

- **WHEN** a sandbox setting, an image or the openBot version on a node changes after its escape tests passed
- **THEN** the node receives no new job at that level until the tests pass again

#### Scenario: A security update waits too long

- **WHEN** a security update for a node's container software has waited for 7 days since omniManager found it
- **THEN** no new attempt runs at level 1 on that node until it is updated and passes the tests again

### Requirement: Sandbox records and snapshots

omniGate SHALL record each sandbox's owner, scope, node, recipe digest, limits, expiry,
state and snapshot digests, and SHALL reserve its capacity until destruction is proven.
A snapshot SHALL be verified before reuse, SHALL NOT contain credentials and SHALL NOT
be used outside its scope. A reusable snapshot SHALL be rebuilt from the approved recipe
by a builder that runs no agent.

#### Scenario: Several jobs build and use one sandbox

- **WHEN** a privileged job works out a recipe, an agent-free builder rebuilds the sandbox from the approved recipe, a separate check verifies its snapshot and standard test jobs then use it
- **THEN** each test starts in a fresh copy of the verified snapshot under its own permit and the sandbox capacity is charged to the node once

#### Scenario: A sandbox expires

- **WHEN** a sandbox reaches its expiry while a job is using it
- **THEN** no new job may use it, the running job is stopped and capacity is released once only after the host proves destruction

### Requirement: Node repair steps

Before a diagnosis or a repair starts, omniGate SHALL stop placement on the node and
confirm that no other attempt is open, and omniManager SHALL isolate other work's data and
credentials. Before administrator rights are granted for a repair, omniManager SHALL also
record a recovery method. Activity records SHALL leave the node as they are produced. After
a repair, the node SHALL stay out of service until a check that runs off the node,
independent of the repair agent, passes. After a diagnosis alone, it MAY return to work
once the diagnosis has ended. The key broker for this work SHALL run off the node, so that
an administrator there cannot read a key.

#### Scenario: A diagnosis is requested on a busy node

- **WHEN** a diagnosis is requested for a node with another open attempt
- **THEN** placement stops and the diagnosis waits until that attempt is closed and other work's data and credentials are isolated

#### Scenario: An approved repair succeeds

- **WHEN** an emptied node completes an approved repair within its window and the independent check passes
- **THEN** administrator rights have ended, the records exist off the node and placement may resume

#### Scenario: Records stop or verification fails

- **WHEN** off-node records stop during a repair or the independent check fails afterward
- **THEN** administrator rights end and the node receives no work until it is rebuilt or verified

### Requirement: Recovery from lost or restored records

After a restore, failover or journal loss that may have removed records, the
affected service SHALL start frozen. It SHALL raise a recovery number held outside its
database and SHALL reject permits issued under a lower number. It SHALL compare
independent records before reopening and SHALL hold every job it cannot account for. A
missing redemption record from the affected period SHALL NOT prove that an attempt
never started. A host that has lost its journal SHALL leave service until it has been
checked.

#### Scenario: omniGate returns to an earlier state

- **WHEN** omniGate is restored to a time before a permit was redeemed
- **THEN** it starts frozen, the earlier permit is refused and no further attempt starts until the job is accounted for

#### Scenario: A host loses its journal

- **WHEN** a rebuilt host without its journal receives an earlier launch request
- **THEN** nothing starts and the host stays out of service until it has been checked

### Requirement: Controlled replacement and rollback

A launcher change and a runtime change SHALL be separate operations and SHALL NOT
be combined for the same scope. Each SHALL freeze new launches, account for every
open attempt, change the binding and run a canary before reopening. The canary SHALL be
a test attempt and the only new launch during the freeze. A freeze SHALL
NOT block results, cancellations or health reports. Open attempts SHALL keep their
original launcher and runtime. Rollback SHALL follow the same steps and SHALL NOT
restore earlier database contents. A change SHALL preserve enrollment, audit
history, authorization checks and caller-visible behavior. Qualification SHALL
exercise two independent launchers and two independent runtimes in every
combination through the same client and compare effects against independent
observations. A test double alone SHALL NOT qualify a live deployment. The clearing
launcher MAY be exercised in a separate test runner group. That SHALL NOT qualify a
governed host.

#### Scenario: Change the launcher while a job is running

- **WHEN** an attempt is running and an approved launcher change takes effect for its host class
- **THEN** the attempt finishes under its original launcher, new attempts use the new one and runtime, profile and lease records are unchanged

#### Scenario: Roll back with an uncertain attempt

- **WHEN** a binding returns to its earlier launcher or runtime while an attempt under the replacement has an uncertain outcome
- **THEN** only new attempts use the restored binding, the uncertain attempt stays held and its evidence remains available

#### Scenario: Freeze during live work

- **WHEN** an operator freezes launches while attempts are running
- **THEN** no new attempt launches except the canary of an approved change, and results, cancellations and health reports are still accepted

#### Scenario: Compare every combination

- **WHEN** the same synthetic workload and fault schedule run against each launcher and runtime pair in separate test environments
- **THEN** every pair preserves the expected public outcomes, refusal reasons, evidence requirements and start counts
