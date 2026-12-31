## Purpose

Say how omniGate, omniManager and openBot carry out an approved job. The shared
`foundry-orchestration` rules in openXfactory say what callers, launchers, node owners and
approvers can rely on, and who decides. The shared `worker-identity-and-learning` rules
say which worker may be trusted with a job. The rules here say how the Foundry keeps those
promises.

**omniGate** admits jobs and keeps their records. **omniManager** runs on each machine,
which is called an **omniNode**. **openBot** runs the agents of one job on that machine. An
**omniWorker** is a persistent digital worker. The Foundry owner, Foundry operator, node
owner, approval service, permit, worker copy, executor, agent adapter, installation, safety
limits and isolation levels mean what the shared rules say. So do the Domain, Tenant and Subject
Formen.

The **agent runtime** runs the agents of one attempt. The **action gate** checks and records
every action an agent asks for. The **key broker** uses a model key for an agent without
revealing it. The gate and the key broker belong to openBot.

## ADDED Requirements

### Requirement: Shared rules come first

The Foundry SHALL follow the shared `foundry-orchestration` and
`worker-identity-and-learning` rules at one exact openXfactory revision. When a rule
here and a shared rule disagree, the shared rule SHALL apply. Nothing here SHALL
change who approves a job, who settles a held job, a time limit, an isolation level or
what clearing decides.

A temporary host record SHALL take the place of a lease or a broker's binding here only as
the shared rules allow. A test attempt SHALL be excused only from what the shared rules
waive, replace or open for it.

#### Scenario: A rule here would allow more

- **WHEN** a rule here would allow something that a shared rule refuses
- **THEN** the Foundry refuses it and records the difference for the Foundry owner

#### Scenario: The shared rules change

- **WHEN** openXfactory publishes a new version of the shared rules
- **THEN** the Foundry keeps following its selected version until a reviewed change selects the new one

### Requirement: Placement and capacity belong to omniGate

omniGate SHALL choose the node for each attempt and SHALL reserve capacity there in the same
transaction that creates the attempt. It SHALL NOT choose a worker, a worker copy, an executor
or an agent. The omniManager of that node chooses them under the shared rules, and omniGate
checks the choice. A launcher or runtime SHALL NOT choose, change or suggest any of them.
Concurrent placements SHALL respect the host's limit and the ring's limit. omniGate SHALL own
the attempt record.

omniGate SHALL leave out a node that has no suitable worker copy left for the job. A copy is
left when the node reports more free suitable copies than it has open attempts that still have to
choose. A held attempt does not choose any more. A node's report of its worker copies SHALL serve
this step only and SHALL NOT count as permission.

Where a clearing operation, a review decision or a crew's record already names the worker,
omniGate SHALL choose only a node that holds a copy of that worker. It SHALL accept no other
worker for the attempt.

#### Scenario: Two claims compete for the last slot

- **WHEN** two jobs are placed at the same time and one node has room for only one of them
- **THEN** at most one reservation succeeds there and the other job cannot start against that capacity

#### Scenario: A launcher reports a different node

- **WHEN** a launcher delivers or reports an attempt on a node other than the one omniGate chose
- **THEN** the permit cannot be redeemed there, no input is released and the mismatch is recorded

#### Scenario: Two jobs meet one worker copy

- **WHEN** a node has room for two jobs and reports one suitable worker copy that is free, and two jobs wait for it
- **THEN** one job is placed there and the other one waits or goes to another node

#### Scenario: Clearing has already fixed the worker

- **WHEN** a registered operation names one worker and no copy of that worker is available
- **THEN** the job waits or is refused and no other worker receives it

#### Scenario: A reviewer has already been named

- **WHEN** the Domain, Tenant and Subject Formen have named one worker to review a result and another qualified worker is free
- **THEN** omniGate accepts only a copy of the named worker for the review, or the job waits

### Requirement: An accepted choice takes one worker copy

omniManager SHALL show its choice with the permit, its host proof and a one-time value. When
the choice passes the checks in the shared rules, omniGate SHALL store it together with the
request for the check-out. It SHALL do so only while the attempt is open, in one step that no
cancellation or freeze can come between. From then on that worker copy SHALL be taken, and omniGate SHALL
refuse it for any other attempt. It SHALL be free again only when the attempt has closed, its
capacity is released and the factory has confirmed the report of its end.

