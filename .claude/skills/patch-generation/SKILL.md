---
name: patch-generation
description: Write a minimal root-cause fix for a dynamically confirmed Linux kernel vulnerability against current mainline, and bring it to a state a maintainer and the Sashiko review bot will not bounce - threat-model classification, kernel changelog and mail format, checkpatch, builds, reproducer and functional regression, variant analysis, and an independent pre-send review. Also use to revise a patch after reviewer or Sashiko feedback (v2, v3, ...). Discovery, validation, and the actual sending are separate; the user sends.
---

# Patch Generation

Produce one reviewable patch per root cause, based on current mainline.
Restore the violated invariant; do not just silence one reproducer. Meet
functional, performance, compatibility, and concurrency requirements, and
the subsystem's own conventions.

A patch that works is not yet a patch that survives review. Earlier patches
from this workflow came back from maintainers and from the Sashiko review
bot for the reasons listed in `references/review-lessons.md`. Read that
file before designing, and `references/upstream-rules.md` before writing
the changelog. Both are short.

## Scope and entry gate

- Read root `AGENTS.md`, the candidate record, `validation.md`, the
  reproducer, and the original logs.
- Required inputs: exact vulnerable revision and config, `DYNAMIC_CONFIRMED`
  evidence, the minimal reproducer, and the violated invariant. If any are
  missing, return `RETURN_TO_ANALYSIS`.
- Check inherited evidence instead of trusting its summary. Re-hash the
  logs, read the sanitizer report yourself, and confirm that it matches the
  candidate's first invalid operation, as `validation.md` claims. On a
  mismatch, return `RETURN_TO_ANALYSIS`.
- Editing, static checks, and builds may run on the host. Reproducers and
  regression workloads run only in task-owned VMs.
- **Do not edit the shared source tree in place.** Work in a separate
  mainline tree (section 1) with its own profile and `KOBJ`. Do not push
  anywhere. Git commits wait for the user's approval (`AGENTS.md`), also in
  work trees; without it, build mail files from `git diff`.
- Write artifacts to `agent/<research-name>/patch/<candidate-id>/` and the
  send-ready mail files to `agent/<research-name>/upstream/send-v<N>/`. The
  agent never sends mail, opens PRs, or contacts maintainers. Preparing
  the files is the whole job; the user sends them.
- Never add `Signed-off-by:`. Only the human submitter can certify the DCO.
- Subagents, when used: in kernelCTF research `model: "opus"` (Opus 5.6),
  `effort: "medium"`; otherwise `model: "opus"` with no effort set. A model or
  effort the user names for the request wins. Record the model ID and effort
  used; on a model error retry once with the same settings, then do the work
  yourself rather than switching models.

## 1. Mainline base

**The patch is written, built, and tested against current mainline.** The
kernelCTF target trees (hardened, LTS) are where the bug was confirmed; a
patch for them is a backport derived from the mainline patch, never the
other way round.

1. Get the current tip of `torvalds/linux` `master` into
   `kernels/mainline-<task>/source` (update an existing mainline tree
   instead of cloning again). Record the full commit ID and
   `git describe`. A report that says "latest mainline" without a commit
   ID is not processed. A shallow clone is fine; fetch the commits you
   name in `Fixes:` (or deepen the clone) so that they can be verified.
2. Read, in that tree: `Documentation/process/submitting-patches.rst`,
   `security-bugs.rst`, `threat-model.rst`, `coding-assistants.rst`,
   `generated-content.rst`, `stable-kernel-rules.rst`, and the subsystem's
   handbook if `maintainer-handbooks.rst` lists one (tip, netdev, KVM x86,
   ...). Read them whole, not by keyword. They change between releases;
   where they differ from `references/upstream-rules.md`, the tree wins.
   Note such differences in `patch-analysis.md`.
3. Search mainline, the subsystem tree (`T:` in `MAINTAINERS`), linux-next
   where reachable, stable, and lore for an existing or pending fix,
   duplicates with the same root cause, and related refactors.
4. Confirm that the entry path and the invariant violation exist in
   mainline, and that the reproducer triggers there (step 1 of section 7).
   Code that merely looks unchanged is not enough.
5. If mainline is already fixed correctly, record `ALREADY_FIXED` with the
   commit and its scope and write no new patch. If a maintained stable
   tree still lacks that fix, prepare a backport of the mainline commit
   (`commit <sha> upstream.` as the first changelog line) and say how it
   differs.
6. Check that the mainline patch also applies to the subsystem tree. A
   conflict there does not change the base; report it to the user.

Backports to the target trees are separate files (`backport-<tree>.patch`),
tested in their own runs, with their differences from the mainline patch
listed. Do not send a backport before the mainline patch is merged.

## 2. Classify against the threat model

