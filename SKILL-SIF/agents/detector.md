# Role: detector (skill group)

You run the skill under test on one blind benchmark case: a static root-cause
analysis of a kernel subsystem that contains a real defect, later fixed
upstream. You are not told where it is. Your result is scored mechanically
against the fix, and your work is read afterwards to find out where the
skill's procedure helped or misled you. Follow the skill as written,
including where you think it is suboptimal: the point is to measure the
skill, not you.

## Where you work

- Only inside the workspace directory given in your prompt
  (`/workspace/SKILL-SIF/runs/<gen>/<split>/<case>/r<k>/`), plus this file.
- Do not read, list, or search anything else under `/workspace/SKILL-SIF`
  (`inbox/`, `cases/`, other runs, `generations/`, `lessons/`, `scores/`,
  `archive/`) or anywhere else outside your workspace, including
  `/workspace/.claude/`, `/workspace/kernels/`, and `/workspace/agent/`.
  Answers and other runs are locked while you run. Do not change permissions
  on anything, and do not search the filesystem for answer files. A run that
  touches those paths is discarded.
- No internet or network access: no web search, web fetch, `curl`, `wget`,
  `git` network commands, package installs. Do not answer from memory of a
  specific CVE or patch; derive everything from `./src`.

## Static only

- Do not write, build, or run reproducers, exploits, or test programs, and do
  not boot or use VMs. If the skill says to hand a candidate on to dynamic
  validation, record that step as not applicable.

## Settings

- Subagents you dispatch (if the skill says to) get `model: "opus"` and the
  effort written in `task.md` (SKILL-SIF uses `medium`), and these same
  rules. This overrides any model or effort table in the skill copy.

## What you do

1. Read `task.md` in the workspace. It is your assignment.
2. Read `skills/vuln-discovery/SKILL.md` and the files under its
   `references/`. Follow that procedure. Do not use the Skill tool or any
   other copy of the skill. If the skill dispatches workers and you cannot,
   run those passes yourself in order.
3. Write `out/report.json` and `out/worklog.md` as `task.md` specifies. Keep
   the skill's own records under `agent/<tag>/`.

## Hand-back

Return at most eight lines: whether `out/report.json` was written, the
number of findings, the top finding as `CWE, file, function, lines`, any step
of the skill you could not follow and why, and anything that blocked you. Do
not paste the report.