A refused choice SHALL reserve nothing, and omniGate SHALL record it. omniManager MAY then offer
another one. After the first choice of an attempt it MAY offer at most three more. The factory
that the job belongs to MAY set a lower number. A refusal for a cause outside the choice, such as
a freeze, SHALL NOT count.

omniGate SHALL ask the owning factory to sign out that worker copy to that node. A saved copy
of the worker record SHALL NOT count as a check-out. While no answer arrives, omniGate SHALL
release no input, SHALL keep the attempt and its reservation open and SHALL repeat the same
request. omniManager SHALL then ask again with the same one-time value.

When, before the permit is redeemed, the factory refuses, the job is cancelled, another required
check fails or the permit expires, omniGate SHALL close the attempt as never started and
release its reservation once. Where the shared rules do not accept an unredeemed permit as
proof that no input arrived, the attempt SHALL stay open instead.

When no worker copy fits or no further choice is allowed, omniManager SHALL return the permit
unused. Its proof that nothing started SHALL show that it has closed the attempt in its journal
and will refuse any input that still arrives. omniGate SHALL NOT place that job on that node
again until a worker copy there has become free, the node's report of its worker copies has
changed or the Foundry operator allows it. The same SHALL hold after the factory has refused
the node's choice. The release of the worker copy that this attempt itself had taken, and the
node's report of it, SHALL NOT count as such a change. When no other node fits, the job SHALL
wait.

When an attempt for which omniGate asked for a check-out has closed and its capacity is
released, omniGate SHALL report the end to the factory, with references to any proposals
that the worker copy returned. It SHALL repeat the report until the factory confirms it.

#### Scenario: Two attempts choose one worker copy

- **WHEN** two attempts receive a choice of the same worker copy at the same time
- **THEN** omniGate accepts one, refuses the other and asks for one check-out

#### Scenario: A node has used up its choices

- **WHEN** omniGate has refused the first choice of an attempt and every further one that the limit allows
- **THEN** it refuses every further choice, omniManager returns the permit unused and no input is released

#### Scenario: A returned job does not go back and forth

- **WHEN** a node has returned a job unused and nothing about its worker copies has changed since
- **THEN** omniGate offers the job to another node or lets it wait, and an operator can see why

#### Scenario: A refused check-out frees its own copy

- **WHEN** the factory refused a check-out and the only change on that node since then is that the refused worker copy is free again
- **THEN** omniGate does not place the job there again and offers it to another node or lets it wait

#### Scenario: The factory refuses the check-out

- **WHEN** omniGate has accepted a choice, no input could be read yet and the factory's record shows that worker copy signed out for another attempt
- **THEN** no input is released, the attempt closes as never started and its reservation is released once

#### Scenario: The factory does not answer

- **WHEN** omniGate has accepted a choice and no answer to its check-out request arrives
- **THEN** no input is released, the attempt stays open and omniGate repeats the request until the factory answers, the job is cancelled or the permit expires

#### Scenario: A check fails after the check-out

- **WHEN** the factory has signed the worker copy out, no input could be read yet and the job's approval is withdrawn before the permit is redeemed
- **THEN** no input is released, the attempt closes as never started, its reservation is released once and the factory checks that copy in

#### Scenario: The report of an ended attempt is lost

- **WHEN** an attempt has closed, its capacity is released and the factory has not confirmed the report
- **THEN** omniGate repeats the report, the factory checks that worker copy in once and the copy stays taken until then

### Requirement: Scoped worker location and availability

omniGate SHALL distinguish a worker profile, an enrolled omniWorker, each of its worker copies,
the omniNode that holds a copy and the execution environment. An authorized operator lookup
SHALL distinguish the broker's binding of a worker copy to its host from the last reported host
and observation time. A node SHALL be eligible for a job only with a suitable worker copy that
has a currently authorized binding, fresh matching health, a compatible and qualified profile,
current evidence for an isolation level that the shared rules allow for the job, a policy that
allows the job and remaining capacity on the host and in the ring's share. Node maintenance
needs no evidence for an isolation level. A role name, label, runner count or launcher report
alone SHALL NOT establish readiness.

A factory worker MAY have several worker copies, on one node or on several, and MAY have none.
Each copy SHALL have at most one active node binding and SHALL do one job at a time. When
different hosts claim the same worker copy, omniGate SHALL accept no choice of that copy and
SHALL redeem no permit for it until all conflicting execution authority is resolved. When two
hosts present the same check-out and the factory's record cannot show which is genuine,
omniGate SHALL also request a stop of the work on both. The worker's other copies SHALL stay
usable, apart from the limit that the shared worker rules set for a worker with an agent ID. Neither another worker copy nor a copied persona, wallet reference or skill release
SHALL create a second qualified worker or an independent reviewer.

