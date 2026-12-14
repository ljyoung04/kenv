# Upstream rules for a security fix

Digest of the kernel process documentation, version 7.2
(`submitting-patches`, `security-bugs`, `threat-model`,
`coding-assistants`, `generated-content`, `stable-kernel-rules`,
`submit-checklist`). The copies in the mainline base tree are
authoritative and change between releases; read them and follow them where
they differ.

## Is it a vulnerability? (`threat-model.rst`)

What the kernel guarantees by default:

- Unprivileged users are isolated from each other: files, memory, process
  activity (ptrace), IPC, network traffic.
- Without capabilities a user cannot alter kernel configuration, memory, or
  state; change other users' view of the filesystem; gain capabilities; or
  hurt availability (panic, hang, reboot, unbounded resource use).
- Without `CAP_NET_ADMIN`: no change of network configuration, no
  interception or spoofing. Without `CAP_SYS_PTRACE`: no view of other
  users' processes.
- A user namespace gives all capabilities inside it, but nothing that
  affects the initial namespace.

A bug that breaks one of these is a vulnerability. A bug that needs another
violation first is a weakness. A failed self-protection measure alone is
not a vulnerability.

Not vulnerabilities (still reported and fixed as regular bugs):

| Group | Examples |
|---|---|
| Configuration | end-of-life kernels; configs documented as insecure or for developers; non-default sysctls, permissions, or boot parameters that widen access; issues only with `KASAN`, `LOCKDEP`, `FAULT_INJECTION`; staging drivers and experimental features; out-of-tree modules |
| Excess privilege | the actor already holds the capability that allows the action (`CAP_SYS_ADMIN`, `CAP_NET_ADMIN`, `CAP_SYS_RAWIO`, `CAP_SYS_MODULE`); actions in a user namespace that do not bypass limits on the initial user; anything root does in the initial namespace |
| Not production | needs a noise-free lab, billions of attempts, or an attack that monitoring sees first; exists only in emulators or impossible machine sizes; costs far more than it gains |
| Hardening | ASLR bypass or timing probe with no demonstrated exploit path; a missing argument check with no immediate consequence |
| Random leaks | structure padding, partial data, kernel pointers the attacker cannot choose (to be fixed, not vulnerabilities) |
| Devices and media | crafted or corrupted filesystem images (mounting is privileged); fake or non-conforming hardware, unless the driver is documented as hardened |
| Physical access | anything needing hardware changes or DMA tools, unless the system is configured against it |
| Limits | anything proper permissions and limits prevent |

Consequences for the patch:

