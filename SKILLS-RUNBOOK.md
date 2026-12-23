# Spanner skills — the setup runbook

**Who this is for:** someone sitting down at Mason's Mac who has never seen these files, does not
know how Claude skills work, and needs to get this into a good state. No prior knowledge assumed.

**How long:** about 90 minutes end to end. Part 3 (uploading) is the slow bit because it is manual
clicking, and there is no way around that today.

**How to read a step:** a heading marked **✅ DONE** is history — it says what happened and why, and
there is nothing to run. A heading marked **⬜ STILL TO DO** is work. If a DONE step still shows you
a command and you run it anyway, expect it to fail harmlessly; that is the step telling you it is
already done.

**What you need before you start:**

- Admin (Owner) access to the Spanner Claude organization at [claude.ai](https://claude.ai)
- Push access to `spanner-product-dev/spanner-claude-marketplace` on GitHub
- Access to Mason's personal GitHub account `mcspan`, **or** Mason available to run two commands
- The `gh` CLI signed in (`gh auth status` should say Logged in)
- Sudo on the Mac, for one step in Part 5

---

# 1 · Orientation — what these things are

Read this even if you are in a hurry. Most of the mess below comes from people not knowing the
difference between these three words.

### A skill

A folder containing `SKILL.md` — plain Markdown telling Claude how to do something specific, plus
optionally a `references/` subfolder with longer documents it can pull in. Claude reads only the
**name and description** at first; the body is loaded only when the skill looks relevant. That is
why descriptions matter so much and why the count matters (see *recall*, below).

### A plugin

A bundle. It can contain skills, **and also things a skill cannot be**: hooks (code that runs
automatically on an event), slash commands, and MCP servers. If a bundle contains only skills, it
does not need to be a plugin at all.

**Spanner has exactly one thing that genuinely needs to be a plugin:** `spanner-security`, which
carries a `PreToolUse` hook that scans for secrets before any Bash command runs. Everything else is
skills wearing a plugin costume.

### The three places a skill can live

| Place | What it is | Who sees it |
|---|---|---|
| **This Git repo** | the source of truth — where skills are authored and reviewed | whoever reads GitHub |
| **claude.ai org settings** | the Skills library | **everyone in the org, in every Claude surface** |
| **A local plugin cache** (`~/.claude/plugins/cache/…`) | an auto-updating copy of a plugin | only that one Mac, only in Claude Code |

**These do not sync.** Anthropic documents this plainly: *"Custom Skills do not sync across
surfaces… Each surface requires separate uploads and management… implement your own synchronization
process."* That "own synchronization process" is `scripts/export-skills-for-org.sh` in this repo.

### Recall — why you cannot just turn everything on

Anthropic's enterprise guidance: *"limit the number of Skills loaded simultaneously to maintain
reliable recall accuracy. Each Skill's metadata competes for attention in the system prompt. With
too many Skills active, Claude may fail to select the right Skill or miss relevant ones entirely."*

So the cost of an always-on skill is not tokens. It is that it makes the *other* skills harder for
Claude to find. Keep the always-on set short.

### Added vs Published — the thing that confuses everyone

They are two different **routes in**, not two stages.

- **Added** = an owner uploaded it directly in org settings. Available to the org.
- **Published** = a member submitted it with *Publish to org* and an owner approved it under the
  **Requests** tab.

Both end up in the same Library list. The badge tells you how it arrived, not how widely it is
deployed. **Deployment is the separate dropdown** on the right of each row:

| Setting | Meaning |
|---|---|
| **Required** | On for everyone. Nobody can turn it off. |
| **Installed by default** | On for everyone. A person can turn it off. |
| **Available to install** | Off, but visible in the directory. One click to enable. |
| **Not available** | Hidden. Nobody sees it. |

---

# 2 · What is wrong right now

Do not skip this. Several steps below only make sense once you know what you are fixing.

### Problem A — two source repos ✅ RESOLVED 2026-09-18

**This section originally said the brand skills lived on a personal GitHub account and called it
the highest-priority item. That was wrong twice over, and both errors are worth keeping here
because they are the kind you will make too.**

**Error 1 — the account.** The second marketplace pointed at `mcspan/spanner-plugins`, which reads
like a personal repo. It had already been **transferred to the org**; GitHub silently redirects the
old path, so every tool kept resolving it and nothing revealed the move. It is
`spanner-product-dev/spanner-plugins`, private, org-owned. No bus factor. *Check where a repo
actually lives before calling it a risk — a redirect will happily lie to you by omission.*

**Error 2 — the drift.** This section claimed `spanner-design-loop` had already drifted between the
two repos, 262 lines versus 274. It had not. **The measurement was taken against a local clone that
was two commits behind origin** — the exact trap §11 of this file warns about, walked into while
writing §11. Against a fresh clone all four skills were byte-identical. *A diff is only as current
as the checkout under it.*

**What was actually true:** `spanner-brand-visual` and `spanner-brand-voice` existed only in the
second repo, so the marketplace repo could not have been the single source of truth. Both have now
been imported into `plugins/spanner-toolkit/skills/`, bringing it to 14 skills.

**Still to do:** retire the second marketplace. `spanner-design-loop` and `spanner-internal-deploy`
remain in both repos — identical today, free to diverge tomorrow. See Part 1.

### Problem B — two org skills are out of date, one of them harmfully

| Skill | Org settings copy says | Reality |
|---|---|---|
| `spanneros-crud-scaffolder` | *"Next.js App Router + TypeScript + Supabase + **shadcn/ui** + zod"* | The project **has no component library**. This copy makes Claude write components that do not belong. **Actively wrong.** |
| `spanneros-schema-migration` | *"especially for writing `002_schema_updates.sql`"* | Migrations are at **042**. The current version has a verify-script contract and RLS performance rules this copy has never heard of. **~4 months stale.** |

### Problem C — three skills exist in the repo and have never been uploaded

`spanner-apps-script`, `torque-design-language`, `matrix-task-sync`. Nobody in the org can use them.

### Problem D — two plugins that should not be plugins

The org Plugins page shows *Spanner brand* and *Spanner project launch*, both **Installed by
default**. Neither contains a hook, a command or an MCP server — they are skills only, and their
skills **also** exist in the Skills library. So people carry two copies of the same guidance, which
can drift apart independently. That is exactly how Problem B happened.

### Problem E — a README pointing at a file that does not exist

`README.md` references `../ROLLOUT.md`. There is no such file.

---

# 3 · The target state

When you are done:

- **One** source of truth: `spanner-product-dev/spanner-claude-marketplace`.
- **One** plugin: `spanner-security`, carrying the secret-gate hook and nothing else.
- **19 skills** in the claude.ai Skills library, with a deliberate access tier on each.
- The personal `mcspan/spanner-plugins` marketplace retired.
- A repeatable publish step anyone can run.

---

# 4 · Part 1 — consolidate the two repos into one

**Goal:** move the four brand skills into the org repo so there is one place to edit them.

**1.1–1.3 were done on 2026-09-18.** `spanner-brand-visual` and `spanner-brand-voice` are now in
`plugins/spanner-toolkit/skills/`. What follows is what remains.

> **Never diff against a local marketplace checkout.** They sit behind origin routinely — the
> `spanner` one was 18 commits behind, the `spanner-plugins` one two behind, and the second of those
> produced a drift report in this very file that was pure fiction. **Clone fresh into a temp
> directory and diff that.** And never edit anything under `~/.claude/plugins/cache/`; it is
> overwritten without warning.

```bash
cd $(mktemp -d) && gh repo clone spanner-product-dev/spanner-plugins && ls spanner-plugins/spanner-brand/skills
```

### 1.4 Retire the second marketplace

`spanner-design-loop` and `spanner-internal-deploy` still exist in **both** repos. Identical today,
free to diverge tomorrow — and a duplicate nobody is watching is how the shadcn error survived four
months. Remove them from `spanner-product-dev/spanner-plugins` so the marketplace repo is the only
copy, or archive that repo entirely.

**Order matters:** confirm the skills are in the marketplace repo's `main` *first*. The local clone
of `spanner-plugins` is already gone — it disappeared when the marketplace was disconnected on
2026-09-18, taking the only local copies with it. The repo held them, but do not rely on that
happening again.

### 1.5 Remove the plugin from org settings ✅ DONE 2026-09-18 — nothing to run

The *Spanner brand* plugin was deleted from claude.ai → Organization settings → Plugins.

**Do not delete `spanner-product-dev/spanner-plugins` on GitHub.** Archive it, and put a line in its
README saying where the skills went, so nobody edits it by mistake.

---

# 5 · Part 2 — reduce to one plugin

**Goal:** stop shipping skills-only plugins that duplicate the Skills library.

### 2.1 Remove the skills-only plugins from the marketplace manifest ✅ DONE 2026-09-18

**This is a file in this repo, not a screen in claude.ai** — the original wording did not say so,
which is a fair thing to be stuck on. The file is:

```
~/.claude/plugins/marketplaces/spanner/.claude-plugin/marketplace.json
```

The `plugins` array there listed three entries; it now lists one, `spanner-security`. Deleting an
entry stops the plugin being installable — **it does not delete the skill files**, which stay at
`plugins/<name>/skills/` and remain the source of truth for the org-settings uploads.

**Leave the folders under `plugins/` alone.** The skills still live there and
`scripts/export-skills-for-org.sh` still reads them. You are only stopping them being *installable
as plugins*.

### 2.2 Make the security plugin hooks-only ✅ DONE 2026-09-18 — nothing to run

`plugins/spanner-security/skills/` **was removed** in PR #10. The plugin now carries only its hook;
the standard's text lives in the Skills library set to **Required**.

If you run `git rm -r plugins/spanner-security/skills` today you will get
`fatal: pathspec … did not match any files`. **That means it is already done, not that something is
broken.**

> The check that mattered at the time, recorded for the next person who does this to a different
> plugin: **confirm the skill is live in org settings before removing it from a plugin.** Removing
> both copies in one move would leave the security standard deployed nowhere, and nothing would
> tell you.

### 2.3 Fix the dead README link ✅ DONE 2026-09-18 — nothing to run

`README.md` pointed at `../ROLLOUT.md`, which never existed. It now names the real install path
(`install-spanner-security.sh`) and says plainly that it reaches only the Macs it is run on.

### 2.4 Commit, PR, merge ✅ DONE 2026-09-18 — nothing to run

Landed as PR #10.

### 2.5 Remove the retired plugins from org settings — ⬜ STILL TO DO

**This one is a screen, not a file.** claude.ai → **Organization settings** → *Libraries & Access* →
**Plugins** → find *Spanner project launch* under the **Spanner** heading → **⋮ → Delete**.

*Spanner brand* was deleted this way on 2026-09-18.

The confirmation dialog says *"This permanently deletes the plugin and all of its versions for
everyone… This can't be undone,"* which is alarming and, here, fine: **every skill in both plugins
already exists independently in the Skills library.** You are deleting a duplicate, not a
capability. Check that for yourself before clicking — Skills library, search the skill name — rather
than taking this file's word for it.

---

# 6 · Part 3 — upload the skills to org settings

This is the manual part. There is no API for the claude.ai org Skills library today.

### 3.1 Generate the upload bundle

**The script refuses to run unless you are on `main`, clean, and level with origin.** That is
deliberate: a warning in a document failed three times in one afternoon, so it is a guard now. If it
stops you, do what it says — it is almost always `git checkout main && git pull --ff-only origin
main`. `--force` exists and you should not need it.

```bash
cd ~/.claude/plugins/marketplaces/spanner && git checkout main && git pull --ff-only origin main && ./scripts/export-skills-for-org.sh
```

It writes `dist/org-settings/` and prints which skills carry a `references/` subfolder. `dist/` is
gitignored and disposable — regenerate it, never hand-edit it.

```bash
open ~/.claude/plugins/marketplaces/spanner/dist/org-settings
```

### 3.2 Where to go in the UI

claude.ai → click the org name (top-left) → **Organization settings** → under **Libraries & Access**
in the left sidebar → **Skills** → the **Library** tab.

You will see three tabs: **Library** (what is deployed), **Requests** (member submissions awaiting
approval), **Policy** (org-wide rules).

### 3.3 Replace the two wrong ones FIRST

Order matters — these two are costing you accuracy right now.

1. Find **`spanneros-crud-scaffolder`** in the list.
2. Click the **⋮** at the right of its row → **Replace**.
3. Upload `dist/org-settings/spanneros-crud-scaffolder/SKILL.md`.
4. Confirm the description on the row now says **"with NO component library"** and no longer
   mentions shadcn/ui. *If it still says shadcn, the upload did not take — do it again.*
5. Repeat for **`spanneros-schema-migration`**. Confirm the description now mentions
   **"verifies"** and no longer mentions `002_schema_updates.sql`.

> **Use Replace, not Delete-then-Add.** Replace preserves the row's access setting. Deleting loses
> it, and you will not be warned.

### 3.4 Replace the rest of the existing ones

Same **⋮ → Replace** for each of these, to bring them level with the repo:

`apply-project-template` · `project-launch` · `spanner-design-loop` · `spanner-domain-ssl-dns` ·
`spanner-internal-deploy` · `spanner-meeting-notes` · `spanner-operating-model` ·
`spanner-security-standard` · `spanner-weekly-digest` · `spanner-brand-visual` ·
`spanner-brand-voice`

**Three of these have a `references/` subfolder and will lose content if you upload only
`SKILL.md`:**

- `spanner-security-standard` — **the function-grants security rule lives in
  `references/full-standard.md`, not in `SKILL.md`.** Upload the whole folder.
- `apply-project-template`
- `matrix-task-sync`

If the uploader only accepts a single file, zip the skill's folder and upload the zip. If it accepts
neither, upload `SKILL.md` and then **verify by opening the skill in the UI** that the reference
content is present; if it is not, that skill is incomplete and you should say so rather than move on.

### 3.5 Add the three that have never been uploaded

Click **+ Add** at the top right, then upload each of:

`spanner-apps-script` · `torque-design-language` · `matrix-task-sync` · `spanneros-design-system` (new 2026-10-07)

---

# 7 · Part 4 — set the access tier on every skill

Each row has a dropdown on the right. Set them as follows. **This is the step that protects recall
accuracy** — see the README section *How many skills to turn on*.

### Required — on, cannot be disabled (1)

| Skill | Why |
|---|---|
| `spanner-security-standard` | It is a standard. Its value is that nobody has to remember it and nobody can opt out. |

### Installed by default — on, removable (3)

| Skill | Why |
|---|---|
| `spanner-operating-model` | Anyone may be asked how Spanner works. |
| `spanner-brand-voice` | Anyone may write something client-facing. |
| `spanner-brand-visual` | Same, for anything designed. |

### Available to install — visible, off (15)

`apply-project-template` · `forge-daily-scan` · `matrix-task-sync` · `project-launch` · `spanner-apps-script` ·
`spanner-design-loop` · `spanner-domain-ssl-dns` · `spanner-internal-deploy` ·
`spanner-meeting-notes` · `spanner-weekly-digest` · `spanneros-crud-scaffolder` ·
`spanneros-design-system` · `spanneros-schema-migration` · `torque-design-language` ·
`wrap-up`

**This is not a demotion.** These are real skills used by one or two people. A person switches one
on in a single click, and meanwhile it is not competing for Claude's attention in everyone else's
conversations.

> **If your plan offers per-group targeting**, use it instead for the engineering set
> (`spanneros-*`, `spanner-apps-script`, `torque-design-language`, `spanner-internal-deploy`,
> `spanner-domain-ssl-dns`): default-on for the engineering group, unavailable to everyone else.
> That is strictly better than self-install.

### Not available — use for nothing right now

Reserve it for retiring a skill without deleting it.

---

# 8 · Part 5 — clean up the Mac

### 5.1 The managed settings file

```bash
cat "/Library/Application Support/ClaudeCode/managed-settings.json"
```

It currently enables **both** `spanner-security@spanner` and `spanner-toolkit@spanner`. Since
`spanner-toolkit` is no longer a plugin after Part 2, remove that line. Needs sudo:

```bash
sudo nano "/Library/Application Support/ClaudeCode/managed-settings.json"
```

Leave `spanner-security@spanner` — that is the secret gate, and it should be on everywhere.

### 5.2 Decide whether the secret gate is actually deployed

**This is a real open question, not a formality.** That hook only runs where the managed settings
file exists. It is on Mason's Mac. Whether it is on anyone else's depends on whether they ran
`install-spanner-security.sh`.

Ask, and if the answer is no, either have people run it. The repo is private, so this needs a GitHub
account with access to the org and `gh auth login` first (the old `curl … raw.githubusercontent.com`
line stopped working when the repo went private):

```bash
gh api repos/spanner-product-dev/spanner-claude-marketplace/contents/install-spanner-security.sh -H "Accept: application/vnd.github.raw" | sudo bash
```

…or register this repo in claude.ai → Organization settings → **Plugins & skills** → Add → *Sync from
GitHub* (install the Claude GitHub App on the repo first) and set `spanner-security` to **Required**.
That needs nobody's terminal and no GitHub account, and it only accepts private or internal repos.

The security standard says *no secrets in code, ever*. A gate that runs on one laptop is not that.

### 5.3 Restart

Fully quit and reopen Claude Code (and the desktop app) so plugin and settings changes load.

---

# 9 · Obsolete files — what to do with each

| Item | Verdict | Action |
|---|---|---|
| `~/Documents/spanner-skills-for-org-settings/` | **Obsolete.** A hand-made export that became a fourth copy. Already deleted 2026-09-18. | If it reappears, delete it. Use `dist/org-settings` instead. |
| `~/.claude/plugins/marketplaces/spanner-plugins/` | **Already gone** — removed when the marketplace was disconnected 2026-09-18. | Nothing to do. Note it took the only local copies of two skills with it; the repo had them, but that was luck, not design. |
| `spanner-product-dev/spanner-plugins` (the repo) | **Obsolete once Part 1.4 is done.** | Archive on GitHub; do not delete. Add a "moved" note to its README. |
| `plugins/spanner-security/skills/` | **Obsolete after Part 2.** | Removed by `git rm`; the skill lives in the org library. |
| `../ROLLOUT.md` (referenced by README) | **Does not exist.** | Write it or drop the reference. |
| `install-spanner-security.sh` | **Keep** — but only if you keep deploying the hook by managed settings. | If you register the plugin in the org library instead (5.2), this becomes obsolete; delete it then and say so in the README. |
| `dist/` | **Disposable by design.** Gitignored. | Delete freely. Regenerate with the script. |
| `~/.claude/plugins/cache/**` | **Never edit. Not a source.** | Leave alone entirely. Overwritten on update. |
| `_staged/` in the screenshot inbox | Unrelated to skills; working copies. | Safe to empty; never move originals into it. |

---

# 10 · The recurring loop — after any skill change, forever

1. Edit the skill **in this repo only**, on a branch.
2. PR → review → merge to `main`.
3. `git checkout main && git pull && ./scripts/export-skills-for-org.sh`
4. In claude.ai org settings → Skills → **⋮ → Replace** on the changed skill(s).
5. Confirm the description on the row changed. **If it did not, the upload did not take.**

**Step 4 is manual and will be forgotten.** That is how `spanneros-crud-scaffolder` spent four
months telling people to use a UI library the project does not have. Put it in the PR checklist.

### The one skill with a source above this repo

`spanner-security-standard` derives from
`SpannerOS/Security Framework/spanner-security-standard.md` in Google Drive, and the skill's own
`references/full-standard.md` says **the Drive document wins on disagreement**. So a security change
is three hops, in this order:

**Drive → this repo → org settings.** Skipping the first makes the Drive copy wrong, and the Drive
copy is the one that is treated as canonical.

---

# 11 · Traps that have already cost time

- **`create or replace` is not the only thing that keys on a name.** Uploading a skill whose
  filename differs from its `name:` frontmatter creates confusion — keep the folder name, the
  `name:` field and the org-settings entry identical.
- **THERE IS MORE THAN ONE CLONE OF THIS REPO ON THIS MAC.** At least two:
  `~/.claude/plugins/marketplaces/spanner` (the one the plugin system maintains) and
  `~/Developer/spanner-claude-marketplace` (a working clone). On 2026-09-18 a skill was edited and
  committed in the second while the first was six commits ahead — and because that clone predated
  several merges, `git diff origin/main..HEAD` on it showed **78 files and 61,233 deletions**,
  almost all of which were simply the commits it was missing. **Diff a commit against its own
  parent (`git show --stat <sha>`), never against origin, when you want to know what someone
  actually changed.** The real commit touched three files.
  **Never force-push from a clone that is behind.** Merging is safe; force-pushing would have
  deleted the runbook, the export script, and both brand skills with all their assets.
- **The local marketplace checkout can be behind while the cache is current.** Always `git pull`
  before editing — and for a comparison, do not pull, **clone fresh into a temp directory**. Both
  checkouts on this Mac were behind on 2026-09-18, and diffing one of them produced a confident,
  entirely false report of drift that was written into this document before it was caught.
- **A GitHub redirect hides a repo transfer.** `mcspan/spanner-plugins` resolves fine and has for
  months; the repo has actually been `spanner-product-dev/spanner-plugins` for some time. Tools
  follow the redirect silently. Check `gh repo view <path> --json nameWithOwner` before drawing any
  conclusion about who owns something.
- **Never edit `~/.claude/plugins/cache/`.** It is replaced silently on auto-update.
- **Replace, do not Delete-then-Add**, or you lose the access tier without a warning.
- **`references/` content does not travel with `SKILL.md` alone.** Three skills carry one, and for
  `spanner-security-standard` the reference file holds rules the `SKILL.md` only summarises.
- **Removing a skill from a plugin is a MOVE, not a delete.** The plugin is packaging; the repo
  is the source of truth. On 2026-09-18 `git rm -r plugins/spanner-security/skills` made the
  security plugin hooks-only — correct — and deleted the skill's only source in this repo along
  with a security rule added hours earlier. **Nothing errored.** The export emitted 15 skills
  where it should have emitted 16, and a count is the only thing that noticed. Skill sources
  live in `plugins/spanner-toolkit/skills/`, which is no longer a plugin — it is the source
  directory, and the export globs `plugins/*/skills/*`. **Move, then count what comes out.**
- **A stale skill is worse than a missing one.** A missing skill makes Claude ask. A stale skill
  makes Claude confidently wrong, and nobody checks a confident answer.

---

_Written 2026-09-18, against the state of the org on that date. If the inventory in §2 no longer
matches what you see, trust the screen and update this file._