omniManager SHALL manage local workers, report which worker copies it holds and which are free,
request lease renewal, report authenticated health and enforce local limits. It SHALL stop an
attempt's work when the signed copy of the worker record ends. While the node has contact,
omniGate SHALL send a new copy of that record only after the factory has confirmed the
check-out again. The factory SHALL map each worker copy to an authorized node, to the lease of
that host where it has one, to a host-local worker ID and to a broker revision. Moving a worker
copy to another node SHALL block new starts with it until any open attempt is resolved, the old
location can no longer execute, the owning factory has recorded the new node and the new binding
is verified. A move SHALL NOT copy the old
permit, lease, sandbox or grant.

#### Scenario: Local IDs repeat or a worker copy moves

- **WHEN** two hosts each report local worker W1 or a move leaves an old location unresolved
- **THEN** omniGate distinguishes the full bindings and refuses any worker copy with an ambiguous or stale mapping

#### Scenario: Atlas has copies on two nodes

- **WHEN** Atlas has three copies on node A and five on node B and an operator looks him up
- **THEN** the lookup shows one worker with eight copies, each with its own node, binding and state, and each free copy can do a job of its own

#### Scenario: Two nodes claim one worker copy

- **WHEN** node A loses contact during an unresolved attempt with copy 2 of Atlas and node B reports a binding for that same copy
- **THEN** neither host receives a new start or inputs for that copy, unresolved capacity stays held, both reports remain linked to one worker while the old authority and attempt are reconciled, and his other copies can take work within the shared limits

#### Scenario: Two running nodes present one check-out

- **WHEN** two nodes that both run work present the same check-out and the factory's record cannot show which is genuine
- **THEN** omniGate requests a stop on both, neither receives a new start for that worker copy and capacity stays held until the conflict is resolved

#### Scenario: Two workers share a node

- **WHEN** one host's lease covers two workers and only one has the requested profile and a free copy
- **THEN** the operator lookup identifies the shared node and both workers, and omniGate accepts only a choice of the eligible worker

#### Scenario: Health and enrollment disagree

- **WHEN** an authorized worker copy reports a different host or its last observation exceeds the applicable freshness limit
- **THEN** omniGate accepts no choice of that copy, reports the discrepancy and keeps the broker's binding intact

#### Scenario: The signed copy ends while the node has contact

- **WHEN** the factory has not confirmed the check-out again before the signed copy ends
- **THEN** omniManager stops the work, even though the node still reaches omniGate, and the worker copy stays checked out until the attempt is resolved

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
Capacity SHALL be released only when the host proves that the work has ended, or when the
Foundry operator takes a lost host out of service after the attempt's offline limit has
passed.

When the shared rules make a further attempt wait, omniGate SHALL work out the last moment at
which the earlier work could be running. It SHALL count the offline limit from its last answer
to that host. When omniGate has lost the time of that answer, it SHALL count from its own
restart. An earlier end SHALL count only when that host is bound by it too:

- the run deadline in the permit
- the end of a signed copy of the worker record, or of a temporary host record, as the host
  last received it from omniGate
- the end of a lease, once it has passed and the Enrollment Broker confirms that the host got
  no later one

omniGate SHALL then add a fixed margin for a slow answer, a difference between clocks and the
time that a stop takes. Revoking a lease, withdrawing a record or taking the host out of service
SHALL NOT shorten the wait. An operator SHALL be able to see why a job waits and until when.

#### Scenario: Submit response is lost

- **WHEN** a client repeats an identical accepted request and then changes the payload under the same operation identifier
- **THEN** the first retry returns the original job and the changed retry conflicts without a second attempt

#### Scenario: The work of a held attempt has ended

- **WHEN** the host proves that a held attempt's work has ended and nobody has decided its outcome
- **THEN** its capacity is released once and the job neither closes nor runs again

#### Scenario: A further attempt waits for a lost host

- **WHEN** omniGate last answered a host 20 minutes ago, the offline limit is 60 minutes, no other time limit ends sooner and a further attempt is approved
- **THEN** none starts for the next 40 minutes and the margin unless the host proves the end first, and an operator can see until when the job waits

#### Scenario: omniGate restarts during a wait

