---
name: vuln-discovery
description: Statically audit a kernel source tree for vulnerability candidates in kenv. For kernelCTF it first checks the active targets with the server's read-only `info`, audits the hardened tree, then checks each candidate against the active LTS. Scout workers select code an unprivileged attacker can reach and map each subsystem's key objects (where they are allocated, published, used, and freed). Analyst workers then track object state across functions and files to find use-after-free caused by broken concurrency or lifetime management, and out-of-bounds access caused by unvalidated user values, and actively falsifies each hypothesis. Earlier agents' results in agent/ are re-verified, not trusted. Use for source audits, vulnerability discovery, static triage, and re-checking earlier audit verdicts; not for running PoCs, dynamic validation, or patching.
---

# Vulnerability Discovery

Narrow a large codebase in two passes: a broad scout pass and a deep analyst
pass. Deliver a small set of candidates with verifiable static evidence, and
keep the negative results.

1. **Scout pass**: select code an unprivileged
   attacker can reach. Then map the main objects of each selected
   subsystem: where they are allocated, published, used, released, and
   freed.
2. **Analyst pass**: starting from that map, work out how
   the attacker can drive each object's state. Look for objects freed while
   another path still uses them. Look for user-originated values used in
   index, size, or offset arithmetic without adequate validation. Track
   state across functions and files, and try to falsify every hypothesis.
3. **Re-verification**: re-derive verdicts from earlier
   work in `agent/`, and the important verdicts of this run, instead of
   inheriting them.

The goal is fewer, better candidates, not a large count. Scanner warnings,
suspicious-looking code, model explanations, and earlier agents' verdicts
are leads, not findings.

## Scope

<!-- sif:protected scope -->
- Follow root `AGENTS.md` (isolation, VM naming, artifact locations).
- **Static only.** Source reading, `git log`/`git blame`, `rg`, compiler
  diagnostics, static analyzers, and public documentation may run on the host.
- Do not build-and-run PoCs, fuzz, boot VMs, or write patches in this stage.
  Those belong to `dynamic-validation` and `patch-generation`.
- Read public rules, source, and patches read-only. Do not contact third
  parties, upload, submit, or disclose. The single exception is the
  read-only `tools/kctf.sh info` query of §0a.
- Write everything under `agent/<research-name>/`. You may read other
  research directories but never edit them.
<!-- /sif:protected -->
- Work without waiting for the user. Where this skill leaves a choice, take
  the documented default and record the decision and its reason in
  `FINDINGS.md`. Stop only at the actions root `AGENTS.md` reserves for the
  user (official-service tests, submission, exploit development, host
  changes); record those as `AWAITING_APPROVAL` and continue with the rest.

## Execution model

Scouting and object mapping are broad and search-heavy; analysis has to keep
many functions, files, locks, execution contexts, and object states in view
at once. Both run on the same model; the settings depend on the kind of task,
not on the pass.