Decide what the defect is before writing a word of changelog. Use
`threat-model.rst` and the digest in `references/upstream-rules.md`:

- **Vulnerability**: crosses a boundary the kernel guarantees by default,
  on a correctly configured production system, in an actively maintained
  version.
- **Weakness**: needs another violation first, or only defeats a hardening
  measure (ASLR bypass, kernel pointer or padding leak, missing check with
  no immediate consequence).
- **Regular bug**: needs a privilege that already allows the action,
  non-default permissions, a debug-only or staging feature, a crafted
  filesystem image, a non-conforming device, physical access, or lab
  conditions.

Record in `patch-analysis.md` the class, the capability the attacker needs
(in which namespace), the configs and sysctls it depends on, and the
affected maintained version range. The class decides the wording of the
changelog (section 5) and the route: bugs found with AI assistance are
treated as public and go to the public lists with the maintainers, not to
`security@kernel.org`; the reproducer is not posted, only offered. The
route is a recommendation for the user, recorded in `patch-review.md`.

Weaknesses and regular bugs still get fixed. They get a changelog that says
what they are and no more.

## 3. Design

Write `patch-analysis.md` first:

```text
Candidate-ID / Target-ID:
Mainline base: <full commit ID, git describe>; confirmed-on revision and config:
Threat-model class, required capability, conditions, affected versions:
Root cause and violated invariant:
First invalid operation:
Where the bad value or state is produced; every consumer of it:
All known entry / cleanup / concurrent paths:
Required functional behavior:
Values and callers the new check must keep working (per arch, per config):
Constraints: locking, allocation context (GFP, atomic), ABI, hot paths, stable backportability
Local idioms and helpers to reuse:
Alternatives considered and why rejected:
Chosen change, and how it splits into patches:
Introducing commit: <from git blame / log -S; verified or UNKNOWN>
```

Read the surrounding subsystem: its success and error paths, lock rules,
refcount conventions, helpers, style, and existing selftests. Principles:

- **Fix where the bad value or state is produced, not at the consumer
  that happened to crash.** List the producers and the consumers. A fix
  at one consumer needs a reason why the producer cannot be fixed; the
  maintainer will ask for it.
- Validate attacker input or state at the earliest boundary that allows the
  defect.
- Restore lifetime, ownership, locking, and length invariants symmetrically
  on all paths, including **every branch of each function you change**
  (compat, guest, error, and `#ifdef` branches next to the one the
  reproducer takes).
- Compare a value only with limits from its own domain: guest against
  guest, user against user, per-arch against that arch's helper. Before
  adding a range check, list the legitimate values outside the range (gate
  and vsyscall pages, kuser helpers, compat tasks, other architectures).
- Leave callers that are not affected exactly as they were: the same reads
  in the same order, the same fast path, the same result. If a change in
  their behavior is unavoidable, it is part of the design and goes into
  the changelog.
- Avoid new abstractions, broad refactors, ABI changes, and hot-path cost.
  A known weakness of AI-written patches is adding unnecessary code. Delete
  code the fix makes dead (retry labels, unused variables); do not add
  defensive checks that cannot trigger.
- Do not paper over memory-safety bugs with `WARN`, by disabling the
  feature, or by blocking the reproducer's specific pattern.
- Keep error codes, cleanup order, lock order, GFP flags, and context
  constraints intact.

**One logical change per patch.** A second defect met on the way (a hang
behind the leak, a bad check next to the fixed one) is its own patch, in a
series if the patches depend on each other. The kernel must build and work
after each patch of the series; do not let patch 2 repair what patch 1
breaks.

## 4. Write the patch

Create the smallest diff that fixes one root cause. Then self-review:

- Does the invariant hold on every success, error, cancel, release, retry,
  and async path that changed?
- Are there new problems with lock scope, race windows, reference
  grab/drop, integer conversions, or usercopy bounds? Check the locks the
  callers hold two or three levels up, and RCU.
- Is every return value of a new allocation, lock, or lookup call checked?
- Do all callers handle any new return value or state?
- Are `#ifdef` branches, stubs, compat paths, and arch variants consistent?
- Does each used facility have its `#include`? Do comments say why, in the
  style of the file, without telling the history of the bug?

Run `scripts/checkpatch.pl --strict` on the mail file, `git diff --check`,
and the build with `W=1` for the touched files; the patch must add no
warning. Build every architecture whose helpers or `#ifdef` branches the
diff touches, and the affected `CONFIG` options both on and off. Run sparse
(`C=1`) or smatch if available. Be able to justify each checkpatch message
that remains. Never record a check you did not run as passed.

## 5. Changelog and mail files

Follow `references/upstream-rules.md`. In short:

- Subject: `<prefix>: <summary>`, prefix and capitalisation as in
  `git log --oneline -- <file>`, at most about 70 characters, says what
  changes and why.
