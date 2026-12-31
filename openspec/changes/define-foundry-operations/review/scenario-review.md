# Scenario review

Status: record
Kind: governance
Date: 2026-12-29

This records the review of every scenario in [the Foundry operating
rules](../specs/foundry-operations/spec.md) against the [design](../design.md) and the
shared Foundry rules in openXfactory. The first pass covered 53 scenarios. The owner
approved every fix it led to on the same day, and the changed text was read again.

| Result | Scenarios |
| --- | --- |
| Holds as first written | 31 |
| Holds after a fix | 22 |
| New | 21 |
| Total | 74 |

The results apply to the text with this SHA-256:
`9723f3cc7238fbbf7d5fa28fdb39d37dfd30e278a2ebcad625bc4037163475ea`.

After a final read of all the drafts that day, the owner approved fixes 23 to 40. The
table below lists the ones that touch this draft. The changed text was read again.

On the evening of December 29 the owner [changed how a worker is
chosen](../design.md#the-later-choice-of-worker). On December 30 the owner decided that
[every agent runs inside openBot](../design.md#run-agents-inside-openbot) for now. Fixes 41,
42, 44 and 45 carry both into this draft. They have the same numbers as in the shared draft.
The owner agreed to the rules behind them on December 30, from a summary. The exact
wording is part of the decision to ratify. The scenarios that they add or change were
compared with the design again.

Later on December 30 the owner decided that a held job
[waits](../design.md#wait-before-another-attempt) before it runs again and that a finished job
never does. Fixes 46 and 47 carry that, and the two new scenarios were compared with the
design.

A fresh reader then compared all the drafts again and found ten more points. The owner approved
the fix for each on the same day. Fixes 49, 51, 52 and 58 touch this draft. The scenarios that
they add or change were compared with the design.

A second independent reader compared the drafts that day and found thirteen points. The owner
approved fixing all of them. Fixes 59, 62, 64, 65 and 66 touch this draft. The scenarios that
they change were compared with the design.

Later that day the owner chose a [tested adapter for each
agent](../design.md#connect-each-agent-through-an-adapter) in openBot. The rule that every agent
runs inside openBot binds this Foundry and not every Foundry. Fixes 67 and 68 carry both. The
three new scenarios were compared with the design. The exact wording is part of the decision to
ratify.

This is a review of the text. No test has run, and nothing here is ratified.

## Fixes

| Fix | What changed |
| --- | --- |
| 3 | Check a worker in only when the old work can no longer run |
| 5 | Mark permit items that do not apply, such as a key grant for a fixed command |
| 6 | Keep a worker that a reviewer decision or a crew has already named |
| 7 | Confirm a stop only on the proof that the shared rules accept |
| 8 | Give a diagnosis a class and an approver, and place node maintenance without isolation evidence |
| 9 | Reopen after a change only when a canary has passed |
| 10 | Count the ring's limit when capacity is reserved |
| 11 | Release capacity on proof from the host, even after the attempt was closed |
| 14 | Allow the escape tests while a node waits to regain level 1 |
| 17 | Say who the Foundry operator is |
| 18 | Limit a lost host journal to that host's permits |
| 20 | Correct small mismatches between the rules and the designs |
| 22 | Add scenarios for rules that had none |
| 24 | Have the approval service sign the approved work order, and put facts that exist only later in the permit |
| 28 | Let the approval of a rebuild job cover its recipe |
| 29 | Name omniGate's own repositories, its mode in every permit and the minimum list of tests |
| 30 | Follow the shared worker rules as well as the shared Foundry rules |
| 31 | Stop both nodes when the record cannot show which one holds the check-out |
| 32 | Compare a restored omniGate with the factory's check-outs |
| 33 | Close an attempt when a check fails before its permit |
| 34 | Wait for held capacity, too, before a node is emptied |
| 35 | Give each repair its own key and revoke it afterward |
| 36 | Give a blocked try one result, blocked and recorded |
| 38 | Give operators a way to cancel an attempt and to retire a lost host |
| 40 | Update lines that later answers had overtaken |
| 41 | Let the omniManager on the node choose the worker and the executor, and let omniGate check that choice |
| 42 | Allow several copies of one worker, each with its own number, binding and check-out |
| 44 | Name the Domain, Tenant and Subject Formen where all three act |
| 45 | Keep every agent inside openBot for now |
| 46 | Let a held job run again only when the first run can no longer be going |
| 47 | Never run a finished job again |
| 49 | Let the end of a lease shorten the wait only when the Enrollment Broker confirms it |
| 51 | Do not send a refused job back because its own worker copy is free again |
| 52 | Keep an attempt open after a refused check-out when its files could already be read |
| 58 | Say that only the Foundry uses the runtime contract |
| 59 | Accept a choice only while the attempt is open, so that a cancelled job leaves no worker copy signed out |
| 62 | Say that a lost or disputed copy blocks the whole worker while it has an agent ID from openAgent |
| 64 | Say what an installation, a job for a team and the safety limits are |
| 65 | Name one worker copy in the temporary host record, and correct wording that earlier changes left behind |
| 66 | Say when a worker copy is left for a job, how often a node may choose again and when a job waits |
| 67 | List the checks that every executor for agent work must pass, and let each Foundry approve its own list |
| 68 | Give each agent its own tested adapter, and make the adapter part of the configuration |

## Results

The test column names the task that will test the scenario.

### Shared rules come first

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| A rule here would allow more | [Risks / Trade-offs](../design.md#risks--trade-offs) | 3.2 | Holds |
| The shared rules change | [Risks / Trade-offs](../design.md#risks--trade-offs) | 4.2 | Holds |

### Placement and capacity belong to omniGate

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| Two claims compete for the last slot | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.2 | Holds after fix 10 and 41 |
| A launcher reports a different node | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.2 | Holds |
| Two jobs meet one worker copy | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.2 | New, from fix 42 |
| Clearing has already fixed the worker | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.2 | Holds after fix 6 and 42 |
| A reviewer has already been named | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.2 | New, from fix 6, reworded by fix 41 and 44 |

### An accepted choice takes one worker copy

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| Two attempts choose one worker copy | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.12 | New, from fix 42 |
| A node has used up its choices | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 2.13, 3.12 | New, from fix 41, reworded by fix 66 |
| A returned job does not go back and forth | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.12 | New, from fix 41 |
| A refused check-out frees its own copy | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.12 | New, from fix 51 |
| The factory refuses the check-out | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.12 | Holds after fix 41 and 52 |
| The factory does not answer | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.12 | Holds after fix 41 |
| A check fails after the check-out | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.12 | New, from fix 33, reworded by fix 41 and 52 |
| The report of an ended attempt is lost | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.12 | Holds after fix 3 and 42 |

### Scoped worker location and availability

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| Local IDs repeat or a worker copy moves | [Where a worker is](../design.md#where-a-worker-is) | 3.7 | Holds after fix 42 |
| Atlas has copies on two nodes | [Where a worker is](../design.md#where-a-worker-is) | 2.11, 3.11 | New, from fix 42 |
| Two nodes claim one worker copy | [Where a worker is](../design.md#where-a-worker-is) | 3.11 | Holds after fix 42 and 62 |
| Two running nodes present one check-out | [Where a worker is](../design.md#where-a-worker-is) | 3.11 | New, from fix 31, reworded by fix 42 |
| Two workers share a node | [Join enrollment and health before placing work](../design.md#2-join-enrollment-and-health-before-placing-work) | 2.5 | Holds after fix 10, 41 and 64 |
| Health and enrollment disagree | [Join enrollment and health before placing work](../design.md#2-join-enrollment-and-health-before-placing-work) | 2.5 | Holds after fix 42 |
| The signed copy ends while the node has contact | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 3.2 | Holds after fix 42 |
| A QA worker is online | [Join enrollment and health before placing work](../design.md#2-join-enrollment-and-health-before-placing-work) | 2.5 | Holds |

### Submission receipts, attempt numbers and held capacity

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| Submit response is lost | [Keep placement and attempts in omniGate](../design.md#1-keep-placement-and-attempts-in-omnigate) | 2.2 | Holds |
| The work of a held attempt has ended | [Join enrollment and health before placing work](../design.md#2-join-enrollment-and-health-before-placing-work) | 3.2 | Holds after fix 11 and 17 |
| A further attempt waits for a lost host | [Wait before another attempt](../design.md#wait-before-another-attempt) | 2.2, 3.9 | New, from fix 46 |
| omniGate restarts during a wait | [Wait before another attempt](../design.md#wait-before-another-attempt) | 3.9 | New, from fix 46 |
| A lease may have been renewed during the wait | [Wait before another attempt](../design.md#wait-before-another-attempt) | 2.2, 3.9 | New, from fix 49 |

### Stop requests and result checks

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| Cancellation races completion | [Join enrollment and health before placing work](../design.md#2-join-enrollment-and-health-before-placing-work) | 3.4 | Holds after fix 7 and 41 |
| A closed attempt presents a result | [Join enrollment and health before placing work](../design.md#2-join-enrollment-and-health-before-placing-work) | 3.4 | Holds after fix 11 and 42 |
| A launcher claims the work finished | [Join enrollment and health before placing work](../design.md#2-join-enrollment-and-health-before-placing-work) | 3.4 | Holds |

### Agent instances belong to one attempt

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| A runtime coordinates two agents | [One worker across three jobs](../design.md#one-worker-across-three-jobs) | 3.10 | Holds |
| One worker completes three different assignments | [One worker across three jobs](../design.md#one-worker-across-three-jobs) | 3.7 | Holds |

### Replaceable agent runtime

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| An agent has a sandbox of its own | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 2.3, 3.2 | New, from fix 45 |
| A standard or privileged tool asks for worker credentials | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 3.8 | Holds |
| The runtime changes for a worker profile | [Keep the runtime contract local to the node](../design.md#3-keep-the-runtime-contract-local-to-the-node), [Replace either part for new attempts only](../design.md#7-replace-either-part-for-new-attempts-only) | 3.3 | Holds |
| A runtime cannot enforce a required permission | [Keep the runtime contract local to the node](../design.md#3-keep-the-runtime-contract-local-to-the-node) | 2.3 | Holds |
| A runtime reaches outside its attempt | [Keep the runtime contract local to the node](../design.md#3-keep-the-runtime-contract-local-to-the-node) | 3.2 | Holds |
| An action executor runs without its product's server | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 3.2 | Holds |
| An action executor's source or license is unclear | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 2.4 | Holds |
| The action gate is unavailable or bypassed | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 2.4, 3.2 | Holds |
| An agent uses its own command tool | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 2.4, 3.2 | Holds |
| A plain sandbox was not tested | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 3.2 | Holds |
| A sandbox tries to reach its host | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 3.5 | Holds |
| A program tries to control the executor | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 2.4, 3.2 | Holds |
| The executor's protection cannot be confirmed | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 2.4, 3.2 | Holds |
| The agent runtime looks for another way out | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 3.2 | Holds after fix 36 |
| A command contains private text | [Run agents inside openBot](../design.md#run-agents-inside-openbot) | 3.6 | Holds |

### Each agent has a tested adapter

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| An agent version has not been tested | [Connect each agent through an adapter](../design.md#connect-each-agent-through-an-adapter) | 2.15, 3.2 | New, from fix 68 |
| An agent keeps a tool of its own | [Connect each agent through an adapter](../design.md#connect-each-agent-through-an-adapter) | 2.15, 3.2 | New, from fix 68 |
| An adapter for a second agent is added | [Connect each agent through an adapter](../design.md#connect-each-agent-through-an-adapter) | 2.15, 3.2 | New, from fix 68 |

### Spending balance within the cap

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| Spending reaches the cap | [Keep the spending balance and the costs](../design.md#4-keep-the-spending-balance-and-the-costs) | 3.6 | Holds after fix 20 |
| A later attempt inherits the remaining cap | [Keep the spending balance and the costs](../design.md#4-keep-the-spending-balance-and-the-costs) | 3.2 | Holds |

### Cost records outside the runtime

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| The runtime is replaced | [Keep the spending balance and the costs](../design.md#4-keep-the-spending-balance-and-the-costs) | 3.6 | Holds |

### New workloads use worker profiles

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| A test job has no agent | [Support any workload through profiles](../design.md#5-support-any-workload-through-profiles) | 2.9, 3.8 | Holds after fix 5 |

### Isolation rules and escape tests

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| A level 2 sandbox tries another account | [Prove isolation and reuse sandboxes](../design.md#8-prove-isolation-and-reuse-sandboxes) | 3.2 | New, from fix 22, reworded by fix 36 |
| A node's software changes | [Prove isolation and reuse sandboxes](../design.md#8-prove-isolation-and-reuse-sandboxes) | 3.2 | Holds |
| A sandbox setting changes | [Prove isolation and reuse sandboxes](../design.md#8-prove-isolation-and-reuse-sandboxes) | 3.2 | Holds |
| A security update waits too long | [Prove isolation and reuse sandboxes](../design.md#8-prove-isolation-and-reuse-sandboxes) | 3.2 | Holds after fix 14 |

### Sandbox records and snapshots

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| Several jobs build and use one sandbox | [Build and reuse a sandbox](../design.md#build-and-reuse-a-sandbox) | 3.5 | Holds |
| A recipe changes after approval | [Build and reuse a sandbox](../design.md#build-and-reuse-a-sandbox) | 2.7, 3.2 | New, from fix 28 |
| A snapshot is not fit for reuse | [Build and reuse a sandbox](../design.md#build-and-reuse-a-sandbox) | 3.2 | New, from fix 22 |
| A sandbox expires | [Build and reuse a sandbox](../design.md#build-and-reuse-a-sandbox) | 3.5 | Holds |

### Node repair steps

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| A diagnosis is requested on a busy node | [Prepare a node for repair and check it afterward](../design.md#9-prepare-a-node-for-repair-and-check-it-afterward) | 3.5 | Holds after fix 8 and 34 |
| An approved repair succeeds | [Prepare a node for repair and check it afterward](../design.md#9-prepare-a-node-for-repair-and-check-it-afterward) | 3.2 | Holds after fix 8 and 35 |
| Records stop or verification fails | [Prepare a node for repair and check it afterward](../design.md#9-prepare-a-node-for-repair-and-check-it-afterward) | 3.5 | Holds |

### Recovery from lost or restored records

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| omniGate returns to an earlier state | [Recover from a restored or lost record](../design.md#6-recover-from-a-restored-or-lost-record) | 3.9 | Holds |
| omniGate forgets a check-out | [Recover from a restored or lost record](../design.md#6-recover-from-a-restored-or-lost-record) | 3.9 | New, from fix 32, reworded by fix 42 |
| A host loses its journal | [Recover from a restored or lost record](../design.md#6-recover-from-a-restored-or-lost-record) | 3.9 | Holds after fix 18 |

### Controlled replacement and rollback

| Scenario | Design | Test | Result |
| --- | --- | --- | --- |
| Change the launcher while a job is running | [Replace either part for new attempts only](../design.md#7-replace-either-part-for-new-attempts-only) | 3.3 | Holds after fix 9 |
| Roll back with an uncertain attempt | [Replace either part for new attempts only](../design.md#7-replace-either-part-for-new-attempts-only) | 3.3 | Holds |
| A canary fails | [Replace either part for new attempts only](../design.md#7-replace-either-part-for-new-attempts-only) | 3.2 | New, from fix 9 |
| Freeze during live work | [Replace either part for new attempts only](../design.md#7-replace-either-part-for-new-attempts-only) | 3.2 | Holds after fix 9 |
| Compare every combination | [Replace either part for new attempts only](../design.md#7-replace-either-part-for-new-attempts-only) | 3.2 | Holds |