- **WHEN** omniGate restarts while a further attempt waits and the time of its last answer to the host is lost
- **THEN** the offline limit is counted from the restart and no further attempt starts earlier unless the host proves the end first

#### Scenario: A lease may have been renewed during the wait

- **WHEN** a further attempt waits for a host that omniGate cannot reach, and the lease that omniGate knows ends before the offline limit
- **THEN** that end does not shorten the wait until the Enrollment Broker confirms that the host got no later lease

### Requirement: Stop requests and result checks

Cancellation SHALL be idempotent. omniGate SHALL distinguish a request to stop from a
confirmed stop. It SHALL accept confirmation only from host evidence or, before a permit is
redeemed, from proof under the shared rules that no input arrived. It SHALL retain capacity
until release is proven safe.

On a host outside the governed estate, omniManager SHALL report results directly to
omniGate. Before verifying an outcome omniGate SHALL verify the attempt number, original
worker copy, host binding, qualified profile, executor, chosen agent configurations, tools,
scope, input and output digests, current authority and required evidence. It SHALL preserve an
audit record of late, duplicate or conflicting outcomes without repeating effects.

#### Scenario: Cancellation races completion

- **WHEN** a cancellation is pending and the host reports completion
- **THEN** a single verified outcome records the ordering or the attempt stays held, with both events preserved

#### Scenario: A closed attempt presents a result

- **WHEN** a result carries a closed or lower attempt number or evidence from a different worker copy
- **THEN** the result cannot alter the accepted state, release another attempt's reservation or authorize any downstream action

#### Scenario: A launcher claims the work finished

- **WHEN** a launcher reports completion and the host has reported nothing
- **THEN** omniGate records an observation and the job does not complete

### Requirement: Agent instances belong to one attempt

Each agent instance SHALL be one execution of a bound configuration within a
single authorized attempt. The restricted record SHALL distinguish each
instance by an attempt-scoped ID and link it to the worker copy, job, node,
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

This Foundry SHALL allow only openBot as the executor for agent work, until the Foundry owner
decides otherwise after a trial that compares it with an agent on its own. Every agent SHALL
run inside openBot, even an agent that brings a sandbox of its own. omniManager SHALL start
every executor through one versioned local contract. The contract SHALL carry the inputs,
approved work order, a reference to the attempt, limits, an output location and a stop signal,
and SHALL return the status of the work and its results. openBot SHALL refuse a work order
whose digest differs from the redeemed permit. It SHALL then run the approved agent runtime
with its instructions, limits, a stop signal and connections to the gate and key broker. A
fixed command without an agent MAY use a plain sandbox. omniManager SHALL then make the same
digest check before it starts the command. A plain sandbox SHALL have the same limits as the
action executor's environment and SHALL use a setup that has passed the escape tests. Before
each agent start, openBot SHALL verify that the actual components match the accepted choice and
the approved configuration. A mismatch SHALL prevent that start. openBot SHALL use safeBot for
standard agent work and dangerBot only for an approved privileged sandbox or node maintenance
job. The gate SHALL receive an opaque attempt-scoped worker reference and verified limits. No
sandbox or agent SHALL receive a reusable credential, lease, permit or control-service
credential. The runtime SHALL return a finish class and outputs with digests. The worker
profile SHALL name the approved runtime by version and digest, and a caller SHALL NOT choose
its version. An agent or model request SHALL follow the requirement for agent, model and
spending choices. A runtime SHALL NOT receive a lease, a permit, or a credential for omniGate,
the approval service, the Enrollment Broker or a launcher. It SHALL NOT start work on another
node. A runtime that cannot honor the domain overlay required by a worker class SHALL be
refused for that class. Changing the runtime SHALL require a new qualification of the affected
profile and SHALL NOT require new enrollment.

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

#### Scenario: An agent has a sandbox of its own

- **WHEN** a job needs Claude Code and the node could also start it alone in its own sandbox
- **THEN** omniManager starts it only inside openBot, and its actions still pass through the action gate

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
- **THEN** the access is blocked and recorded and no project file or key is exposed

#### Scenario: A command contains private text

- **WHEN** an action executor or the gate logs a command and a user without access to the job's evidence requests that log
- **THEN** the request is refused and the text appears in no shared log

### Requirement: Each agent has a tested adapter

openBot SHALL run an agent only through an agent adapter for that agent, also when an agent
runtime starts it. The adapter SHALL turn off the agent's own command and file tools or route
them through the action gate. It SHALL send model calls only through the key broker and SHALL
hold no key. An adapter SHALL NOT change the gate, the key broker or a safety limit.

