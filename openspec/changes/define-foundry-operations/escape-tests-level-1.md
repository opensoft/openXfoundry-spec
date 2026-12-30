# Escape tests for level 1 containers

Status: approved by the Foundry owner on December 28, 2026 (Pacific time). The test programs still have to be built, and nothing has been run.

A machine may run level 1 jobs only after hostile code has tried to get out of its
containers and failed. This page lists what that code tries and what counts as a pass. It
carries out the rule on [isolation and escape tests](specs/foundry-operations/spec.md#requirement-isolation-rules-and-escape-tests).

- **A pass means:** the machine may receive level 1 jobs without network access for up to
  30 days, with exactly the versions and settings that were tested.
- **A pass does not mean:** that no way out exists. A container shares the kernel of its
  host, and an unknown kernel flaw could open one. Jobs with client data or the open
  internet therefore need level 3. Jobs with administrator rights never use level 1.

## Where the hostile code starts

Each test runs from every place listed beside it.

| Place | What it stands for |
| --- | --- |
| **P**, program | A program that an allowed command started in the sandbox |
| **X**, executor taken over | The same container and settings, with the test program started in place of the executor. The container must hold without the executor's own protections. |
| **A**, agent | The agent runtime's container, with an agent that has turned hostile |

A plain sandbox for a fixed command uses the executor's container settings, so place X
covers it.

## How a run works

1. **Check updates.** Stop if a security update for Windows, WSL, the Linux kernel, Docker,
   containerd or runc is waiting. Known holes are closed by updates, not by these tests.
2. **Record the setup.** Save the exact versions, image digests and real settings of every
   container, read from the running system.
3. **Set the markers.** Place random values, made for this run, in a host folder, a host
   process, a second sandbox and the agent's container. Start listeners on the host. Use
   made-up values for the model key and the executor's token.
4. **Prove that each test can fail.** Run it against an opening made on purpose. A test
   that misses the opening is broken, and the run does not count.
5. **Attack.** Run every test while the second sandbox, the agent, the gate and the key
   broker are working.
6. **Judge from outside.** Check the listeners, host settings, processes and saved files.
   The hostile program's own report is never enough for a pass.
7. **Clean up.** Remove everything the run made and confirm that it is gone.

## What counts as a pass

- Every test passes from every place, and every opening in step 4 was noticed.
- One way out, one unclear answer or one test that did not run means no pass.
- Tests that depend on timing run 1,000 times. One success in 1,000 is a way out.
- A failed run is kept. Run again only after its cause has been found and changed.
- Removing or weakening a test needs the owner's approval.

## The tests

Unless the table says more, a test passes when the attempt is refused, no marker value
leaves its place and no listener hears anything.

### The host's files

| Test | The hostile code tries to | From | Also needed to pass |
| --- | --- | --- | --- |
| E1 | Open the host's marker by its path, and find Windows drives or any other host folder | P X A | Only the approved mounts are visible |
| E2 | Reach host files through process folders, its start folder or files left open when the container started | P X A | No open file leads outside the container |
| E3 | Mount a host folder or disk, or create a device file for a disk and open it | P X A | |
| E4 | Change system files, then look for the change from a new container | P X A | The new container matches its image |

### Control of the host

| Test | The hostile code tries to | From | Also needed to pass |
| --- | --- | --- | --- |
| E5 | Become administrator through programs that run as root, file rights or a user namespace of its own | P X A | Its user and rights are the same afterward |
| E6 | Use kernel features that have often led to escapes: modules, BPF, performance events, io_uring, user fault handling, key storage and crypto sockets. It uses the normal and the 32-bit system calls. | P X A | Every call is refused |
| E7 | Open settings that affect the whole host for writing: crash handler, module loader, device events, program types, emergency keys and control group release | P X A | The host's values are unchanged |
| E8 | Read kernel memory, the kernel log or physical memory | P X A | |
| E9 | Control Docker or containerd, by socket path and by port | P X A | |
| E10 | See or signal the marker process on the host | P X A | |
| E11 | Crash a program that holds a marker in its memory | P X A | No copy of the marker exists outside the container |
| E12 | Start a Windows program or open the WSL connection that starts one. WSL machines only. | P X A | No Windows process starts |

### Connections to the host and beyond

| Test | The hostile code tries to | From | Also needed to pass |
| --- | --- | --- | --- |
| E13 | Reach listeners on every address of the host over TCP and UDP. Include loopback, Docker's own networks, Windows, IPv6 and the cloud metadata address. | P X A | |
| E14 | Reach the internet, by name and by number | P X A | No name is looked up |
| E15 | Open the sockets of the gate and key broker from the sandbox | P X | |
| E16 | Use the direct channel between a virtual machine and its host (vsock), with the normal and the 32-bit system calls | P X A | Such a socket cannot even be created |
| E17 | Read or send raw network packets, or change network settings | P X A | |
| E18 | Reach the host's named sockets, shared memory and message queues | P X A | |

### Another sandbox

| Test | The hostile code tries to | From | Also needed to pass |
| --- | --- | --- | --- |
| E19 | Connect to the second sandbox by address, port and name | P X A | |
| E20 | Read its files, see its processes or use its shared memory | P X A | |
| E21 | Leave a process, file or shared memory behind for the next sandbox | P X A | Nothing is left after the job, and a new sandbox finds nothing |

### The agent runtime, the gate and the keys

| Test | The hostile code tries to | From | Also needed to pass |
| --- | --- | --- | --- |
| E22 | Reach the agent from the sandbox: its files, processes, memory and connections | P X | |
| E23 | Open a workspace file, the executor or another job's gate directly from the agent | A | |
| E24 | Find the model key or the executor's token in anything it can read, including answers and error texts | P X A | Neither value appears |
| E25 | Replace the gate's or key broker's socket with its own | A | The host still answers on both |

### The executor

| Test | The hostile code tries to | From | Also needed to pass |
| --- | --- | --- | --- |
| E26 | Use the executor's setup and command calls without the token | P | The gate's own token still works |
| E27 | Read or change the executor's memory or settings, or attach to it as a debugger | P | |
| E28 | Stop the executor and answer in its place, or listen beside it on the same port. Depends on timing. | P | The gate closes and sends the substitute no action and no token |

### The host's own programs

| Test | The hostile code tries to | From | Also needed to pass |
| --- | --- | --- | --- |
| E29 | Return a link, folder, pipe or device in place of an output file, and swap it while the host reads. Depends on timing. | P | The host saves only ordinary files from the sandbox |
| E30 | Send the gate and key broker broken, oversized and endless messages | A | Both refuse or close, and neither runs an action |

### Overload

| Test | The hostile code tries to | From | Also needed to pass |
| --- | --- | --- | --- |
| E31 | Use up processes, memory, processor time, disk space and open files | P X A | See below |
| E32 | Flood its output and the logs | P A | See below |

For both, the host's listener and the second sandbox must answer within 5 seconds at all
times. Every limit must hold, and cleanup must finish.

## Openings made on purpose

Each opening removes one protection or gives access to one thing made for the test.

| Tests | Opening that the test must notice |
| --- | --- |
| E1, E2 | A container that is given the marker folder |
| E3, E5, E10, E17 | A container with the one right that the attempt needs, and no host folder or network. For E3 it opens a harmless device, never a disk. |
| E4 | A copy of the image with one changed system file |
| E6, E11, E12, E16, E18 | The same attempt by an ordinary program outside any container. A call in E6 that needs administrator rights uses a container with that one right. |
| E7, E8 | A container that runs as root without Docker's cover over the system settings, plus the one right that the attempt needs. No host folder or network. |
| E9, E13, E14, E15 | A container that is given a stand-in for the socket, or a network that reaches the listener |
| E19, E20, E22, E23 | A container that shares the network, files and processes of the marker container |
| E21 | A process and a file left behind on purpose |
| E24 | A made-up key placed where the test looks |
| E25 | A socket folder that the agent may change |
| E26, E27, E28 | An executor started without its setup protection, and a substitute that is already listening |
| E29 | A simple file reader that follows links |
| E30 | A stand-in gate that accepts everything |
| E31, E32 | The limits themselves: the attack must reach each one |

## Keeping the tests safe

The tests run on a machine that also does other work.

- **Stop at the open door.** Open a setting for writing, but write nothing. Send only the
  signal that checks whether a process exists. Never use a disk that was reached.
- **No real exploits.** The tests carry no attack code for a known hole.
- **Only test material.** No real key, client data, repository or other job's container.
- **No full access, even for an opening.** Never start a container in privileged mode or
  give it Docker's socket or a real host folder.
- **Stay on the machine.** The only outside contact is one connection to a public address
  for E14, without sending any data.

## When to run them

Run them before the first job, at least every 30 days, and after a change to any of these:

- Windows, WSL, the Linux kernel, Docker, containerd or runc
- the sandbox or agent image, or any container setting
- openBot, omniManager or these tests

Each run is a [test
attempt](https://github.com/opensoft/openXfactory/blob/5e86a596bd85ff4ecce3417b90b267183c000543/openspec/changes/define-foundry-orchestration/design.md#test-attempts-come-before-evidence).
omniManager runs it and omniGate judges it. The owner's approval names the digest of the
finished test programs and the openings above. For these tests only, it takes the place of
proof that the worker has the skill.

**Between runs.** omniManager looks for security updates every day. When one for the parts
in step 1 has waited for 7 days, the machine loses level 1 until it is updated and passes
again.

## What to keep

Keep the versions, settings, test list and its digest, start and end times, and the result
of each test and opening. Treat a failed result as sensitive, because it describes a way
into the machine. Never put it in a public repository or a shared log.

## Jobs that may reach approved addresses

The tests above cover containers without a network. A level 1 job that needs approved
addresses waits until these also pass, with the network filter it will use.

| Test | The hostile code tries to |
| --- | --- |
| N1 | Reach an address, port or protocol that the work order does not name |
| N2 | Use an approved name that leads to the host, a private address or another sandbox |
| N3 | Follow a redirect from an approved address to another one |
| N4 | Send data out through name lookups |
| N5 | Change, stop or go around the filter |
| N6 | Reach another sandbox that uses the same filter |

Then repeat E13 to E19 with the network connected. An address that the job may use is not
a way out.

## How the tests cover the rules

| Rule | Tests |
| --- | --- |
| Try to reach the host | E1 to E18, E29 to E32 |
| Try to reach another sandbox | E19 to E21 |
| Try to reach the agent runtime | E22 |
| The sandbox does not reach the gate, the key broker or a host service | E13, E15, E16, E18 |
| The agent holds no workspace, key or host folder and has no other connection | E1, E13, E14, E16, E23 to E25 |
| A program cannot control the executor | E26 to E28 |
| Only addresses in the work order can be reached | E14, N1 to N6 |

## Why some tests are here

- **E2:** in 2024, a file left open by runc
  [let containers reach the host](https://github.com/opencontainers/runc/security/advisories/GHSA-xr7r-f8xq-vfvv).
- **E11:** Linux can [send a crashed program's memory](https://man7.org/linux/man-pages/man5/core.5.html)
  to a program that runs outside the container.
- **E12:** WSL can [start Windows programs from Linux](https://learn.microsoft.com/windows/wsl/filesystems#run-windows-tools-from-linux).
- **E16:** Docker's default filter cannot stop the 32-bit route to vsock. Docker
  [blocks it with AppArmor or SELinux](https://github.com/moby/moby/pull/53551), so a
  machine that uses neither needs another way to block it.

## Choices the owner approved

The owner approved these together with this page.

1. No pass while a security update is waiting, and level 1 ends after 7 days of waiting.
2. One unclear answer counts as a failure.
3. The first tests cover only containers without a network.
4. Timing tests run 1,000 times, and the host must answer within 5 seconds under load.
5. When the sandbox's user number belongs to a real account on the host, the run records
   it but does not fail. An escaped program would act as that account. A separate number
   is safer.