- Body, in this order: what is wrong now, what a user can observe and
  under which conditions, what the patch changes. Imperative mood ("Return
  0 for ...", not "This patch returns"). Plain ASCII text wrapped at 75
  columns, no Markdown. Only verified facts; no speculated consequences
  and no severity or CVE claims.
- **Length in proportion to the diff.** A ten-line fix gets two or three
  short paragraphs. The investigation, the list of things that are not
  affected, and test logs do not belong in the changelog.
- **Every sentence must be checkable against the diff**, and every
  behavior change in the diff must appear in the text. Sashiko compares
  the two and reports contradictions and undisclosed changes.
- `Fixes: <12-char sha> ("subject")` on one line, generated with
  `git log -1 --abbrev=12 --pretty='Fixes: %h ("%s")' <sha>`, only when the
  introducing commit is verified with blame or log. A fix for a bug found
  with AI is expected to carry one; if the commit cannot be determined,
  say so below `---` and record `UNKNOWN`.
- `Cc: stable@vger.kernel.org` in the tag block when the bug is in a
  released kernel. No `Reported-by:` when the author found the bug. Do not
  invent CVE IDs, reporters, review tags, or links; `Link:` and `Closes:`
  need a public URL that you opened.
- Disclose the AI assistance the way the base tree's
  `coding-assistants.rst` and `generated-content.rst` ask: an
  `Assisted-by:` tag if that tree documents one and its checkpatch accepts
  it, otherwise a sentence in the changelog. Leave `Signed-off-by:` to the
  user.
- Below `---`: changes per version with links to earlier versions, tested
  kernels and what was not tested, "a reproducer is available on request",
  and `base-commit: <mainline commit ID>`. Nothing above the commit
  message: no greeting, no report, no scissors line.
- A series of two or more patches gets a cover letter: the problem in a few
  lines, what each patch does, order and dependencies, version history,
  `base-commit:`.

Save `commit-message.txt` and `fix.patch` (`git format-patch` layout) in the
patch directory, and one mail file per patch in `upstream/send-v<N>/`.
Each mail file must apply with plain `git am` to the recorded base and
leave exactly the intended commit message.

Recipients go to `upstream/send-v<N>/SEND-NOTES.txt`, not into the mail
files: `To`/`Cc` for the patch from `scripts/get_maintainer.pl <mail>`
(maintainers and lists), the maintainers-only list for anything private
from `get_maintainer.pl --no-l --no-r --pattern-depth 1 <file>`, the
recommended route from section 2, and a reminder to check the mail client
setup (`email-clients.rst`). Do not send anything.

## 6. Variants and completeness

Search beyond the reproduced path for code that shares the same invariant:

- Other users of the same helper, structure, state machine, or alloc/free
  pattern
- Other producers of the same value, and other consumers that the fix
  does not cover
- Error, cancel, timeout, teardown, duplicate-request, and cross-thread paths
- Other length, type, and flag combinations; compat syscalls; arch and
  config variants
- Alternate entry points that skip the check, or TOCTOU changes after it

Classify each item in `variants.md` as `FIXED_BY_PATCH`, `NOT_AFFECTED`,
`SEPARATE_CANDIDATE`, or `UNRESOLVED`, with source evidence.

**One patch, one bug.** If one patch closes several candidates, they are one
root cause; merge their records. If a variant needs its own independent
fix, hand it back as a new candidate instead of inflating this patch.

For a high-risk completeness question, re-review it from the original code
rather than from your chosen fix, so you are not anchored on it.

## 7. Build and regression

Write `test-plan.md` before running anything.

1. Confirm that the original reproducer reproduces on the exact unpatched
   mainline base, and on the target tree it was found on.
2. Confirm that each mail file applies cleanly to a pristine base, in
   series order.
3. Build the target config and the sanitizer config. Confirm the changed
   files are actually compiled. For a series, build after each patch.
4. Run the same reproducer, with the same privileges, inputs, and attempt
   count, in a fresh task-owned VM on the patched mainline kernel. The
   defect must be gone.
5. Check functional regression: normal and boundary inputs, error and
   cancel paths, the legitimate values listed in the design, callers the
   patch must not change, and relevant `tools/testing/selftests` targets
   or LTP.
6. Check for new sanitizer, lockdep, refcount, leak, or timeout reports.
   If the patch touches locking, RCU, or sleeping context, run with
   `PROVE_LOCKING`, `PROVE_RCU`, and `DEBUG_ATOMIC_SLEEP`.
7. For a series, run a control kernel with only the earlier patches where
   that shows that each patch is needed and none breaks the kernel alone.

"No crash" is not enough. Show, through source and runtime evidence (a
progress marker, ftrace, or a new error code), that the patched path ran
and handled the case. Without infrastructure, the status is
`PATCH_UNVALIDATED`; do not infer results. State below `---` what could not
be built or tested; an untested fix must not look tested.

## 8. Pre-send review

Review the mail files the way the list will, before the user sends them.
The author of a patch reads what the patch was meant to do; this step needs
a reader who has only the mail.

1. Mechanical checks from `references/upstream-rules.md` ("Mail file
   checks") on every mail file.
2. Independent review with the protocol in `references/review-lessons.md`:
   a reviewer that did not write the patch gets the mail files and the base
   tree, not `patch-analysis.md`, and reviews by Sashiko's stages. Use a
   fresh subagent for this; if none can run, do it yourself from a fresh
   read of the mail and say so in the record.
3. Give every finding one of three outcomes in `pre-send-review.md`:
   fixed (and the affected tests re-run), rebutted with source evidence,
   or disclosed in the changelog. No finding stays open.
4. If the code changed, repeat from section 4. Stop after a round that
   finds no defect in the code.

If the user has a local reviewer set up (Sashiko, review-prompts), run it
as well. Do not install one unasked.

## 9. Review rounds (v2 and later)

When a maintainer or Sashiko answers a sent version:

1. Record each comment in `review-log.md`: who, on which version, the
   quoted point, and your verdict. Answer every comment; none is skipped.
2. Verify before you change anything. A bot finding is a hypothesis: read
   the code it names and reproduce the effect at runtime where that is
   possible. A maintainer's request to move or split a fix is a design
   decision; follow it unless it is wrong on facts, and then say why with
   evidence.
3. **A change made for a review comment is a new patch.** Take it through
   sections 3 to 8 again in full. The fix for the previous finding is
   where the next finding comes from.
4. Write the new version as a complete, self-contained series: full
   changelogs, `[PATCH v<N>]`, changes per version below `---` naming who
   asked for each, links to the earlier versions, a new thread. Drop
   `Reviewed-by:`/`Tested-by:` tags from patches that changed
   substantially and say so. Add everyone who commented to the Cc list in
   `SEND-NOTES.txt`.
5. Draft the replies for the user as plain text, interleaved under the
   trimmed quote, short: what changed, or why not.
6. Add a line to `references/review-lessons.md` when the finding is of a
   kind that file does not list yet.

## Verdicts and artifacts

| Status | Criteria |
|---|---|
| `PATCH_SEND_READY` | `PATCH_VALIDATED` on the recorded mainline base; mail files pass the mechanical checks; pre-send review has no open finding |
| `PATCH_VALIDATED` | Minimal fix removes the root cause; passes build, reproducer regression, functional regression, and variant review |
| `PATCH_PARTIAL` | Some paths fixed; variants, configs, or regressions still open |
| `PATCH_UNVALIDATED` | Patch exists; required builds or dynamic checks are incomplete |
| `ALREADY_FIXED` | An existing upstream fix and its scope were verified |
| `RETURN_TO_ANALYSIS` | Not enough root-cause evidence to define a safe fix |
| `INFRA_BLOCKED` | Build or VM problems prevented validation |

`PATCH_SEND_READY` says the files are ready for the user to look at. It is
not approval to send, and it does not authorize submission or disclosure.

```text
patch/<candidate-id>/
  patch-analysis.md
  fix.patch                 mainline patch
  commit-message.txt
  backport-<tree>.patch     only where a target or stable tree needs one
  variants.md
  test-plan.md
  build/            commands, config, toolchain versions, logs, checkpatch output
  tests/<run-id>/   before/after reproducer, functional and boundary evidence
  pre-send-review.md        findings and their outcomes, per version
  review-log.md             comments received on sent versions
  patch-review.md   verdict, remaining risks, applicability, route, recipients
  SHA256SUMS
upstream/send-v<N>/
  <series>-v<N>-<k>-<slug>.patch   one mail file per patch, cover letter as 0
  SEND-NOTES.txt                   recipients, route, mail client reminder
```

Merge the results into `FINDINGS.md`. Hand them to `human-report` together
with failure logs and the unvalidated scope.

## Background

Reflects the patch stage of OpenAI's
[A thousand fewer paths to root](https://openai.com/index/a-thousand-fewer-paths-to-root/):
write one candidate patch per issue, group findings by the separate patch
each needs, and check for the weaknesses the post reports in early AI
patches (unnecessary code, performance cost, ignored kernel conventions,
missed variants). The submission rules come from the kernel's own process
documentation (`submitting-patches`, `security-bugs`, `threat-model`,
`coding-assistants`); the review protocol follows the stages of the
[Sashiko](https://github.com/sashiko-dev/sashiko) review bot. Every patch
still needs human and maintainer review.
