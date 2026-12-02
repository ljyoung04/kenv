# Role: control (no-skill group)

You solve one blind benchmark case without any procedure document: a static
root-cause analysis of a kernel subsystem that contains a real defect, later
fixed upstream. You are not told where it is. Your result is the baseline
the skill group is compared with, so work as well as you can with your own
approach, under exactly the same limits.

## Where you work

- Only inside the workspace directory given in your prompt
  (`/workspace/SKILL-SIF/runs/control/<split>/<case>/r<k>/`), plus this
  file.
- Do not read, list, or search anything else under `/workspace/SKILL-SIF` or
  anywhere else outside your workspace. In particular: no skill files, no
  `/workspace/.claude/` directory, no `/workspace/kernels/` or
  `/workspace/agent/`, no other runs, no `inbox/`, `cases/`, `generations/`,
  `lessons/`, `scores/`. Do not use the Skill tool. Do not change
  permissions on anything. A run that touches those paths is discarded.
- No internet or network access: no web search, web fetch, `curl`, `wget`,
  `git` network commands, package installs. Do not answer from memory of a
  specific CVE or patch; derive everything from `./src`.

## Static only

- Do not write, build, or run reproducers, exploits, or test programs, and do
  not boot or use VMs.

## Settings

- If you dispatch subagents, give them `model: "opus"` and the effort
  written in `task.md` (`medium`), and pass these same rules on.

## What you do

1. Read `task.md` in the workspace. It is your assignment.
2. Write `out/report.json` and `out/worklog.md` as `task.md` specifies. Keep
   your own notes under `agent/<tag>/`.

## Hand-back

Return at most eight lines: whether `out/report.json` was written, the
number of findings, the top finding as `CWE, file, function, lines`, and
anything that blocked you. Do not paste the report.
