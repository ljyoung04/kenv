# Review lessons and the pre-send review

## What came back on earlier patches

Each line is a finding that a maintainer or the Sashiko bot raised on a
patch from this workflow. Check the new patch against every line. Add a
line when a new kind of finding comes back (section 9 of the skill).

| # | Finding | Source | What to do |
|---|---|---|---|
| 1 | Changelog far too long for a simple patch | maintainer, v1 | Two or three short paragraphs for a small diff. Investigation, exclusions, and test logs stay out or go below `---`. |
| 2 | Two issues in one patch | maintainer, v1 | A second defect (here: an endless loop behind the leak) is its own patch in the series. |
| 3 | Fixed at the wrong level: one consumer of a bad value patched, the value itself left as it was | maintainer, v1 | Find where the value is produced and fix it there. List the other consumers; they are the next question. |
| 4 | Sibling branch of the changed function left unchecked (the guest branch next to the host branch) | Sashiko, v2 | Walk every branch of every function the patch touches. The reproducer shows one of them. |
| 5 | Value compared with a limit from another domain (guest IP against the host `TASK_SIZE_MAX`): hid valid values and left the real problem | Sashiko, v3 | Name the domain of each side of a new comparison. Different domain: different check, usually a separate patch. |
| 6 | State read unconditionally that the old code read only after a cheap check | Sashiko, v3 | Keep the order of reads and the early exits for callers the fix does not concern. |
| 7 | New range check rejected legitimate values on other architectures (vsyscall page, ARM kuser helpers) | Sashiko, v3 | List legitimate values outside the range, per architecture, before writing the check; test one of them. |
| 8 | Dead code left behind (a retry that could no longer succeed) | Sashiko, v3 | Remove what the fix makes unreachable; explain in one sentence why it cannot trigger. |
| 9 | Text above the patch (greeting, report, scissors line) became part of the commit message | Sashiko, v1 | Standard layout only: commit message first, notes below `---`. |
| 10 | A fix made in answer to a review finding was itself wrong in the next round (4 led to 5) | Sashiko, v3 | Treat every review-driven change as a new patch: design, variants, tests, and pre-send review again. |
| 11 | Check added at one level of a multi-level structure (`pmd_bad()` only) where the same condition applies at every level | maintainer, v3 | When a check guards one step of a walk or loop, ask whether the other steps need it too; propose the general form first. |
| 12 | The maintainer's suggested diff was wrong in a detail (`pXd_bad()` in front of the leaf checks reports 0 for every huge page, because a leaf entry is "bad" on x86, arm64, riscv) | maintainer, v3 | Take the idea, then verify the suggested code like any other change: read the helpers per architecture and run a control kernel with the diff as written. Say what differs and why, with the numbers, in the reply and below `---`. |

Patterns behind them:

- The reproducer path was fixed and tested; the paths next to it were not
  read (3, 4, 7).
- The patch changed behavior for callers that had nothing to do with the
  bug (5, 6, 7).
- The mail said more than a reader needs, or something other than the diff
  does (1, 9).

## What Sashiko does

Sashiko reviews patches posted to the kernel lists and replies from
`sashiko-reviews@lists.linux.dev`. From its repository (read 2026-12-14):

- Baseline, first that applies: `base-commit:` trailer; version tag in the
  subject (`[PATCH 6.12.y]`); subsystem tree from `MAINTAINERS` `T:`;
  linux-next; mainline. A patch without `base-commit:` can be reviewed
  against a tree it was not written for.
- Stages: goal (design flaws, UAPI breakage); implementation (does the
  code match the commit message, undisclosed side effects, API contracts);
  execution flow (logic errors, unchecked returns, unhandled error paths,
  off-by-one); resources (leaks, use-after-free, double free, lifetime
  across queues, timers, workqueues); locking (deadlocks, RCU, thread
  safety); security (overflows, out-of-bounds, TOCTOU, uninitialized
  memory); performance (regressions, scaling, unbatched flushes);
  hardware (registers, DMA, barriers). A verification stage then confirms
  or dismisses each finding.
- It reports with evidence of at least one concrete path; for deadlocks,
  hangs, crashes, and corruption a structurally possible path is enough.
- It reports: contradictions between changelog and diff; undisclosed
  behavior changes; missing or broken `Signed-off-by:` and `Fixes:`;
  unchecked returns of allocation, init, lock, and resource calls in new
  code; performance trade-offs the author did not acknowledge; a
  regression in one patch of a series even if a later patch fixes it.
- It checks the locks held by callers two or three levels up.
- Grounds it accepts for dismissing a finding: the subsystem does the same
  elsewhere; the caller holds the lock; ownership was transferred or
  cleanup is asynchronous; the behavior is documented as intended; the
  trigger condition cannot occur.

Its findings are hypotheses, with a false-positive rate its authors put
below 20 percent. Verify each one; do not change code only to quiet it.

## Pre-send review protocol

Reviewer: one that did not write the patch. Give it:

- the mail files (cover letter and patches), exactly as they would be sent;
- the path of the mainline base tree at the recorded commit;
- the table above;
- nothing else: not `patch-analysis.md`, not the reproducer, not your
  reasoning. Whatever the mail does not explain, the list will ask.

One reviewer is enough for a fix inside one function. For a series, or a
fix that touches locking or object lifetime, use one reviewer per group of
stages (goal and implementation; execution flow, resources, and locking;
security, performance, and other architectures).

Ask the reviewer for:

1. Goal: is this the right level and the right place? What would the
   maintainer of this file propose instead? Is anything in the patch a
   second change?
2. Implementation: each sentence of the changelog checked against the
   diff, and each behavior change in the diff checked against the
   changelog. Which callers see a different result, order of reads, or
   cost?
3. Execution flow: every branch and early return of each changed function,
   including the ones the patch does not touch; return values of new
   calls; values at the edges of each new comparison.
4. Resources and locking: references, frees, RCU sections, and lock state
   on each new return path; locks held by callers two or three levels up.
5. Security: the same bad value through another producer or to another
   consumer; the domain of both sides of each comparison; TOCTOU after
   the check.
6. Other architectures and configs: `#ifdef` branches, stubs, 32-bit and
   compat, values that are legitimate elsewhere.
7. Format: the checks in `upstream-rules.md`, changelog length against
   diff size, tags.
8. The three questions a strict maintainer would ask after reading only
   this mail.

Each finding comes with severity, the code path that shows it
(`file:line`), and a concrete scenario. A concern without a path is listed
as a question, not as a defect.

Outcome of each finding, recorded in `pre-send-review.md`:

| Outcome | Requires |
|---|---|
| Fixed | code or text changed; affected checks and tests re-run; if the code changed, another review round |
| Rebutted | source evidence for one of the dismissal grounds above; if a reader of the mail would raise the same point, one sentence in the changelog answers it |
| Disclosed | a known limit stated in the changelog or below `---` (not tested, not covered, follow-up patch) |

Stop when a round finds no defect in the code. Text-only findings do not
need another round, only the mechanical checks again.