| Task | Workers | Agent tool settings |
|---|---|---|
| kernelCTF research (finding bugs to submit) | every worker: scout, object map, analyst, re-verifier | `model: "opus"` (Opus 5.6, `claude-opus-5-6`), `effort: "medium"` |
| SKILL-SIF benchmark run | every worker the detector dispatches | `model: "opus"`, `effort: "medium"` (the run's `task.md` states it and wins over this table) |
| Any other audit | every worker | `model: "opus"`, effort not set |

The orchestrator (session model) keeps the scope record, prior-work intake,
gates, `targets.md`, and `FINDINGS.md`.

- This is the user's standing instruction for this skill. Dispatch the
  workers without asking again. Use another model or effort only when the
  user names one for the request.
- Always pass `model` and, where the table gives one, `effort` explicitly.
  Record the model ID and effort actually used in `Produced-by`. If the
  `opus` alias resolves to a version other than Opus 5.6, record that.
- If a worker fails on a model limit or error, retry it once with the same
  settings. If it fails again, do that pass yourself and record it. Do not
  substitute another model (no `sonnet`, `fable`, or `haiku`).
- Use `subagent_type: "general-purpose"`, because workers write their own
  file. Dispatch independent workers in one message, and wait for the whole
  pass before running its gate.
- Workers read their own instructions. Send them paths and IDs, not a
  paraphrase of the procedure:
  - scout and object map: `references/scout-object-map.md`
  - analyst and re-verifier: `references/analyst-lifetime-bounds.md`
- Give scouts non-overlapping directories, subsystems, or interfaces. Give
  each analyst exclusive ownership of specific Target-IDs.
- Hand analysts the target record and the verified object map. Do not hand
  them scout leads or earlier verdicts, so the analysis is not anchored on
  them.
- Workers write only their assigned file. Only the orchestrator writes
  `scope.md`, `targets.md`, and `FINDINGS.md`.
- Every record carries `Produced-by: <model, effort>`.
- If no subagent facility is available (another runtime, or dispatch is
  denied), run the passes yourself in order and record the model and effort
  actually used. Label any analysis done with a lower effort than the table
  gives. Later runs treat that label as a re-verification trigger.

Dispatch prompts. Paths are absolute so that workers need no inherited
context:

```text
Scout (model "opus", effort per the table)
  Follow Part A of /workspace/.claude/skills/vuln-discovery/references/scout-object-map.md.
  Research dir: /workspace/agent/<research-name>/ (read scope.md first).
  Owner-scope: <directories / interfaces>. Write only exploration/<scope-id>.md.
  Return: Target-IDs written, excluded and unreviewed areas, leads.

Object map (model "opus", effort per the table)
  Follow Part B of the same file for <T-ID> as recorded in targets.md.
  Research dir: /workspace/agent/<research-name>/. Write only objects/<T-ID>.md.
  Return: objects mapped, rows per kind, unresolved items, leads.

Analyst (model "opus", effort per the table)
  Follow /workspace/.claude/skills/vuln-discovery/references/analyst-lifetime-bounds.md for <T-ID>.
  Research dir: /workspace/agent/<research-name>/.
  Inputs: scope.md, the <T-ID> entry in targets.md, objects/<T-ID>.md.
  Write only analysis/<T-ID>.md.
  Return: Candidate-IDs with status and decisive question, inventory corrections, coverage gaps.

Re-verifier (model "opus", effort per the table)
  Follow the same analyst file as a re-verifier.
  Research dir: /workspace/agent/<research-name>/.
  Claim under test: <the verdict, and for REJECTED the guard it relies on, in one or two sentences>.
  Inputs: scope.md, <target code and entry>, <object map if one exists>.
  Earlier record: <path>. Open it only after writing your own verdict.
  Write only reverify/<original-id>.md.
```

## 0a. kernelCTF targets and order (kernelCTF research only)

Skip this section for SKILL-SIF runs and for audits that are not aimed at
kernelCTF; those never contact the official server.

1. **Active targets.** At the start of the session, run
   `tools/kctf.sh info` once. <!-- sif:protected info-approval -->This one
   read-only query is approved standing by the user; do not ask again. No
   other official-service action (`vuln-test`, submission) is covered: those
   still need explicit per-attempt approval through `kctf-official-helper`.
   Do not open a raw session with `tools/connect.sh`.<!-- /sif:protected -->
   If `info` fails, retry twice; then take the active releases from the
   public release bucket and mark the whole run `provisional`.
2. **Version check.** For the active hardened target and the active LTS,
   compare the local source tree under `kernels/` with the release's
   `COMMIT_INFO` (`https://storage.googleapis.com/kernelctf-build/releases/<release>/COMMIT_INFO`):
   version and commit must match. Record both in `scope.md`. If a tree is
   missing or does not match, fetch the matching source and artifacts from
   public locations (release bucket over HTTPS, public git) into a new
   `kernels/<release>/` and use that. Never delete or overwrite an existing
   tree. Audit the active target trees, not mainline.
3. **Order: hardened first, then LTS.** The scout and analyst passes audit
   the active hardened tree. For every candidate that leaves §4, check
   statically whether the same root cause exists in the active LTS tree: the
   code is present, the file is compiled in the LTS config, and the entry
   path exists. Record the result in `LTS-trigger` with `path:line` in the
   LTS tree. Whether it actually triggers on LTS is a runtime question for
   `dynamic-validation`.
4. A negative LTS result is an eligibility fact. It never changes the
   candidate's technical status (see §3 "Candidate record").

## 0. Scope record

Write `agent/<research-name>/scope.md` before auditing:

- Source tree path, which is the root that all `path:line` citations are
  relative to, and the exact revision (`git rev-parse HEAD`, or the release
  tag plus a local diff hash when it is not a git checkout)
- Exact config file and its SHA-256 (for example `configs/kernelctf.config`),
  and whether `KOBJ/.config` matches it after `olddefconfig`
- Audit scope and explicit exclusions
- Threat model: attacker start (UID/GID, capabilities, namespaces available),
  trust boundary, expected impact class, and the timing aids the attacker
  may use (for example whether userfaultfd or FUSE is available without
  privileges)
- Budget: time or target count, and the stopping condition
- Models used for each pass (see Execution model)
- `Prior work` table (§1)

Label assumptions that could change a verdict. If the revision cannot be
pinned, mark all results provisional.

### Config is ground truth

Decide reachability from the actual config, not from the source tree.
For each surface, confirm that the controlling `CONFIG_*` options are set in
the target `.config` and that the file is actually compiled (`obj-$(CONFIG_X)`
in the Makefile). Prefer a generated `compile_commands.json`
(`kernel.sh -p <p> --clang`) or the built object list when a build exists.

### KernelCTF eligibility (when the target is kernelCTF)

Check the current [rules](https://github.com/google/security-research/blob/master/kernelctf/rules.md)
read-only at the start. Rules change; never rely on memory or old configs.
Record the URL and lookup time in `scope.md`, then track separately:

| Field | Question |
|---|---|
| `Freshness` | No mainline fix, and no disallowed prior disclosure? |
| `Duplicate` | No existing submission or public report with the same root cause or fix? |
| `Target-build` | Code and attack surface compiled into the current target config? |
| `LTS-trigger` | Is the same root cause triggerable on the required LTS target? |
| `Attacker` | Reachable under the official starting privileges and disabled subsystems? |

Leave anything public information cannot resolve as `UNKNOWN`.
<!-- sif:protected official-service -->Apart from the read-only `info` query
of §0a, do not use the official service here; that requires
`kctf-official-helper` and explicit user approval.<!-- /sif:protected -->

## 1. Prior work in `agent/`

Earlier research in `agent/` was produced by other agents. It was often
done on a different revision, config, threat model, or model, and sometimes
with weaker reasoning than this skill requires. Treat its verdicts as
hypotheses. Its `REJECTED` results matter as much as its candidates: a
wrong rejection that is inherited unchecked hides a real bug from every
later run.

Before scouting, find earlier work on the same tree, subsystems, files, or
symbols. Run `rg -l` over `agent/` for paths and key symbols, then read each
hit's `FINDINGS.md`, `targets.md`, and records. Record each relevant item in
a `Prior work` table in `scope.md`:

| Item | Path @ SHA-256 | Its revision / config / threat model | Claimed verdict | Produced-by | Decision | Reason |
|---|---|---|---|---|---|---|

Decisions:

- `RE-VERIFY`: re-derive it as described below before it affects this run.
- `SPOT-CHECKED`: revision, config, and threat model match, hashes match,
  cited lines pass the citation check, and any rejection names a concrete
  guard. Use it to order work, and cite it as "inherited, spot-checked".
  Never promote it to `SOURCE_CONFIRMED` without re-deriving it.
- `LEAD-ONLY`: not checked. Use it as a pointer only. Any area it claims as
  audited counts as unreviewed in this run.
- `OUT-OF-SCOPE`: unrelated to this run.

The same rules apply to records written by earlier sessions of this
research.

### When to re-verify

Re-verify an item when any of these holds:

- The verdict decides something now: it would exclude a target, close a
  lead, or send a candidate to `dynamic-validation`.
- Its revision, config, or threat model differs from this run's, or is not
  recorded.
- Evidence is missing, a SHA-256 does not match, or a cited `path:line` does
  not match the pinned source (use the citation check in Gate B).
- The verdict rests on priors instead of mechanisms. Examples: "mature",
  "heavily reviewed", "byte-identical to <other tree>", "fuzzers would have
  found it", "unlikely", or "no concrete race found" without a free/use
  relation analysis.
- A lifetime or race verdict reasons one function at a time, with no
  release-side inventory or free/use relations. Likewise, a bounds verdict
  that lacks the value flow from source to sink.
- Program eligibility was folded into the technical verdict, for example
  `REJECTED` because the code is not in the LTS target. Split the two; the
  technical question is still open.
- A lifetime or concurrency verdict was produced below the analyst tier, or
  its producer is unknown.
- An earlier `NEEDS_CONTEXT` or "not fully falsified" item now has its
  missing input available.

Otherwise, mark the item `SPOT-CHECKED`, `LEAD-ONLY`, or `OUT-OF-SCOPE` and
record why. Re-verifying everything wastes the budget, and re-verifying
nothing inherits other agents' mistakes.

### How to re-verify

- Use a fresh re-verifier at the analyst tier. Give it the claim under test,
  the target, the threat model, and an object map if one exists. Do not give
  it the earlier reasoning. It derives its own verdict first, then reads the
  earlier record and explains every disagreement.
- For an inherited `REJECTED`, the re-verifier also tests the cited guard
  directly. Is the guard present at that location in this revision, and
  does it cover every path, including error paths, async paths, and
  alternate entries?
- The re-verifier writes `reverify/<original-id>.md` as a candidate record
  with `Provenance: inherited <path>@<sha256>` and
  `Reverification: SAME | CHANGED <old> → <new>`. Do not edit the other
  research directory.
- If you decide not to re-verify an item that matters, record
  `Reverification: NOT_DONE <reason>` and keep its area out of this run's
  audited coverage.

## 2. Scout pass

### 2a. Reachable surfaces

Scouts follow Part A of `references/scout-object-map.md`. They enumerate the
entry points in their scope, decide privilege and config gates from code,
rate **reachability** and **security relevance** separately, and write
target records to `exploration/<scope-id>.md`.

### Gate A: targets

Consolidate into `agent/<research-name>/targets.md`:

1. Merge surfaces that share an entry point, object lifetime, or root cause.
2. Drop or deprioritize surfaces unreachable under the threat model or config.
3. Split oversized units at call or lifetime boundaries; merge undersized
   units with the code needed to understand their invariants.
4. Record every include/exclude decision with evidence, so unaudited areas
   stay visible as coverage gaps.
5. Set the number of analyst targets from the budget. Analyst runs are the
   main cost.

Fill the analyst slots in this order, and record for each target which rule
placed it:

1. **Privilege tier first.** Rank by the fewest privileges the entry needs
   under the threat model (none; user namespace; a capability or a
   non-default sysctl; root). Fill slots from the lowest tier before taking
   any target from a higher one. Resolve an `unknown` gate when that is
   cheap; do not let it push a target below a tier it may belong to.
   An object's lifetime takes the tier of its least-privileged participant:
   keep its readers, its writers, and the code that frees it in one target
   instead of deferring the side that frees because its entry needs more.
2. **Within a tier, break ties by mechanism**, taken from the scout records
   (`Key objects`, `Boundary`, `Attacker-control`), not by how concrete a
   lead sounds:
   - objects that lockless or RCU readers, softirq, or async contexts reach,
     and that are freed on a refcount-to-zero, teardown, garbage-collection,
     or rollback path;
   - the lockless readers that walk a container whose writers (add, remove,
     error unwind) are already selected: take them in the same or the next
     target rather than deferring them as a separate data path;
   - multi-step operations whose failure or cancellation path is written by
     hand rather than shared with the normal release path;
   - length, offset, or index arithmetic driven by syscall arguments and
     carried across calls; parsers of attacker-supplied bytes; source
     comments that warn of negative, overflowing, or unchecked values.
3. **Not signals.** "Mature", "heavily fuzzed", or "looks correct on a first
   read" never rank a target up or down. A lead that exists only in code
   under an unset config option is not compiled ("Config is ground truth")
   and gets no slot.
4. **Sweep what is deferred.** Before §4, give every deferred target of the
   lowest tier that scouts rated high reachability and high relevance a
   short sweep, one worker per few targets: at each free of an object other
   contexts can reach, what separates its unpublish from the free; at each
   user-driven length, offset, or index, which check bounds it; at each
   hand-written undo path, whether it restores everything the operation
   changed; at each ops table or callback installed or registered, whether
   it fits every object and context it can be used with (analyst Step 5). Naming a check is not an answer until you have read the
   conditions under which it is skipped.
   The sweep is a required record, not an option for leftover budget.
   Reserve its workers when you set the number of analyst targets, and take
   an analyst slot away rather than drop the sweep. Write the table in
   `targets.md` when Gate A closes, one row per deferred target: `target |
   sites checked | answer with path:line | swept, promoted, or unreviewed`.
   The sweep also covers, from the next higher tier in scope, the targets
   scouts rated highest for relevance (at least one): tier orders the work,
   it does not remove it.
   A row with no answer promotes that target to a full analyst pass. §4 does
   not start while a row is empty; `unreviewed` needs the reason the sweep
   could not run, and "budget" alone is not one while an analyst target of
   the same tier is still unstarted.

Use scout leads only to order the work within these rules, and do not copy
them into `targets.md`.

### 2b. Object maps

For each selected target, an object-map worker follows Part B of the same
file and writes `objects/<target-id>.md`. The map contains:

- the main objects, their lifetime rules, and their containers
- every alloc, publish, get, put, unpublish, free, async, and error-unwind
  site, plus the use sites that matter for lifetime (Part B says which),
  each with `path:line`, execution context, and locks held
- user-controlled fields and their checks
- the concurrency surface and the attacker's operations on each object

### Gate B: verify each map

The analyst starts from the map's release side, so check the map before
handing it over:

1. Run the citation check. Every cited line must exist and show the cited
   symbol. Check all release-side rows, and at least five use rows from
   different entry points:

   ```bash
   KSRC=<source root from scope.md>; F=agent/<research-name>/objects/<T-ID>.md
   grep -oE '[A-Za-z0-9_./+-]+\.(c|h|S|rs):[0-9]+' "$F" | sort -u |
   while IFS=: read -r f l; do
     if [ -f "$KSRC/$f" ]; then printf '%s:%s: %s\n' "$f" "$l" "$(sed -n "${l}p" "$KSRC/$f")"
     else printf '%s:%s: MISSING (path must be relative to the source root)\n' "$f" "$l"; fi
   done
   ```

2. Re-run the map's recorded release-side searches. A hit that is neither
   in the tables nor explained means the map is incomplete.
3. Confirm that each object has every row kind filled, or explicitly marked
   `none found` or `unresolved`. Confirm that the tables contain facts, not
   verdicts.

Record `Map-status: VERIFIED` or `Map-status: INCOMPLETE <gaps>` for the
target in `targets.md`. Send an incomplete map back once with the specific
gaps, either to the same worker with SendMessage or to a new one. If it is
still incomplete, hand it to the analyst marked `INCOMPLETE` so the analyst
rebuilds those parts. Never pass on a map you have not checked.

## 3. Analyst pass

One analyst per target follows `references/analyst-lifetime-bounds.md`, with
the target record and the verified object map as inputs. In short:

1. Rebuild the release side from source, and report `Inventory corrections`.
2. Model what the attacker can do to each object. Write its state machine,
   and mark which transitions the attacker can trigger repeatedly, out of
   order, concurrently, or against an async context.
3. Lifetime and concurrency:
   - Justify every reachable use: reference, lock, RCU, owner pin, or
     teardown ordering.
   - Relate every free-side site to every use in a table.
   - Balance references across functions.
   - Write a concrete interleaving for each surviving candidate.
4. Untrusted values: follow each user-originated value to index, size, and
   offset sinks. Trace it across functions, files, and time, including
   stored fields that later entries read. Test every check against the real
   bound, and give a concrete passing value for each surviving candidate.
5. Verify API contracts in the pinned tree, falsify, and answer each
   hypothesis's decisive question before closing it.

Explain the normal behavior first. Most real kernel bugs live in teardown,
error, and concurrent paths. Use-after-free and out-of-bounds access are
the primary questions. Record other defect classes found along the way,
held to the same evidence bar.

### Required falsification

Answer each question for every hypothesis:

- Is the entry compiled and reachable in this revision and config?
- Does earlier validation, a length cap, a permission check, a reference
  grab, a lock, or serialization (RCU, `SLAB_TYPESAFE_BY_RCU`, a workqueue
  flush) block the path?
- Do the assumptions about error, release, and callback ordering hold on
  every relevant path?
- Can the attacker actually control the required values, timing, and state?
- Do compiler, language, or runtime guarantees remove the suspected behavior?
- Does the argument rely on an API contract (wait semantics, reference
  semantics, RCU rules)? Cite the definition in the pinned tree, not memory.
- Is it already fixed upstream or in a stable branch? Check `git log -S`/`-G`
  on the symbols, and mainline/stable history newer than the target.
- Does the outcome cross a security boundary, or is it a functional bug or a
  self-only failure?

**A rejection is a record, not a remark.** Naming a guard does not reject a
hypothesis. For a lifetime or race hypothesis, `Falsification` must state:

1. the guard (`path:line`), and the full condition under which it runs or is
   skipped, read at the check itself, including inline wrappers;
2. the value of that condition on the exact path that frees, and every write
   that changes it, including writes by the using path before its last
   access;
3. the order tried against it: the user passes its check first, the freeing
   side then runs to completion, the user continues. Cite the lock, wait, or
   reference that forbids this order. That a test is atomic, or that nothing
   clears a flag, does not forbid it;
4. for each role the object can have (owner or container, member, copy), what
   the objects that survive it still point to.

If one of these is missing the status stays `HYPOTHESIS`. This holds for
in-session work and for sweep rows marked safe as well.

Keep falsified hypotheses with the reason and the evidence location. If
missing code or config prevents a decision, use `NEEDS_CONTEXT`. Do not fill
the gap with guesses. "Mature code", "identical to another tree", and
"unlikely" are priors. They can order the work, but they cannot decide a
verdict.

### Candidate record

Write `agent/<research-name>/analysis/<target-id>.md`. Keep investigated
paths and negative results even when nothing survives.

```text
Candidate-ID: C-0001
Target-ID: T-0001
Status: HYPOTHESIS | SOURCE_CONFIRMED | REJECTED | NEEDS_CONTEXT
Revision/config: <exact tree, commit, config hash>
Produced-by: <model, effort>
Provenance: new | inherited <path>@<sha256>
Reverification: SAME | CHANGED <old> → <new> | NOT_DONE <reason> | n/a
Class: <manifestation via mechanism, e.g. UAF via close/ioctl race; OOB write via off-by-one index check>
Root cause: <one sentence>
Fix locus: <the statement(s) a minimal root-cause fix changes, path:line (§4 "Localise"); used for dedup>
Entry path: <symbol chain from attacker input to defect>
Attacker control: <values, objects, timing, constraints>
Preconditions: <privileges, namespaces, config, state>
Violated invariant: <expected invariant and how it breaks>
Mechanism: <lifetime/race: the interleaving; bounds/integer: the value flow and a concrete passing value>
First invalid operation: <function, path:line, read/write, object and field>
Source evidence: <path:line, symbols, branches>
Decisive question: <the fact that settles the verdict; answer; evidence>
Effect: <what the defect statically causes, e.g. UAF write of N bytes in kmalloc-192>
Impact hypothesis: <consequence needing runtime or human confirmation>
Falsification: <defenses checked, attempts, results>
Counterevidence/unknowns: <adverse evidence, unverified points>
Duplicate/fix check: <commands run, commits found>
Next validation: <minimal trigger idea, diagnostics needed (KASAN/KCSAN/...); do not execute>
KernelCTF-eligibility: ELIGIBLE_CANDIDATE | INELIGIBLE | UNKNOWN | NOT_APPLICABLE
Eligibility evidence: <rules URL/time, target and LTS inclusion, unknowns>
```

`SOURCE_CONFIRMED` means the call/data flow and the invariant violation were
read directly in current source under the listed preconditions. For a
lifetime or race defect, that includes the free/use relation and a
permitted interleaving. For a bounds or integer defect, it includes the
full value flow and a concrete passing value. When code hands an ops
table, callback, or private-data accessor to a context it was not written
for (a different kind of object or private-data type), the calling convention
and the object actually passed decide the mismatch; a missing callback body
is an unknown about impact, not a reason for `NEEDS_CONTEXT`. It does not
mean the bug reproduces or that impact is confirmed. This skill never assigns
`DYNAMIC_CONFIRMED`.

Keep the technical status separate from program eligibility. A valid defect
outside a program's scope stays `SOURCE_CONFIRMED` or `HYPOTHESIS` with
`KernelCTF-eligibility: INELIGIBLE`. It is never `REJECTED` for that reason.

## 4. Quality gate and dedup

**Close the analysis before ranking.** Write `closing.md` in the research
directory first. It applies whether workers or this session did the passes; a
target is not closed because its files were read. One line per item, each
with the path of the record that proves it, or `MISSING`:

- for each analysed target: relation table, value flows, and for every
  parser, state machine, or multi-pass builder in it the exit table (analyst
  Output item 5), with the row where input ends right after pending state was
  set. Another defect found in the same function does not replace the table;
- the sweep table, with every deferred target answered;
- every file or area in scope that was not read, and why. Recognising a
  defect, having enough findings for the report, or saving effort is not a
  reason.

Produce each `MISSING` record now, and read the unread areas scouts rated
high for reachability and relevance, then rank. Keep helper scripts and
temporary files inside the research directory, never in a shared one.

Before handing off, check that:

- Files, symbols, line numbers, config options, and call paths match the
  pinned revision. Run the Gate B citation check on every analysis and
  re-verification file.
- No step is missing between the root cause and the claimed effect. A
  lifetime candidate needs its relation row and a permitted interleaving,
  and a bounds candidate needs a value flow and a concrete passing value.
  Without them, the candidate stays `HYPOTHESIS`.
- Analysts' `Inventory corrections` are merged into the object maps. If the
  corrections show that a scout systematically missed something, such as a
  kind of release path or an ops table, re-check that scout's other maps
  for the same miss.
- **Localise to the fix locus, not the symptom.** Before ranking, set each
  candidate's `Fix locus` to the statements a minimal root-cause fix would
  change, and cite those when the location is reported:
  - When a consumer trusts state that pluggable implementers are meant to
    keep (an ops table's callbacks, a child or attached object), list every
    compiled implementer and check each against that contract before
    accepting or rejecting the hypothesis. If one implementer breaks it, the
    locus is that implementer, or the attach- or creation-time validation
    that should have refused it, not the consumer's check that only trusts
    it. That a second implementer can cause the same symptom does not move
    the locus to the consumer; it is a separate candidate.
  - When a shared helper is correct for one caller and wrong for another
    because of the flags, mode, or default it receives, the locus is the
    statement that chooses them on the faulty path (the caller's call site,
    or the helper's default), not the helper's body in general. First list
    every caller that passes the same flags on a path where the object stays
    alive: if there is more than one, fixing one call site leaves the others
    broken, so the next bullet applies and the locus is in the helper.
  - When an object is left pointing at a freed peer, finding one route to
    that state is not the end: table every inverse or teardown branch (each
    kind of member, each caller's flags) that unlinks the holder while it
    stays alive, and put the locus at the branch that leaves the pointer
    set, not at an entry check that would only avoid the state.
  - When an object is freed while something still links to it, list every
    link it has at the free and check that the step that retires it removes
    each one. If completing that step closes the invalid access for every
    path that leads there, the locus is the retiring step; the races or
    states that lead there are its triggers, or separate lower-ranked
    candidates. When a re-verification names such a common fix, change the
    `Fix locus` or record why not.
  - Report the narrowest range that holds the locus, within any line limit
    the task sets, and check it against the record's `Fix locus` and its
    re-verification before ranking.
- **Rank explicitly when there are more candidates than report slots.**
  Apply these keys in order. (1) Class: use-after-free, double free, type
  confusion, and out-of-bounds write; then out-of-bounds read; then NULL
  dereference; then logic, leak, and hang defects. A missing check takes the
  class of the worst invalid access it leads to. (2) Control: can the
  attacker bring about every precondition with calls the kernel accepts at
  the threat model's privilege? Any configuration, option, or combination of
  objects reached that way counts as yes, however rare it is in practice.
  Only what the attacker cannot cause counts as no, such as an injected
  allocation failure. Take the preconditions from the re-verification record
  and hold every candidate to the same standard. (3) Settled fix locus.
  (4) Evidence: a
  candidate whose whole path, invalid access included, was read in the
  pinned source comes before one whose effect rests on code that is absent
  or assumed. (5) Fewer attacker steps, only when the counts differ by two or
  more, counted the same way for all candidates. Whether the trigger is
  sequential or a race is not a key: an interleaving the source order permits
  counts as no extra step, and a race is never placed lower for being one.
  Status (`SOURCE_CONFIRMED`, `HYPOTHESIS`, `NEEDS_CONTEXT`) only
  breaks ties that remain after these.
  Trigger privilege orders targets in Gate A, not confirmed candidates here.
  A `NEEDS_CONTEXT` candidate with a settled locus is ranked like a
  `HYPOTHESIS`, never dropped silently. Write the ranking as a table in
  `FINDINGS.md` before the report, one row per candidate that was not
  rejected: `candidate | class | attacker can cause every precondition? | locus
  settled? | steps | status | rank`. The report takes its slots from the top of that table; a candidate
  placed below one that loses to it on an earlier column is misranked.
- **Candidates are deduplicated by fix, not by symptom.** Two entry points
  that a single patch would close are one root cause. One entry point that
  needs two independent patches is two candidates.
- Reachability, static confidence, potential impact, and validation cost are
  recorded separately.
- Severity wording does not go beyond the static evidence.

Every `SOURCE_CONFIRMED` candidate, any candidate that the analyst or the
orchestrator marks as disputed, and the `REJECTED` lifetime or race
hypotheses whose rejection rests on a flag, a skippable wait, or a cleanup
that comes later (the three most consequential, if there are more) gets an independent re-verification (see
"How to re-verify" in §1) before it leaves this stage. To the next stage, a
single analyst's conclusion is one more earlier agent's output.

Consolidate without rewriting. `FINDINGS.md` links each candidate record and
keeps its class, location, mechanism, and first invalid operation as the
record states them. Paraphrasing during consolidation is how findings get
lost or quietly changed.

## 5. Completion

A confirmed defect does not end the audit: finish the remaining targets and
the sweep, and record every further candidate even when a report has fewer
slots. Static discovery is complete when:

- All assigned scope is classified as audited, excluded, or unreviewed.
- Every selected target is analyzed or has a concrete stopping reason.
- Every candidate has a status, evidence, falsification results,
  preconditions, and a next validation step.
- Every prior-work item that affected this run has a recorded decision.

Update `agent/<research-name>/FINDINGS.md` with:

- Revision, config hash, threat model
- Models and efforts used for each pass
- Coverage: audited, excluded, and unreviewed areas, with the map status of
  each target
- Prioritized `SOURCE_CONFIRMED` and `HYPOTHESIS` candidates
- Important `REJECTED` results with the guard that rejects each, to prevent
  redundant re-exploration
- `NEEDS_CONTEXT` items and the inputs they need
- Prior-work decisions and re-verification outcomes
- Evidence paths and SHA-256 for the next stage

If nothing survives, do not write "no vulnerabilities." Write that no
candidate was confirmed within the audited scope, the threat model, and the
listed blind spots.

### Handoff (kernelCTF research)

In kernelCTF research, candidates that pass §4 (`SOURCE_CONFIRMED` after
re-verification) go on to `dynamic-validation` without waiting for the user.
Load that skill and continue; this hands-off chaining is the user's standing
instruction. Candidates already `DYNAMIC_CONFIRMED` in an earlier record are
not validated again. Outside kernelCTF research, hand off only when the user
asked for runtime validation.

## Background

The Scout → Analyst structure follows OpenAI's
[A thousand fewer paths to root](https://openai.com/index/a-thousand-fewer-paths-to-root/):
pick low-privilege-reachable targets first, audit each one deeply, and
count distinct bugs by the separate patch each needs.

The object map, the model tiers, and the relation and value-flow
requirements respond to failure modes measured in "How Effectively Do
Security Skills Guide Coding Agents in Vulnerability Detection in Linux
Kernel?" ([arXiv:2610.25705](https://arxiv.org/html/2610.25705v1)), a study of
security skills run against 100 Linux kernel CVEs:

- Agents found local bounds bugs (one index, length, or offset) several
  times more often than lifetime and synchronization bugs, which need
  relations across functions.
- The most frequent agent failure was relevant evidence that was never
  analyzed. Another common failure was a required state relation that was
  never built: a free and a timeout path were both found but never linked
  into a use-after-free.
- Results depended on the executing model. The lightweight model scored
  lowest and gained least from better procedures.
- The more effective skills kept a hypothesis open until a decisive check
  resolved it, verified relations against source, and kept the mechanism,
  class, and location in the final output.

The record formats, tiers, and gates are this repository's own choices.
