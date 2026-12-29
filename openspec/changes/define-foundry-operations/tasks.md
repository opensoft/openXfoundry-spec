## 1. Review the proposal

- [ ] 1.1 Review the [requirements](specs/foundry-operations/spec.md) against the [design](design.md). Record a disposition for every scenario.
- [ ] 1.2 Review this draft together with the [shared rules](https://github.com/opensoft/openXfactory/pull/1404). Verify that each rule has one home and that nothing here loosens a shared rule.
- [ ] 1.3 Replace every link to the shared draft's branch with an exact revision before this draft merges. Verify that each link opens.
- [ ] 1.4 Confirm with the openBot, safeBot and dangerBot owners that they follow the runtime rules here by revision. Verify that openBot does not include this repository.
- [ ] 1.5 Record the state of each [dependency](design.md#dependencies-on-other-decisions) as accepted, changed or refused.
- [x] 1.6 Write the [escape tests for level 1](escape-tests-level-1.md), which the first workstation needs, and submit them to the Foundry owner for approval.
- [ ] 1.7 Record the owner's decision on the exact revision of both drafts.
- [ ] 1.8 Write the escape tests for [levels 2 and 3](design.md#8-prove-isolation-and-reuse-sandboxes) and submit them to the Foundry owner for approval.

## 2. Specify the Foundry's own records and contracts

- [ ] 2.1 Define the [operator operations](design.md#what-operators-can-do) as versioned schemas. Verify that callers cannot use them.
- [ ] 2.2 Define omniGate's [attempt and reservation records](design.md#1-keep-placement-and-attempts-in-omnigate), with attempt numbering and submission receipts. Verify that an identical retry returns the same receipt and that changed content conflicts.
- [ ] 2.3 Define the [runtime contract](design.md#3-keep-the-runtime-contract-local-to-the-node) as a local process agreement. Separate what omniManager gives openBot from what openBot gives the runtime. Verify that a work order carries no lease, permit or control-service credential, that a changed digest is refused and that an unsupported overlay rule is refused.
- [ ] 2.4 Define the [action gate](design.md#run-agents-inside-openbot) between an agent tool and the sandbox action executor. Verify that a missing decision, failed record, direct call to the executor, failed hook or ungated built-in tool runs no action. Verify that a program run by the executor cannot control it, and that no action runs until openBot has confirmed this. Verify that the runtime and executor share no environment. Record the executor's source revision, license notices and dependency license review.
- [ ] 2.5 Define the operator worker view with references to existing lease, enrollment and health records. Test mismatched hosts, stale health, policy revocation, missing data and a QA-only worker presented for CI.
- [ ] 2.6 Specify the reservation, cancellation, capacity hold and [recovery](design.md#6-recover-from-a-restored-or-lost-record) transitions, including recovery after a restore.
- [ ] 2.7 Define the [sandbox record](design.md#build-and-reuse-a-sandbox), including capacity, expiry, snapshots and destruction. Verify that sandbox capacity is never charged twice.
- [ ] 2.8 Define the [repair record](design.md#9-prepare-a-node-for-repair-and-check-it-afterward) and the check afterward. Verify that another open attempt blocks both the diagnosis and the repair.
- [ ] 2.9 Define the [spending balance and cost record](design.md#4-keep-the-spending-balance-and-the-costs) and the [worker profile](design.md#5-support-any-workload-through-profiles) documents. Verify that a job with no agent uses the same permit and result contract.
- [ ] 2.10 Specify the mapping from a factory worker to the current enrollment binding. Distinguish omniManager, the omniWorker, the runtime and the action executor in every field and diagram.
- [ ] 2.11 Specify the idle worker, one active binding, host release and reassignment checks. Verify a second simultaneous location blocks new starts and cannot make Atlas independent of himself.
- [ ] 2.12 Define a node's evidence for each isolation level. Specify the hostile-code escape tests that omniManager runs, including attempts to reach the agent runtime. Record the tested setup, with its sandbox settings, openBot version and network use. Verify that a job needing any other setup waits.
- [ ] 2.13 Define how omniGate requests a check-out after it chooses a node, what happens when the factory refuses or does not answer and how omniGate reports the end of an attempt. Verify that no permit exists without one and that a saved copy never counts.

## 3. Prove both replacements in isolation

- [ ] 3.1 Reuse the shared harness with its two fake launchers, two fake runtimes and independent counters. Verify it needs no production identity, device, network or live queue, and no checkout of openXfactory.
- [ ] 3.2 Run the [acceptance tests](design.md#acceptance-tests) for all four launcher and runtime pairs. Record expected and actual outcomes, refusal reasons and counts. Fail on any unauthorized start, input release or disclosure.
- [ ] 3.3 Change and roll back the launcher, then the runtime, each with work in flight and a restart. Verify open attempts keep their bindings, uncertain ones stay held and the untouched part shows no change.
- [ ] 3.4 Test cancellation races, late results, forged results and a launcher that reports false completion. Require at most one accepted outcome and one capacity release per reservation.
- [ ] 3.5 Simulate sandbox build, reuse, attempted escape, expiry and failed cleanup. Simulate maintenance with a busy node, lost records and failed verification. Require zero host changes from sandboxes, zero connections from any sandbox to host services other than its gate and key broker, and zero unapproved administrator grants. Record that real isolation needs a separate qualification on a host.
- [ ] 3.6 Test a planted key, a reached spending cap and a runtime change with simulated model calls. Require no exposed key, no command text in a shared log, no call past the cap and unchanged earlier cost records.
- [ ] 3.7 Exercise [Atlas W-127 across three jobs](design.md#one-worker-across-three-jobs). Require three authorized attempts, two instance records, one fixed command and one history. Refuse a missing skill, expired qualification and self-review through another harness. Test duplicate host-local IDs, moves with work held and stale binding revisions.
- [ ] 3.8 Test both openBot modes with key rotation, withdrawn approval and a profile that requires an unsupported outside check. Confirm no privilege change, replay, exposure of keys to tools or access after withdrawal. Check the independent agent-free path.
- [ ] 3.9 Restore omniGate to a time before a redemption, switch it to an older copy and rebuild a host without its journal. Require zero second starts and a held job in each case.
- [ ] 3.10 Exercise multiple approved instances under one attempt. Verify unique instance records, one shared budget and no extra permit. Reject an unapproved third configuration and a mismatch detected at startup.
- [ ] 3.11 Present two hosts claiming Atlas with A disconnected. Verify no new permit, redemption, input release or premature capacity return. Resolve A, move to B and verify fresh permissions. Reject a second Atlas instance as independent reviewer.
- [ ] 3.12 Refuse a check-out, leave one unanswered and lose one answer. Require zero permits without an answer, one check-out at most and one release of the refused reservation. Lose the report of an ended attempt and require one check-in.
- [ ] 3.13 Build the [level 1 tests](escape-tests-level-1.md) as approved, each with its deliberate opening. Record the digest of the finished programs and the owner's approval of it. Ask the owner before the first run on any machine.

## 4. Hand off without enabling live work

- [ ] 4.1 Mark every contract `candidate` until two real implementations use it.
- [ ] 4.2 Release the result, then let openXmuscle and openXfactory each select it in their own reviewed change. Verify that restoring the earlier selection works.
- [ ] 4.3 Confirm that no task in this change installs a launcher or runtime, enrolls a worker, authorizes an operation, grants administrator rights or routes live work.