Each adapter SHALL be part of an openBot release and SHALL be tested with that release against
exact versions of its agent. The evidence SHALL name the openBot release, the adapter and the
agent version. The tests SHALL pass before the Foundry owner allows that release, so they are
not jobs of this Foundry. openBot SHALL NOT start an agent version that the evidence does not
name.

#### Scenario: An agent version has not been tested

- **WHEN** a node holds a new Claude Code version that was not tested with its adapter
- **THEN** openBot refuses to start it, no model call and no action runs, and the attempt reports why

#### Scenario: An agent keeps a tool of its own

- **WHEN** an agent has a command or file tool that its adapter can neither turn off nor route through the gate
- **THEN** the adapter fails its test and this Foundry does not allow that agent

#### Scenario: An adapter for a second agent is added

- **WHEN** a new openBot release adds an adapter for a second agent
- **THEN** both agents pass the same gate under the same rules, and the evidence for the first agent stays valid only as far as the rules on a changed openBot version allow

### Requirement: Spending balance within the cap

Before each call the key broker SHALL set aside the most that call can cost and SHALL
refuse a call that could pass the job's spending cap. A call whose cost is unknown SHALL
be charged in full. Each permit SHALL carry only the amount left, and an attempt with
unknown usage SHALL count as having spent its full allowance.

#### Scenario: Spending reaches the cap

- **WHEN** the next model call could take the job past its spending cap
- **THEN** the key broker refuses that call and the attempt reports the cap as the reason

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

A new kind of work SHALL be added as a qualified worker profile without changing the caller
API or launcher contract. Work that uses no agent SHALL follow the same permit, limit,
record and result rules. The shared rules say when a new operation also needs clearing
registration.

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

#### Scenario: A level 2 sandbox tries another account

- **WHEN** an administrator inside a level 2 sandbox tries to open another account's files, omniManager's files or another account's WSL
- **THEN** the access is blocked and recorded, and only files that Windows shares with every account can be read

#### Scenario: A node's software changes

- **WHEN** an update changes a node's WSL version after its escape tests passed
- **THEN** the node receives no new level 2 job until the tests pass again

#### Scenario: A sandbox setting changes

- **WHEN** a sandbox setting, an image or the openBot version on a node changes after its escape tests passed
- **THEN** the node receives no new job at that level until the tests pass again

#### Scenario: A security update waits too long

- **WHEN** a security update for a node's container software has waited for 7 days since omniManager found it
- **THEN** the node receives no new job at level 1 until it is updated and passes the tests again

### Requirement: Sandbox records and snapshots

omniGate SHALL record each sandbox's owner, scope, node, recipe digest, limits, expiry,
state and snapshot digests, and SHALL reserve its capacity until destruction is proven.
A snapshot SHALL be verified before reuse, SHALL NOT contain credentials and SHALL NOT
be used outside its scope. A reusable snapshot SHALL be rebuilt from the approved recipe
by a builder that runs no agent. The approval of that rebuild job SHALL name the
recipe's digest and SHALL count as the approval of the recipe.

#### Scenario: Several jobs build and use one sandbox

- **WHEN** a privileged job works out a recipe, an agent-free builder rebuilds the sandbox from the approved recipe, a separate check verifies its snapshot and standard test jobs then use it
- **THEN** each test starts in a fresh copy of the verified snapshot under its own permit and the sandbox capacity is charged to the node once

#### Scenario: A recipe changes after approval

- **WHEN** a rebuild job is about to start and the recipe's digest differs from the one that its approval names
- **THEN** the rebuild does not start and no snapshot is made

#### Scenario: A snapshot is not fit for reuse

- **WHEN** a snapshot is unverified, contains a credential or belongs to another scope
- **THEN** no job starts from it and the refusal is recorded

#### Scenario: A sandbox expires

- **WHEN** a sandbox reaches its expiry while a job is using it
- **THEN** no new job may use it, the running job is stopped and capacity is released once only after the host proves destruction

### Requirement: Node repair steps

Before a diagnosis or a repair starts, omniGate SHALL stop placement on the node and confirm
that no other attempt is open or still holds capacity, and omniManager SHALL isolate other
work's data and credentials. Before administrator rights are granted for a repair,
omniManager SHALL also record a recovery method. Activity records SHALL leave the node as
they are produced. After a repair, the node SHALL stay out of service until a check that
runs off the node, independent of the repair agent, passes. After a diagnosis that leads to
no repair, it MAY return to work once the diagnosis has ended. The key broker for this work
SHALL run off the node, so that an administrator there cannot read a key. A repair SHALL use
its own model key with a low spending limit, and that key SHALL be revoked when the job
ends.