- A vulnerability must be shown on an actively maintained version.
- State the impact as a verified fact with its conditions ("an unprivileged
  user with access to /dev/kvm can ..."). No invented consequences, no
  "may allow privilege escalation" without a demonstration.
- A kernel address or layout leak is a weakness by this document. Say what
  leaks and to whom; do not call it more.
- A reproducer that needs KASAN to show the effect proves the invalid
  access, not a production impact. Keep the two apart in the text.

## Route (`security-bugs.rst`)

- A bug found with AI assistance is treated as public: such bugs surface
  with several researchers at once. It goes to the maintainers and the
  public list like any patch. Do not post the reproducer; say that one is
  available and let the maintainers ask.
- The private route (maintainers, Cc `security@kernel.org`) is for urgent,
  easily exploitable bugs that are not public. When unsure the document
  prefers private; the AI rule above overrides that for this workflow.
- A file untouched for over a year with a single maintainer probably has
  few users left: a public patch, no security handling.
- One message per issue. Several issues go together only when the same
  maintainers fix them in one commit.
- The four things every report needs, which the changelog plus the notes
  below `---` must cover: affected version range (commit ID or exact
  version, never "latest mainline", never a distro version); description
  with a trace; reproducer or its status; conditions (configs, sysctls,
  permissions, timing).
- A fix proposed for an AI-found bug: tested, in `submitting-patches`
  form, with a `Fixes:` tag. A fix that cannot be tested because nobody
  has the hardware or protocol is a sign that it is not a security bug.
- Concise and human in style. Lead with the summary; do not make the
  reader scan pages. Plain text only: no Markdown, HTML, RST, attachments.
- Do not contact linux-distros until the maintainers accept a fix. The
  security team does not assign CVEs.
- Recipients: `scripts/get_maintainer.pl --no-l --no-r --pattern-depth 1
  <file>` for the file's own maintainers; without `--pattern-depth 1` if
  that is empty. For one comma-separated line add `--no-tree --no-n --m
  --no-git-fallback --no-substatus --no-rolestats --no-multiline`.
- The document asks an AI assistant to begin its report with a temporary
  section of recipients and a reminder about the mail client, for the
  reporter to delete. Keep that in `SEND-NOTES.txt` instead: text placed
  above a patch has ended up in the commit message before.

## Changelog (`submitting-patches.rst`)

- State the problem first, for every patch. Then the user-visible effect
  (crash, hang, leak; when it triggers), then what the patch does, in
  plain technical English.
- Imperative mood: "Return 0 when ...". Not "This patch ...", not "I ...".
- One problem per patch. If the description gets long, the patch probably
  needs splitting.
- Refer to a commit as `commit <12+ chars> ("subject")`.
- Each version carries the full description. Never just "v2 of ...".
- The text must make sense years later, to someone who never saw the
  discussion. Include the symptom (the key log line) so that searches
  find it.
- Backtraces: only the lines that matter. No timestamps, module lists,
  register or stack dumps.
- Optimizations and trade-offs: give numbers, name the cost.
- Subject: `subsystem: summary phrase`, at most 70 to 75 characters, not a
  file name, unique within the series. It must say what changes and why.
  Bracketed tags come first and are not part of it: `[PATCH v2 1/3]`.
- Body lines up to 75 columns. Tags and quoted log lines are exempt.

## Tags

| Tag | Rule |
|---|---|
| `Fixes:` | `Fixes: 54a4f0239f2e ("KVM: MMU: make kvm_mmu_zap_page() return the number of pages it actually freed")`. At least 12 characters, exact subject, one line, never wrapped. Does not replace the stable Cc. |
| `Cc: stable@vger.kernel.org` | In the tag block, not as a mail recipient, for a fix to a released kernel. Add `# 6.12.x` or prerequisites only when `Fixes:` does not tell the stable team enough. `stable@kernel.org` is for unpublished vulnerabilities. |
| `Reported-by:` | Credits a reporter; not needed when reporter and author are the same person. Followed by `Closes:` when the report is on the web. |
| `Closes:` / `Link:` | Public, working URLs only. lore links use the Message-ID. Summarize what the link says. |
| `Suggested-by:` | The person whose idea the patch implements, if the suggestion was public. |
| `Acked-by:`, `Reviewed-by:`, `Tested-by:` | Only as given by that person for this patch. Carry them to the next version unless the patch changed substantially; explain a removal below `---`. |
| `Co-developed-by:` | Human co-authors only, each followed by their `Signed-off-by:`. |
| `Signed-off-by:` | The human submitter adds it. An AI agent must not. The last one is the submitter's. |
| `Assisted-by:` | 7.2 form: `Assisted-by: AGENT_NAME:MODEL_VERSION [TOOL1] [TOOL2]`, for example `Assisted-by: Claude:claude-mythos-5-2 sparse`; no basic tools. Use it only if the base tree documents it and its checkpatch accepts it (the mainline tree at `693c2e04e3f1`, 2026-12, does neither). Otherwise disclose in a sentence. |

Only `Cc:`, `Reported-by:`, and `Suggested-by:` may name a person without
their explicit permission. Tag order follows the subsystem (for tip:
`Fixes`, `Reported-by`, `Closes`, `Suggested-by`, `Signed-off-by`,
`Tested-by`, `Reviewed-by`, `Acked-by`, `Cc: stable`, `Link`); otherwise
copy recent commits in the file's history.

Tool disclosure (`generated-content.rst`): if a tool found the problem or
wrote a meaningful part of the patch or changelog, say so in the changelog
or cover letter: which tool, which parts, how the fix was tested. The
submitter must understand and be able to defend every line.

## Layout of a mail file

```text
From: Author Name <author@example.org>
Subject: [PATCH v2 1/2] subsystem: Summary phrase

Problem. Effect and conditions. What the patch does.

Fixes: 123456789abc ("subsystem: Subject of the introducing commit")
Cc: stable@vger.kernel.org
                                  <- the user adds Signed-off-by here
---
Changes in v2:
- Move the check to foo_get_ip(), where the value is set (Peter).

v1: https://lore.kernel.org/all/<message-id>/

Tested on <base>, x86_64: <what ran, result>. Not tested: <what>.
A reproducer is available on request.

 path/to/file.c | 5 +++--
 1 file changed, 3 insertions(+), 2 deletions(-)

diff --git ...

base-commit: <full mainline commit ID>
```

- Nothing but the commit message above `---`. Greetings, reports, and
  scissors lines end up in the commit.
- Version history and test notes go below `---`, never above the tags.
- `base-commit:` must name a commit in mainline or an official maintainer
  tree. Sashiko tries it first when choosing the tree to apply to; without
  it the bot may review against the wrong code. With commits allowed, use
  `git format-patch --base=<commit>`; otherwise add the trailer by hand
  below the diff.
- A series has a cover letter (`0/N`) and is posted as a new thread. Link
  earlier versions by lore URL; do not chain versions with `In-Reply-To`.
- A subject tag such as `[PATCH net]` or `[PATCH 6.12.y]` selects the tree
  where the subsystem uses one (netdev requires it).

## Mail file checks

Run all of them on every mail file and keep the output in `build/`:

```bash
git -C <pristine-base> apply --check <mail>          # in series order
scripts/checkpatch.pl --strict <mail>                # only the missing Signed-off-by may remain
grep -nP '[^\x00-\x7F]' <mail>                       # no Unicode dashes, quotes, arrows
grep -nE '^(#{1,6} |```|\*\*|- \[ \])' <mail>        # no Markdown above the diff
awk '/^---$/{exit} /^[A-Z][A-Za-z-]*: /{next} length>75' <mail>   # long body lines (headers and tags skipped; quoted log lines are exempt)
git -C <base> log -1 --abbrev=12 --pretty='Fixes: %h ("%s")' <sha>   # must equal the Fixes line
```

In a shallow clone the `Fixes:` commit is missing: checkpatch warns about an
unknown commit and the last command fails. Fetch that commit or deepen the
clone, then run both again; do not accept the warning unverified.

Then by eye: subject length and prefix against `git log --oneline --
<file>`; each sentence of the changelog against the diff; each behavior
change in the diff against the changelog; tabs intact in the diff; no
`Signed-off-by:` written by the agent; version tag and patch numbering
consistent across the series; every link opened.

## Stable and backports (`stable-kernel-rules.rst`)

- A stable patch must be in mainline first, obviously correct and tested,
  at most 100 lines with context, and fix a real problem. No theoretical
  races without an explanation of how they are exploited.
- The normal way is the `Cc: stable` tag on the mainline patch.
- A backport that needs changes starts with `commit <sha> upstream.` (or
  `[ Upstream commit <sha> ]`) and documents every deviation. It also has
  to be in, or submitted for, every newer supported stable tree.

## After sending (the user sends; the agent drafts)

- Answer every review comment, also those that change nothing.
- Replies are plain text, interleaved, quotes trimmed. No top-posting.
- Wait a week before pinging. `[PATCH vN RESEND]` only for an unchanged
  resend.
- Each new version: change list below `---`, commenters added to Cc.
