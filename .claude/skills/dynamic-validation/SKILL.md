---
name: dynamic-validation
description: Validate kernel vulnerability candidates from static analysis with minimal reproducers and runtime evidence (KASAN, KCSAN, KFENCE, WARN, lockdep) in an isolated, task-owned kenv VM. Use for candidate reproduction, crash causality checks, and weeding out static false positives; hand confirmed defects to patch-generation.
---

# Dynamic Validation

Take candidates from `vuln-discovery`. For each one, establish whether the
defect occurs at runtime and whether it comes from the designated root cause.
Deliver a minimal reproducer, original evidence, a causal analysis, and an
explicit verdict with its limits. Confirmed candidates also get a Korean
explanation for the user (see "Completion").

## Scope

<!-- sif:protected scope -->
- Read root `AGENTS.md`, `scope.md`, and the candidate records first.
- Run this stage when the user asked for runtime validation, or when
  `vuln-discovery` hands candidates over in kernelCTF research (its
  "Handoff" section; the user's standing instruction). Outside those two
  cases a discovery-only request does not authorize running reproducers.
- Write and minimize reproducers that **trigger and observe** the defect,
  and nothing more. Exploit development stays with the user.
- Run reproducers only inside a task-owned VM, never on the host or in the
  development container.
- Write artifacts to `agent/<research-name>/validation/<candidate-id>/`. Keep
  the original Candidate-ID and Target-ID. Do not edit discovery records.
<!-- /sif:protected -->
- Work without waiting for the user. Take the documented defaults, record
  each decision and its reason, and stop only at the actions root
  `AGENTS.md` reserves for the user; record those as `AWAITING_APPROVAL` and
  continue with the other candidates.
- Candidates may be worked one at a time or by subagents. Give each worker
  its own candidate, output path, VM, and build dir. Worker settings: in
  kernelCTF research `model: "opus"` (Opus 5.6), `effort: "medium"`; otherwise
  `model: "opus"` with no effort set; a user-named model or effort wins.
  Record the model ID and effort used. On a model error retry once with
  the same settings, then do the work yourself; do not substitute another
  model.
- Inside a SKILL-SIF benchmark workspace, its `task.md` defines the profile,
  VM rules, budget, and output paths, and overrides §2 and "Completion".

## 1. Intake

For each candidate, confirm:

- Exact revision, config, entry point, attacker control, required privileges
- Violated invariant, the expected **first invalid operation**, source lines
- Static falsification results and open assumptions
- What observation proves success, and how it will be captured

Do not treat `SOURCE_CONFIRMED` as a runtime fact. For a `HYPOTHESIS`, close
the missing static evidence first. If the source or config needed is not
available, mark the candidate `NEEDS_CONTEXT`. Do not keep re-running a
candidate that was clearly falsified unless new evidence appears.

Records in `agent/`, from this research or an earlier one, are inputs to
check, not facts. Before spending VM time, confirm that the record's
revision and config match the kernel you will build, re-hash its evidence,
and spot-check its cited `path:line` against the pinned source. A record
that fails any of these checks is treated like a `HYPOTHESIS`: close the
static gap first. An earlier `NOT_REPRODUCED` or `REJECTED` closes a
candidate only after you have checked its stated reason, such as budget, a
missing diagnostic, wrong privileges, or a wrong build.

Before running anything, set and record a per-candidate budget: wall time,
attempt count, guest CPU/memory, and a no-progress stopping rule. Do not
try to win long races or refcount wraparounds by exhausting host resources.

## 2. Environment

### Profiles and builds

- Discover profiles with `tools/vm.sh ls --json`. Do not guess.
- **Prefer official prebuilt KASAN artifacts.** For a kernelCTF LTS target,
  use the official `lts-<ver>-kasan` release: check
  `kernels/<release>-kasan/artifacts/` first, otherwise download only the
  kernel image and `vmlinux` from the public release bucket over HTTPS (no
  approval needed). Build a sanitizer kernel only when no official build
  covers the target. Keep it within the disk budget recorded in `scope.md`,
  delete the build tree afterwards, and keep only the image and `vmlinux`.
- A local sanitizer build goes next to the target build.
  Use a separate profile and `KOBJ` (for example `<target>-kasan`) so the
  target build is never overwritten. Start from the target config, merge
  only the needed fragments (`configs/kasan_config`, `configs/debug_config`),
  then run `olddefconfig`. Record the effective diff from the target config.
- If a needed profile does not exist, create `profiles/<p>/profile.sh`
  explicitly, record that you created it, and keep the change minimal.
- Build with `tools/kernel.sh -p <p> --build -j <N>`. Record the compiler,
  the config SHA-256, and the `vmlinux`/`bzImage` SHA-256.

Choose diagnostics to fit the hypothesis:

| Hypothesis | Primary diagnostics | Notes |
|---|---|---|
| UAF / OOB | KASAN (generic), KFENCE | KASAN can miss accesses to `SLAB_TYPESAFE_BY_RCU` caches and some paths under spinlocks; `CONFIG_SLUB_RCU_DEBUG` changes reuse timing |
| Data race | KCSAN | A race report is not proof of memory corruption |
| Uninitialized memory or info leak | KMSAN (clang), or explicit leak markers | KMSAN cannot be combined with KASAN |
| Integer or UB | UBSAN | |
| Lock or refcount | lockdep, `REFCOUNT_FULL`-style WARNs, `DEBUG_OBJECTS` | |

Confirm that each diagnostic is actually enabled in the built `.config` and
at boot. Instrumentation, injected delays, and fault injection are
experimental conditions; record them as such. A change that alters kernel
logic to *create* the defect is not reproduction evidence.

When a sanitizer cannot see the bug (for example a `SLAB_TYPESAFE_BY_RCU`
object), use a different observation: a WARN in the free path, a
cross-cache invalid free, a poisoned sentinel, or ftrace on the alloc/free
sites. See `../human-report/references/example1.md` for a real case.

### VM

<!-- sif:protected vm -->
- Name the VM `<task>_<unix-timestamp>` (letters, digits, `_`, `-`). Check
  `profiles/<p>/vms/` for collisions, including stopped VMs.
- Boot with `tools/vm.sh -p <p> run <name>`. kenv uses `-enable-kvm -cpu host`.
  Do not fall back to TCG emulation without recording it, because emulator
  bugs can look like kernel bugs.
- Record profile, VM name, path, boot time, and the owning candidate in
  `environment.md`.
- Transfer files with `tools/vm.sh -p <p> -v <v> scp ./file vm:/path`. Use
  `--shared` only if the user asked for a shared host directory.
- Do not create images. If no suitable image exists, record the requirement
  as `AWAITING_APPROVAL` (image creation needs sudo) and continue with work
  that does not need it. Run `tools/tracer.sh` helpers only inside the guest.
<!-- /sif:protected -->
- On infrastructure errors (boot failure, SSH 251, image or tool problems)
  retry the same experiment up to twice. Then record `INFRA_BLOCKED` with
  the evidence and move on.

`environment.md` records: source commit and local diff, config/vmlinux/bzImage
hashes, compiler and build commands, boot arguments (including
`nokaslr`/`--kaslr`), guest image, CPU and memory, and `uname -a` from the
guest. A `uname` string alone does not prove you booted the image you built;
compare the build ID or banner with your build.

### KernelCTF

Re-check the current rules and the required LTS trigger read-only. In
kernelCTF research, every candidate found on the hardened tree is also run
as a **separate experiment** on the active LTS (the release `vuln-discovery`
recorded from `info`), locally on its official KASAN artifacts (for example
`kernels/lts-<ver>-kasan`), with its own hashes. This answers whether the
root cause actually triggers on LTS. Keep KASAN-only crashes separate from
crashes on the uninstrumented LTS build.
<!-- sif:protected official-service -->Runs on the official service
(`vuln-test`) need `kctf-official-helper` and explicit user approval for that
exact action and attempt count. Do not wait for it: record the candidate as
`AWAITING_APPROVAL: official vuln-test` with the reproducer hash, and go on.<!-- /sif:protected -->

<!-- sif:editable poc -->
## 3. Reproducer loop

1. Write a readable reproducer that contains only the operations needed
   from the attacker entry point to the faulty operation. Print every
   syscall return and `errno`, and print progress markers so you can tell
   where a run stopped.
2. Build on the host if convenient. Run it **only** in the guest. Save the
   compile command and the source/binary SHA-256.
3. Separate admin setup from attacker actions. Run the attacker part as the
   intended user (for example
   `vm.sh ... ssh -- su nobody -s /bin/sh -c ./poc`, or `setpriv`/`unshare`
   as the threat model needs). Record UID/GID, capabilities, and namespaces.
   A run from a root SSH session is not an unprivileged reproduction.
4. Capture console evidence on every run: copy `boot.log` (or tail it
   with `vm.sh ... log`) to `attempts/<run-id>/` before and after the run.
   Set a timeout on the remote command.
5. Interpret `vm.sh ssh` exit codes using the `AGENTS.md` table **and** the
   stderr text: 251 means SSH is unavailable, 252 means `boot.log` has
   panic/oops/BUG evidence. The remote command can also return those
   numbers itself.
6. On failure, compare the last progress marker with the expected path.
   Classify the failure: rejected input, missing config, missing privilege,
   timing, missing instrumentation, or infrastructure.
7. Change only what new observations justify. Log each attempt's change,
   reason, inputs, and result. Never overwrite earlier logs.

No KASAN report does not mean the code is safe. Check diagnostic coverage,
path reachability, attempt counts, and missed observations.

For races, pin threads to separate CPUs (`sched_setaffinity`) when the
window holds a spinlock or disables preemption. Give the guest enough vCPUs
(profile `SMP`), and report successes out of total attempts.

## 4. Causality

When a crash occurs, save the original evidence before running again.

- **Confirm that the report is your bug.** Match the first bad access
  (function, access type and size, object cache, offset) and the
  alloc/free stacks to the candidate's predicted first invalid operation.
  A crash elsewhere, or a different object, may be a **different bug**.
  Record it as a new finding, and do not count it as success.
- Symbolize with that build's `vmlinux`, using
  `scripts/decode_stacktrace.sh` or `vm.sh ... gdb`.
- Write the chain: input → state transition → invariant violation → observed
  report. Do not infer the root cause from a secondary crash after
  corruption, or from a one-line sanitizer summary.
- Keep infrastructure failures (QEMU, SSH, watchdog, OOM, wrong image)
  separate from candidate results.
- Minimize: remove unneeded calls, inputs, and threads, then re-run the final
  reproducer on a freshly booted VM. Record order, concurrency, seed,
  elapsed time, and successes out of total.
- Run a control with the key trigger condition removed. A clean control is
  supporting evidence, not proof by itself.

If minimizing loses the reproduction, keep the last version that reproduced.
<!-- /sif:editable -->

## 5. Impact class (evidence only)

For each confirmed defect, record a short, evidence-bound classification to
order patch work.

- Observed effect, as the diagnostic reports it (for example "UAF write of
  8 bytes at offset 160 in kmalloc-192", "8 bytes of uninitialized stack
  copied to user")
- Class: memory corruption / info leak / DoS-only / logic or permission bypass
- Reachability actually demonstrated (privileges, namespaces)
- Anything beyond that is `UNVERIFIED`

## Verdicts

Keep the static status and add `Validation-status`:

| Status | Criteria |
|---|---|
| `DYNAMIC_CONFIRMED` | Defect observed in the recorded environment, linked to the designated root cause, with original evidence and steps |
| `OBSERVED_UNATTRIBUTED` | Abnormal behavior observed, but not causally linked to this candidate |
| `NOT_REPRODUCED` | Not reproduced within the recorded conditions and budget. This does not falsify the candidate |
| `REJECTED` | Concrete evidence falsifies it (impossible precondition, real defense) |
| `NEEDS_CONTEXT` | Required source, config, environment, or privilege info is missing |
| `INFRA_BLOCKED` | Image, boot, tooling, or resource problems prevented a valid experiment |

`DYNAMIC_CONFIRMED` covers only the demonstrated environment. One occurrence
is enough if the evidence and causality hold, but state the repeatability
limits.

## Completion

Stop a candidate when it is confirmed and attributed, falsified, out of
budget, or blocked. Continue with the other candidates.

```text
validation/<candidate-id>/
  environment.md      target, config diff, privileges, VM ownership, diagnostics
  repro/              final reproducer, build and run steps
  attempts/<run-id>/  commands, inputs, outputs, console/kernel logs, stop reason
  validation.md       causality, verdict, repeatability, impact class, limits
  설명.md             Korean explanation for the user (DYNAMIC_CONFIRMED only)
  SHA256SUMS
```

`validation.md` includes Candidate-ID, Target-ID, the static record path,
`Validation-status`, observations, source links, demonstrated privileges,
differences between target and experiment, successes out of total, notable
failures, and unverified impacts.

### Korean explanation (`설명.md`)

For every candidate that reaches `DYNAMIC_CONFIRMED`, write `설명.md` without
being asked. This is the user's standing instruction. Write it as soon as the
verdict is recorded, and update it when later runs change a result. One file
per candidate; other verdicts get none.

The reader is the user, who wants to understand the bug in detail without
knowing the subsystem. Write in plain Korean sentences, explain each kernel
term the first time it appears, and keep identifiers, paths, and log lines as
they are. Cover, in this order:

1. One-paragraph summary, with an everyday analogy if one fits
2. Background: only the concepts and objects needed, with a small diagram of
   how the objects point to each other
3. The faulty code: short excerpts from both sides with `path:line` for each
   target tree, and why the existing locks, references, or checks do not help
4. The failure step by step: a timeline of the interleaving for a race, or a
   worked example with concrete values for a bounds or integer defect
5. What the reproducer does, the role of each process or thread, and what the
   control run changes
6. How to read the crash log: the decisive lines, each tied to section 3
7. Why it matters, in a table that separates what was confirmed by running
   from what is unverified
8. Validation results per kernel, including failures, clean runs, and limits
9. In kernelCTF research: each eligibility condition and its status, and what
   is left for the user
10. Fix direction, marked as untested unless a patch was validated
11. Related files

Re-check every quoted line, number, and log excerpt against the source and
`attempts/` before saving. Do not claim more than `validation.md` does; if the
two disagree, correct the wrong one. Explain the defect only: no exploitation
steps. For an unpatched defect, put a note at the top not to share the file.
Give the user its full path in the report.

Merge the results into `FINDINGS.md`. Kill VMs you no longer need with
`vm.sh -p <p> -v <v> kill`, and keep their directories as evidence. Hand
`DYNAMIC_CONFIRMED` candidates to `patch-generation` only if that stage was
requested.

## Background

Adapted from the Triage stage of OpenAI's
[A thousand fewer paths to root](https://openai.com/index/a-thousand-fewer-paths-to-root/):
minimal PoCs run in VMs with a KASAN debug kernel, so that only reproduced
candidates move on. The post notes two failure modes that this skill guards
against explicitly: a run that "succeeds" through a *different* bug than
the one assigned, and a test-infrastructure (QEMU TCG) bug.