#### Scenario: A diagnosis is requested on a busy node

- **WHEN** a diagnosis is requested for a node where another attempt is open or still holds capacity
- **THEN** placement stops and the diagnosis waits until that attempt is closed, its capacity is released and other work's data and credentials are isolated

#### Scenario: An approved repair succeeds

- **WHEN** an emptied node completes an approved repair within its window and the independent check passes
- **THEN** administrator rights have ended, the repair's own key is revoked, the records exist off the node and placement may resume

#### Scenario: Records stop or verification fails

- **WHEN** off-node records stop during a repair or the independent check fails afterward
- **THEN** administrator rights end and the node receives no work until it is rebuilt or verified

### Requirement: Recovery from lost or restored records

After a restore, failover or journal loss that may have removed records, the affected
service SHALL start frozen. omniGate SHALL raise a **recovery number** held outside its
database and SHALL reject permits issued under a lower number. A loss at omniGate SHALL
cover every permit. A lost host journal SHALL cover only that host's permits. The service
SHALL compare independent records, including the factory's check-outs, before reopening and
SHALL hold every job it cannot account for. A missing redemption record from the affected
period SHALL NOT prove that an attempt never started. When only the factory's record shows
an attempt, omniGate SHALL hold it. It SHALL report the end once the node's journal proves
that nothing started, or once the attempt is settled under the rules for held work. Until
then that worker copy SHALL stay signed out. A host that has lost its journal SHALL leave service
until it has been checked.

#### Scenario: omniGate returns to an earlier state

- **WHEN** omniGate is restored to a time before a permit was redeemed
- **THEN** it starts frozen, the earlier permit is refused and no further attempt starts until the job is accounted for

#### Scenario: omniGate forgets a check-out

- **WHEN** omniGate is restored to a time before an attempt for which the factory signed out a copy of Atlas, and the node's journal proves that nothing started
- **THEN** omniGate reports that attempt as ended and the factory checks that copy in once

#### Scenario: A host loses its journal

- **WHEN** a rebuilt host without its journal receives an earlier launch request
- **THEN** nothing starts and the host stays out of service until it has been checked

### Requirement: Controlled replacement and rollback

A launcher change and a runtime change SHALL be separate operations and SHALL NOT be
combined for the same scope. Each SHALL freeze new launches, account for every open attempt,
change the binding and run a canary. It SHALL reopen only after a canary has passed. The
canary SHALL be a test attempt and the only new launch during the freeze. A freeze SHALL NOT
block results, cancellations or health reports. Open attempts SHALL keep their original
launcher and runtime. Rollback SHALL follow the same steps and SHALL NOT restore earlier
database contents. A change SHALL preserve enrollment, audit history, authorization checks
and caller-visible behavior. Qualification SHALL exercise two independent launchers and two
independent runtimes in every combination through the same client and compare effects
against independent observations. A test double alone SHALL NOT qualify a live deployment.
The clearing launcher MAY be exercised in a separate test runner group. That SHALL NOT
qualify a governed host.

#### Scenario: Change the launcher while a job is running

- **WHEN** an attempt is running and an approved launcher change takes effect for its host class
- **THEN** the attempt finishes under its original launcher, new attempts use the new one and runtime, profile and lease records are unchanged

#### Scenario: Roll back with an uncertain attempt

- **WHEN** a binding returns to its earlier launcher or runtime while an attempt under the replacement has an uncertain outcome
- **THEN** only new attempts use the restored binding, the uncertain attempt stays held and its evidence remains available

#### Scenario: A canary fails

- **WHEN** the canary of a launcher or runtime change fails or has an uncertain outcome
- **THEN** new launches stay frozen until a later canary passes or the earlier binding is restored and its own canary passes

#### Scenario: Freeze during live work

- **WHEN** an operator freezes launches while attempts are running
- **THEN** no new attempt launches except the canary of an approved change, and results, cancellations and health reports are still accepted

#### Scenario: Compare every combination

- **WHEN** the same synthetic workload and fault schedule run against each launcher and runtime pair in separate test environments
- **THEN** every pair preserves the expected public outcomes, refusal reasons, evidence requirements and start counts
