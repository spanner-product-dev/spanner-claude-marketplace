---
name: spanner-meeting-notes
description: Generates succinct Spanner meeting notes in the author's voice from a Granola, Zoom, or Otter transcript and publishes them to the right Notion database, with Slack routing per meeting type. When the author captured screenshots during the call — portal-hotkey captures or their own macOS screenshots — it enriches the notes by matching each screenshot to the moment in the transcript, copying and renaming local screenshots into the portal (or attaching them to Notion) on the way. Use whenever anyone at Spanner asks for meeting notes, a summary, or a write-up — "write up the [meeting]", "summarize the standup/sync/TPL", "publish notes to Notion", "meeting notes with screenshots", "add screenshots to my notes". Screenshots are optional enrichment if they don't exist, not required, but are required if they can be found. When in doubt, use this skill — it knows the source connectors, folder paths, URL patterns, timestamp conventions, and Notion database IDs plain summarization would have to rediscover.
---

# Spanner Meeting Notes

Generate meeting notes from a Granola, Zoom, or Otter transcript, publish them to
the correct Notion database, and post to the right Slack channel when asked.

**Notes are short and sound like the author.** Load the author's voice skill
(**`mason-voice`** when the author is Mason) before composing and keep the page tight — full rules in **Voice and length**
below, applied in step 5. This is not a polish pass at the end; it changes what
you write in the first place.

**Screenshots should be included if they exist** There are two possible sources,
and either (or neither) may exist for a given meeting:

- **Portal-hotkey captures** — some teammates run a hotkey that captures a window
  mid-meeting and saves it straight to the portal repo, already web-addressable.
- **The author's own macOS screenshots** — ordinary ⌘⇧4/⌘⇧5 captures taken during
  the call, sitting in a drop folder that is usually **not** one of the session's
  connected folders. **If a `screenshot-inbox` skill is available in the session,
  use it to find, stage and read them** — it owns the folder location and the
  filename traps. These are *not* web addressable, so they get copied into the
  portal (renamed to the portal convention) to give them a URL, then **linked**
  (blue text) in the notes.

When captures exist for the meeting window, each one is matched to the exact
moment in the transcript — so the notes **link** the image (blue text) *and*
describe what the team was looking at while discussing it. When none exist (the common case for
most people), write normal notes and skip the enrichment steps silently — don't
treat the absence as an error.

This skill is org-wide. It resolves **the current user** (the meeting author)
from context — use their identity for attribution, their calendar for
disambiguation, and their per-user catch-all database as the routing default.
Never hardcode a specific person.

## Voice and length

**Load the author's voice skill and write the notes in it** — `mason-voice` when
Mason is the author, that person's own voice skill when someone else is. The
author is the one publishing these, so the page should read like they wrote it —
not like a summary service wrote it about them.

**Write it in third person, naming the author** — "Mason shifted the launch date,"
"Mason's Sep 2 post" — never "I" or "me" for the author. Two exceptions: an
occasional dry aside may stay in first person, and Claude's own first person
stays where Claude is genuinely the one speaking — the `Claude Notes` cells, the
🤖 answers, and the open-questions callout. Verbatim quotes keep whatever
pronouns the speaker used. Their hedges stay hedged.

The traits that matter most here:

- **Lead with the point.** Every bullet's first clause is the finding. No wind-up.
- **Short.** Cut every word that isn't carrying meaning. One to two lines per
  bullet; three is a lot.
- **Plain, not corporate.** No "leverage," "robust," "seamless," "circle back,"
  "key stakeholders." Describe things the way the room described them.
- **Hedge honestly.** If someone hedged on the call, keep the hedge — "not sure,"
  "I think," "needs a real example before it's a rule." Don't manufacture
  confidence the transcript doesn't support.
- **Quotes do the work prose would.** One good verbatim line beats a paragraph
  explaining what someone meant. Keep the quote, drop the explanation.
- **Dry asides live in parentheses** and stay rare, and may stay in first person.
  ("I got this backwards live on the call.") Never in a heading.

**Succinct means cutting, not compressing.** Say each thing once, in the section
where it belongs. Specifically:

- **Don't restate a quote in your own words** before or after quoting it.
- **Don't explain the significance of a finding** in a sentence that follows the
  finding — if it needs interpretation, that belongs in the 🤖 section as a
  numbered answer, not doubled in the body.
- **Don't recap in Key Outcomes what the topic sections already say.** Key
  Outcomes is the five things someone would take away if they read nothing else.
- **Kill transitional and framing sentences** entirely ("It's worth noting that…",
  "This raises the question of…", "The team then moved on to discuss…").
- **One `Claude Notes` cell per action item, not a paragraph.** Source link plus
  the one fact that makes the item make sense.

A good TPL-sync page runs roughly 400–700 words of body before the tables. If
yours is materially longer, the cut is in the prose around the bullets, not in
the findings — drop the commentary, keep the facts and the links.

**What brevity never costs:** the source sweep, the links, the honest gaps, the
action table, or the 🤖 answers. Trim the writing, not the rigor. If something is
unverified, say so in fewer words — don't drop the caveat to save space.

**Client-facing exception.** If the notes are going to a client rather than
staying internal, load `spanner-brand-voice` alongside `mason-voice` and blend
them per the guidance in `mason-voice` ("we" for the studio's work, "I" for the
personal layer, no dry asides).

## Verify, don't assume (guardrail — read first)

**Never state that something is absent, done, or true without actually checking it
this run.** Assumptions have burned this skill before (asserting "no screenshots"
without ever listing the folder). Before any such claim reaches the notes:

- **Transcript sources:** do NOT tell the user a transcript/notes source doesn't exist
  until you have run **all five** checks this run and each came back empty: (1) Granola
  `search_meetings`; (2) **Zoom `search` (zoom_doc / notes) plus `recordings_list`**; (3) the author's local Transcripts folder; (4) chat uploads; (5) Otter.
  **`search_meetings` returning zero does not mean there is no Zoom source** — it
  routinely returns empty for meetings whose AI-notes doc is sitting in Zoom Hub →
  My Notes. `search` (zoom_doc / notes) is the check that finds it, and it is
  required, not optional. State which checks you ran when reporting a gap.
- **Screenshots:** do NOT write "no screenshots" or skip the enrichment steps until
  you have listed, this run, **both** the portal captures folder
  `public/screenshots/<YYYY-MM>/` **and the author's screenshot drop folder** —
  requesting access to the drop folder first, because it is usually not connected.
  **The session's connected-folder list is not an answer to this question.** A folder
  you did not list is not a folder you checked. Name in Sources every folder you
  actually listed, and say plainly which ones you could not reach.
- **Statuses / sources:** don't leave an action item "Unknown," or claim a link/doc
  doesn't exist, until you've run the Slack → Gmail → prior-notes checks in
  Step 6. "I didn't find it" is only valid *after* looking.
- **Attendance & facts:** every factual claim in the notes (who attended, what
  shipped, that a file/link exists) must trace to something you actually observed this
  session. If you couldn't verify it, say so explicitly — hedge or ask — rather than
  asserting it.

When in doubt, check the source; if you can't, flag the gap in the notes instead of
guessing.

## Rules that always apply

- **Read the full transcript.** Never write notes from an AI summary alone; summaries overstate decisions and round numbers.
- **Only settled things are decisions.** A hedged or floated idea goes in its topic section, still hedged.
- **Post-call dictation:** ask before using it (include it, where, or leave it out) unless the speaker already said where it goes. Until answered, leave it out of every page, row and draft.
- **Keep out family chatter and medical details** (availability facts are fine). Say something shipped only if the plan, git or the call confirms it.
- **Never ask the user to download a Zoom transcript,** and never say none exists until the source checks have run.
- **Check before asking.** Look in Slack, specs and open-question logs first. Put remaining questions at the end of the reply, not mid-work.

## Transcript sources

Pull whichever the author used; prefer the richest available, and combine when
more than one exists:

- **Local Transcripts folder** — Zoom/Otter exports are often dropped as `.txt`
  files in the author's Transcripts folder (Mason: the connected **Transcripts**
  Google Drive folder). This is frequently the *only* source, since Granola/Zoom
  connectors may return nothing for a given meeting. Fresh exports often land with
  a generic name (`transcript.txt`, `transcript1.txt`) or a raw export name
  (`SpannerOS Sync 2026-07-09 10_34(GMT-7_00).txt`) — identify the meeting from
  the first timestamp + speakers, then **rename it to the folder convention** (see
  the infra table and step 1).
- **Zoom** — **always run `search` for Zoom docs (zoom_doc / notes, no other filters) and
  `recordings_list`**, then read the note with `my_notes_get_note_content`,
  `get_meeting_assets` or `get_file_content`.
  - **Trap (cost us a run on 2026-07-24):** `search_meetings` is *not* a substitute.
    It returned zero for a meeting that had finished 70 minutes earlier while the AI
    notes doc existed the whole time in Zoom Hub → My Notes. Never conclude "no Zoom
    source" from `search_meetings` alone.

- **Granola** — `search_meetings` → `get_meetings` → `get_meeting_transcript`. Gives date/start, attendees, AI
  summary, and in `private_notes` often the full timestamped transcript.
  `get_meetings` responses can overflow to a results file — read that file
  completely (in chunks); the transcripts at the end are where the timestamps
  live.

- **Otter** — use the Otter transcript/notes export when that's what the author
  has (pasted in chat, dropped in Drive, or via an Otter connector if one is
  configured). Otter gives speaker-labeled lines and a summary the same way.


**Timestamp normalization (important for screenshot matching).** Granola/Zoom
lines carry Pacific **wall-clock** times (`**Giles Lowe** 11:02:44`). Otter
exports often use **elapsed** time from the start of the recording (`0:12:44`,
i.e. mm:ss or h:mm:ss). Before correlating with screenshots, convert every
transcript timestamp to Pacific wall-clock — for elapsed-time transcripts, add
the offset to the meeting's scheduled/actual start time. If you can't establish a
reliable start time, say so and fall back to notes without screenshot
correlation.

If no transcript source is reachable, tell the user which connectors are
missing and ask them to paste an export rather than guessing at content.

## Key infrastructure facts

| Thing | Value |
|---|---|
| Portal screenshots folder (host) | `~/Developer/spanner-internal-website/public/screenshots/YYYY-MM/` |
| Portal filename convention | `YYYYMMDD-HHMMSS-label.png` — **Pacific time** (e.g. `20260605-153541-meeting.png` = 3:35:41 PM PT) |
| Live URL pattern | `https://spanneros-wip.pages.dev/screenshots/YYYY-MM/<filename>` |
| Portal SSO | The portal is behind Cloudflare Access — image embeds in Notion may not render for Notion's proxy even though links work for the team in a browser |
| Author's screenshot drop folder (per-user) | **Prefer the `screenshot-inbox` skill** when the session has one — it resolves the folder and handles staging. Otherwise resolve in order: (1) `defaults read com.apple.screencapture location`; (2) list `~/Documents` and `~/Desktop` and check **every** folder whose name contains "Screenshot" — the drop folder is often a second one beside the default and is usually not connected; (3) `~/Desktop`. The author can also name it or paste files. A folder counts as checked only once listed this run. |
| macOS screenshot filename | `Screenshot YYYY-MM-DD at H.MM.SS AM/PM.png` — **Pacific local wall-clock**, 12-hour, unpadded hour, dot separators (e.g. `Screenshot 2026-07-13 at 11.36.33 AM.png` = 11:36:33 AM PT). If a name is unparseable, fall back to the file's modification time. |
| Local transcripts folder (per-user) | Resolve from the session's connected folders — a folder named **Transcripts** or similar (Mason's is a connected Google Drive folder). Fresh Zoom/Otter exports may arrive as `transcript.txt` / `transcript1.txt` or a raw export name. |
| Transcript filename convention | `YYMMDD-HHMM_Meeting_Name.txt` — 2-digit year, 24-hour **Pacific** start time, underscores in the name (e.g. `260717-1300_TPL_Sync.txt`, `260713-1030_SpannerOS_Standup.txt`). Rename any generically-named export to this before finishing. |

If the repo folder isn't mounted, request it via `device_request_folder_access` with
path `~/Developer/spanner-internal-website`. If the user doesn't have that repo
or hasn't set up capture, **skip screenshots entirely and continue** — this is
expected, not a failure. Old screenshots (pre Jun 5 2026, names like
`2026...-22xxxx-shot.png`) used UTC; everything after uses Pacific.

## Routing — which Notion database and Slack channel per meeting

Pick the destination from this table before publishing. Post the notes link to
the Slack channel only when the user asks in that turn. Never send, schedule or
save a Slack draft otherwise; put the draft text in the reply. "Author's catch-all" = the current user's per-user
meeting-notes database (see resolution below).

The Google Calendar **"SpannerOS Standup"** (recurring ~10:30 AM PT bi-daily;
Mason, Torence, Arne, Marielle, Giles) is a **BD / ops check-in**, not an
app-dev standup — despite the name it covers pipeline (Luxshare etc.),
website/SEO, and Bullhorn/staffing. When the meeting reference is ambiguous,
**confirm against the current user's calendar** (match by time), then route via
the table.

| Meeting | Notion database | Type property | Slack channel |
|---|---|---|---|
| TPL Sync | Spanner Meetings - General (`fdf3b3e6-6e8f-4088-a2bf-378002ba30ab`) | TPL Weekly | `#technical-program-leads-tpl` (`C02CA1WLW13`) |
| Weekly Team Meeting | Spanner Meetings - General | Team weekly | `#spanner-team` (`C02PJEL2T5L`) |
| SpannerOS Standup (10:30 bi-daily BD/ops) | SpannerOS \| Meetings and Project Notes (Internal) (`35f222a7-d409-812c-839e-f349e0712393`, data source `collection://35f222a7-d409-8101-8caf-000bbb329394`) | Standup | `#spanner-os` (`C0B3Z6JLSLB`) |
| Tin meetings / exec reviews (K5 etc.) | Author's catch-all | Exec Review | `#exec_reviews` (`C06ED2SFHFA`) when asked |
| VitalBio / Viking | VitalBio \| Viking \| Meetings and Project Notes (`276222a7-d409-81b4-a675-d226afd0b872`) | — | `#vitalbio` (`C09GYJDPKB3`) |
| Gigamon / Scout | Author's catch-all | — | `#gigamon` (`C0AMVT06GMU`) |
| Neuring HW Feasibility | Author's catch-all | — | `#neuring-hw-feasibility` (`C0B65CD1727`) |
| CRL / PTS Next Gen | CRL \| PTS Next Gen \| Meetings and Project Notes (`211222a7-d409-8114-af0c-dcb34f5d915d`) | — | TBD |
| Other client/project meetings | That project's "Client \| Project \| Meetings and Project Notes (Internal)" DB **only if it exists with a real (non-template) title**; otherwise the author's catch-all | — | The project's Spanner-internal channel (e.g. `#blend-health`, `#wispr`, `#leafi`, `#viviscout`) |
| 1:1s | Author's catch-all | Ad Hoc | none |
| Ad-hoc / anything not listed above | Author's catch-all (default unless the user says otherwise) | Ad Hoc | none unless asked |

### Resolving the author's catch-all (per-user)

Each teammate has (or gets) their own catch-all meeting-notes database, named by
convention **"Meeting Notes db - {FirstName}"**. To resolve it:

1. Determine the current user's first name from context (their email / profile).
2. `notion-search` for `Meeting Notes db - {FirstName}`. If a database with that
   exact-style title exists, use it — fetch it first to get its `collection://`
   data source ID before creating pages.
3. If none exists, ask the user whether to create one (title
   `Meeting Notes db - {FirstName}`, properties matching the standard below) or
   to fall back to **Spanner Meetings - General**
   (`collection://5e5df0db-dc4a-4447-b277-56b7925499d4`). Don't silently invent a
   database.

Standard catch-all properties: `Name` (title), `date:Meeting Date:start`, `Type`
(select: Standup, Weekly Sync, Design Systems, Ad Hoc, Post-mortem, Sprint
Planning, Kickoff, Troubleshooting, TPL Sync, Exec Review, Design Review),
`Entry Type` (set to "Meeting"), `Client` (select — add the client name when it
matches an option).

**Spanner Meetings - General** (shared): data source
`collection://5e5df0db-dc4a-4447-b277-56b7925499d4`. Properties: `Name` (title),
`date:Meeting Date:start`, `Type` (select: Standup, Brainstorm, Team weekly,
Training, TPL Weekly, Lunch n Learn).

**Private channels** don't appear in `slack_search_channels`. Known private
channels: `#spanner-os` (`C0B3Z6JLSLB`), `#os-website`,
`#technical-program-leads-tpl` (`C02CA1WLW13`), `#spanner-team`, `#finance-tpl`,
`#exec_reviews` (`C06ED2SFHFA`), `#leadership`, `#code-spark`, `#ai-small-group`,
`#ext-viviscout-spanner`. To resolve a missing private-channel ID, run
`slack_search_public_and_private` with query `in:#<channel-name>` — the results
include the channel ID.

The default for anything unrouted is the **author's catch-all** — not Spanner
Meetings - General. Many per-project DBs are still unfilled templates titled
"[Client] | [Project] | Meetings and Project Notes (Internal)" — never publish
into a template; use the catch-all instead. Fetch a database first to get its
`collection://` data source ID before creating pages, and update this table when
a new destination is confirmed.

## People glossary (for correct attribution)

- **Larry Copponi** — VP Staffing Solutions; owns recruiting/staffing + Bullhorn (staffing ATS).
- **Andy** — external Webflow developer building the new marketing site.
- **Damien Golbin** — program lead/engineer; "an extension" usually = a client SOW/contract extension.
- **"Camp Loma"** (often mis-transcribed "Comp Loma") — Spanner hardware-founders event, Aug 22–23.
- Other mis-heard names: **Torence** (Torrance), **Beuhi** (Bowie), **Fareon** (Farion, Varian), **Neuring** (nearing), **Knightwerx** (Nightworks), **Eiger** (Iger), **Bild** (Build), **Blonglo** (Blow and Glow), **Tangean** (Tianjin). **David** is the Fareon client contact. Hedge any name the audio doesn't settle.
- Transcripts frequently render **Arne Lang-Ree** as **"Anna."**
- Transcripts frequently render **Giles** as **"Charles"**
- Transcripts frequently render **Tin | Vesper + Rainier** as **"Team Desperate Lon"**, **AlphaCor** as **"AlphaCore"**, and **VitalBio** as **"Vital Bio"**.

## Workflow

### 1. Resolve the meeting and its time window

**Run the full source sweep before anything else.** Five checks, all of them, every
time — not "first one that hits wins":

| # | Check | Tool |
|---|---|---|
| 1 | Chat uploads | anything the author pasted or attached this session |
| 2 | Local Transcripts folder | list the author's Transcripts folder for the date |
| 3 | **Zoom notes and recordings** | `search` (zoom_doc / notes) and `recordings_list` → note content |
| 4 | Granola | `search_meetings` → `get_meetings` |
| 5 | Otter |  |

Combine everything that hits (a raw transcript is the best case). Only after all come back empty may you tell the
user no source exists, and say which five you ran.

Then get the meeting's date, start time, attendees, and summary. The meeting window =
scheduled start until the last transcript timestamp (pad by ±5 minutes; people
screenshot a beat before or after the moment).

**Attendees — derive from the transcript, not the invite list.** Granola lists
every *invitee* as an attendee even when they never joined, so the invite list
overstates who was there. The reliable signal is who actually has spoken lines
in the transcript. So: list as present the people with transcript utterances,
and for invitees who never spoke, note them separately as invited but unconfirmed
(they may have been silent, absent, or dialed in without talking — don't assert
they were absent). Example: "Present (spoke): Mason, Torence, Giles, Niall.
Invited, didn't speak (unconfirmed): Jorge, Alyssa." If a Slack message in the
channel shows someone explicitly bowing out ("I'll skip today"), you can upgrade
that to "absent."

**Rename the raw transcript file.** If the transcript came from a local
Transcripts folder with a generic or raw export name (`transcript.txt`,
`transcript1.txt`, `SpannerOS Sync 2026-07-09 10_34(GMT-7_00).txt`), rename it to
the convention `YYMMDD-HHMM_Meeting_Name.txt` using the meeting's Pacific start
time derived from the first transcript timestamp (e.g. `260717-1300_TPL_Sync.txt`).
Do this even when there are no screenshots — it keeps the folder consistent and is
part of finishing the job. Match the `Meeting_Name` to how sibling files in the
folder are named.

### 2. Find in-window screenshots

**Get both folders reachable first.** The portal repo
(`~/Developer/spanner-internal-website`) and the author's screenshot drop folder
may each need connecting via `device_request_folder_access` before you can open
images: a path can be *listed* while unmounted, but `Read` cannot open it until
the folder is granted. Request both, then list and read. Access has been granted
on every request so far — asking costs one call, and skipping it is how a meeting
gets written up with "no screenshots" while five sit in the drop folder.


Gather from both possible sources; use whichever exist. In all cases, "in window"
= the meeting window from step 1, padded ±5 min. If the user pasted a specific
URL/file or mentioned "the screenshot I just took," include it regardless.

**a) Portal-hotkey captures.** List `public/screenshots/<YYYY-MM>/` and parse
each filename's `YYYYMMDD-HHMMSS` timestamp as Pacific wall-clock. Keep files
inside the window. Already web-addressable — no import needed.

**b) The author's own screenshots.** **Use the `screenshot-inbox` skill if the
session has one** — it knows the drop folder and the staging quirks. Otherwise
resolve the folder per the infra table. Either way, list it and parse each
`Screenshot YYYY-MM-DD at H.MM.SS AM/PM.png` name as Pacific local wall-clock
(fall back to file mtime for odd names). Keep files inside the window.

**c) Screenshots pasted into Slack.** The author may have pasted captures into the
meeting's channel instead of capturing to the portal — check the routed Slack
channel around the meeting window, read the images with `slack_read_file`, and
link them at the **Slack message permalink**. Say in Sources that they came from
Slack rather than the portal.

If no source yields anything in-window — or the folders/repo aren't
available — skip the remaining screenshot steps and go straight to composing
notes. Never pad with out-of-window images. If a folder couldn't be checked at
all (not connected this session), say so in Sources rather than implying none
exist.

**d) Frames from the recording.** If there is a video, pull frames for the moments worth showing. The clock burned into the video is the timing authority: check it on every frame you link (seeks drift), and check transcript times against two or three frames. Cite a frame only for what it shows. Save frames under the portal filename convention.

Re-check the screenshot and transcript folders before finishing; exports and Drive sync can land late.

### 2b. Import local screenshots (copy → rename → publish)

macOS screenshots aren't web-addressable, so before they can be linked, import
each in-window local screenshot found in step 2(b).

**The filename trap, before anything else.** macOS puts a narrow no-break space
(U+202F) before AM/PM. `device_list_dir` renders it as an ordinary space, so any
name copied out of a listing fails with "does not exist" — which reads like the
file is gone. **Never retype one.** In `device_bash`, match it with `grep -F` on
the time fragment and let the shell supply the real name:

```bash
for t in 1.11.44 1.13.08; do
  f=$(ls "$SRC" | grep -F "2026-09-18 at $t")
  cp -n "$SRC/$f" "$DST/20260918-<hhmmss>-<slug>.png"
done
```

Copying straight to the portal name also solves staging: the portal name is
space-free, so `device_stage_files` on the **portal copy** works where it fails on
the original. Import and staging in one pass.


1. **Copy** it into `~/Developer/spanner-internal-website/public/screenshots/<YYYY-MM>/`
   (create the month folder if missing).
2. **Rename** to the portal convention `YYYYMMDD-HHMMSS-<meeting-slug>.png` using
   the parsed capture time — e.g. `Screenshot 2026-07-13 at 11.36.33 AM.png` for
   the SpannerOS standup → `20260713-113633-spanneros-standup.png`. Never
   overwrite: if the target name already exists, append `-2`, `-3`, … Keep a map
   of {original file → new portal filename} so captions and correlation use the
   parsed time.
3. **Publish, then check the deploy before calling the link live.** Once the portal
   deploys (the repo's normal auto-deploy/watcher, or the `spanner-internal-deploy`
   skill), each imported shot is live at
   `https://spanneros-wip.pages.dev/screenshots/<YYYY-MM>/<newname>` — **link** to
   that URL (blue text) exactly like the hotkey captures. Do not embed.
   **Run `git log --oneline -1 -- <that file>` in the portal repo first.** If the
   content sync has swept it up, say "live now" in Sources; if not, link it anyway
   (it resolves with no edit once the pipeline runs) but say it goes live at the
   next sync. Never assert either state without checking — dead links have been
   published before.
4. **Fail gracefully.** If the portal repo isn't mounted, or the user would rather
   not deploy personal screenshots to the portal, **attach the image directly to
   the Notion page instead** via `notion-create-attachment` — that renders in
   Notion without the SSO limitation. State which path you took, and default to
   the Notion-attachment path if the portal repo is unavailable rather than
   dropping the image.

### 3. Look at every screenshot

Read each image with the Read tool (the local original is fine — read before or
after the copy). Knowing what's actually pictured is the point — a resourcing
dashboard, a CAD view, a Slack thread — and it often corrects ambiguous
transcript references ("this number here").

**Read any notes block on the sheet itself, not just the numbers.** Forecast and
planner captures often carry a "Notes for week of …" block the author typed during
the call, and it routinely settles what the transcript garbled — a new client or
program name, whether an hours change actually landed, who is picking something up.
Check it before hedging a name or leaving an open question; the answer is often
already on screen. This is also the filter: a personal
macOS screenshot folder may hold in-window shots that have nothing to do with the
meeting — if a shot's content clearly doesn't match the discussion, drop it (and
don't import it in 2b).

### 4. Correlate with the transcript

For each screenshot, find the utterances spanning roughly 60s before to 120s
after its timestamp — that's the discussion it illustrates. (Normalize
transcript timestamps to Pacific wall-clock first — see Transcript sources.) Use
the image + surrounding dialogue together: the notes should say what was on
screen *and* what was decided about it.

### 5. Compose the notes

**Write it in `mason-voice`, short.** Re-read **Voice and length** above before
the first line — succinct and in the author's voice is the format, not a
revision pass. Load the `mason-voice` skill if you haven't this session.

**Make the layout work for visual oriented people, where the layout itself helps to carry the message**
**Layout: bullets, not prose.** Write the discussion/topic sections as short
**bulleted line items** — one idea per bullet under each heading — never as
narrative paragraphs. Mason's standing preference is a scannable, bulleted body
throughout. Key Outcomes, Decisions, and Action Items are already bulleted/tabular
— keep those.


**Cross-link companion pages near the top.** If the meeting produced or relates to
another page — an SOP, a process doc, a prior page in the same thread — put a
labelled blue link to it in the first few lines, under the context line, and add
the reciprocal link on that page. Don't bury it in Sources.

**Include a capture/source link every time it's mentioned.** Whenever a
screenshot/capture is referenced anywhere in the body — not only at first
mention — include its link inline. Same for other cited sources.

**Break enumerations into sub-bullets.** Lists (e.g. the pages drafted, product
variants, options) go as indented sub-bullets under a parent bullet, never as one
inline run-on sentence.

**Page rules.**
- Recurring meetings keep their usual title format. Other meetings are titled with two or three outcomes, not topics.
- Open each topic section with a one-line **In short** summary.
- Give Decisions a table: Decision, Why / what was said (time, speaker), Capture link.
- If there was an agenda, mark each item decided, deferred or not raised.
- Check existing specs and open-question logs before calling something open.
- For a long meeting, keep the summary page short and put timestamps and quotes on a subpage.
- For UI fixes, plan mockups shown beside the current screen.

Follow the established structure (plain headings, tight bullets, tables for
action items):

```
<one-line context: meeting, date/time PT, sources, attendees>
<companion-page links, if any>
# Key Outcomes
# Decisions
# <topic sections as needed>
<capture link + one-line italic caption, inside the topic section it informs>
# Action Items (see 5-column table format below)
# Sources
```

When screenshots exist, place each inside the topic section it belongs to.

**Link it with a short caption — do not transcribe it.** One italic line naming
what the capture is and when ("*Next Week sheet, 1:12:59 PM*"), and that's the
whole caption. **Never follow a capture with a bulleted transcription of what it
shows** — a wall of "Alex 11.75, Alyssa 4.5, Damien 48…" is the sheet read aloud,
not notes, and Mason rejected exactly that on 2026-09-18.

**What the capture shows belongs in the notes themselves.** Fold the numbers and
the sheet's notes into the topic sections, Key Outcomes, decisions and action
items — as findings, in the author's voice, each saying something. "Alex and
Alyssa go to zero after Sep 21" is a note; "Alex 11.75, then nothing — 52.25
total" is a transcription. Say each number once, where it carries weight, and let
the linked capture be the backup for anyone who wants the raw sheet.



**Link screenshots — do NOT embed them.** A portal URL image embed
(`![](https://spanneros-wip.pages.dev/...)`) will **not render in Notion** — the portal
is behind Cloudflare Access, so Notion's image proxy gets an Error 422. So reference
every capture as a **blue-text link**, never an image embed. Blue-link syntax that
round-trips in Notion:

```
<span color="blue">[10:33 capture](https://spanneros-wip.pages.dev/screenshots/2026-07/20260722-103313-meeting.png)</span>
```

Apply `<span color="blue">…</span>` to every capture link — in the topic sections, in
Action Item notes, and in Sources. Keep the URL a plain browser link (works for
signed-in team members). If the author specifically wants an image that renders
inline for everyone, the only reliable path is a native Notion upload (copy the PNG
somewhere they can reach and hand it over via `SendUserFile` to drag in) — but the
default is a blue link, not an embed.

**Action items — 5-column Notion table + two carry-over tables.** Render action
items as a Notion `<table>` with a `<colgroup>` so widths stick:

- **Current meeting's table — 5 columns, in order: Owner | Status | Action | Claude Notes / sources | Human Notes** (Mason's direction, 2026-07-24). The `Claude Notes / sources` column holds source links (Slack permalink, capture URL, prompt-library row/subpage link). The final **`Human Notes`** column is left **empty** for the human to fill in later — always include it as an empty trailing column.
- Widths: Owner `90`, Status `110` (narrow); Action `380`, Claude Notes `380` (wide); Human Notes: add a bare `<col>` (no width) as the 5th column.
- For the current meeting's new items, leave **Status** blank (or a short state like Blocked / Gated).
- Keep each `Claude Notes` cell to a sentence or two plus its links — the brevity rule applies inside table cells too.
- Add **two** carry-over tables *below* the current one (both 4-column: Owner | Status | Action | Notes):
  1. **"Previous Action Items — Carry-over from [date] standup"** — pull the prior meeting's action list and fill Status/Notes with what's known now (statuses: In progress / Done / Not started / Ongoing / Blocked / Unknown), each with a source note.
  2. **"Older Open Items — carried over from earlier standups"** — still-incomplete items from meetings *before* the last one, so nothing quietly drops off. Link each to its source meeting. Omit this table only if there are genuinely no older open items.
- **Single-topic meetings can carry over selectively.** When the meeting was called about one thing (an invoice review, a post-mortem), carry only the prior items that touch that topic and say so in an italic line above the table, pointing at the full list on the prior page.

```
<!-- Current meeting: 5 columns -->
<table header-row="true">
<colgroup>
<col width="90"><col width="110"><col width="380"><col width="380"><col>
</colgroup>
<tr><td>Owner</td><td>Status</td><td>Action</td><td>Claude Notes / sources</td><td>Human Notes</td></tr>
...
</table>

<!-- Carry-over tables: 4 columns -->
<table header-row="true">
<colgroup>
<col width="90"><col width="110"><col width="380"><col width="380">
</colgroup>
<tr><td>Owner</td><td>Status</td><td>Action</td><td>Notes</td></tr>
...
</table>
```

Note: Notion's API sets column widths (above) but not exact pixels — final
tuning is a UI drag.

### 6. Resolve status & unknown context from other sources

When filling action-item **Status**/**Notes** or answering open questions,
don't stop at the transcript. Cross-reference, in this order, before leaving
anything "Unknown":

1. **Slack** — `#spanner-os` first (the daily standup summaries there are gold),
   then the relevant project channel (`#vitalbio`, `#gigamon`, `#exec_reviews`,
   `#spanner-team`, etc.).
2. **Gmail** — search the person/topic (e.g. "8-Week AI & Staffing Plan",
   "Luxshare").
3. **Prior meeting-notes pages** in the same DB.

Label each resolved item with its source (e.g. "Slack #spanner-os, Jul 6–10").
Only leave a question in "Need Your Input" after these sources come up empty.
Skip any source whose connector isn't authorized rather than failing.

**Always include clickable links to the information sources** in the notes — not
just source names. Link the Slack message permalink, Gmail thread, Notion page,
or portal URL for every status/context item you resolve. Put an inline
`[label](url)` on each resolved 🤖 answer, and collect them under the
**Sources** section split into "Meeting" (transcript, calendar) and "Consulted
for status / context" (the research links). (Reminder: links are fine; never
paste raw `collection://` URIs or internal file paths.)

**Every link's text is blue.** Wrap *every* link on the page in
`<span color="blue">[label](url)</span>` so all link text renders blue — Slack,
Notion, portal, captures, everything, not just screenshots. (Verified: this span
syntax round-trips in Notion, including inside table cells and colored blocks.)

### 7. Publish to Notion

Create (or update) the page in the database chosen from the routing table.
Set
`Name`, `Meeting Date`, and `Type` where the schema has them.

Notion traps: no bold around links or inline code, no underscores in placeholder
tokens, escape dollar signs as `\$`. For companion pages, create the main page
with a placeholder, create the companion, then swap the link in. Include a
Sources section linking the transcript source (Granola/Zoom/Otter), Slack
channel, and any live dashboards shown in screenshots.

If screenshots were embedded, note the SSO caveat: tell the user the embeds may
render only for logged-in viewers, and offer a link-style fallback if they
appear broken. Never put raw collection:// URIs or internal file paths in the
page.

### 8. Append Claude AI answers + open questions (always)

After publishing, append (after Sources) a **horizontal divider (`---`)** then a
section headed **"🤖 Claude AI Answers to Open Questions Above"**.

- **Resolved answers — colored-background blocks, NOT callouts.** Render each
  resolved answer as a **colored-background bullet block** — put `{color="blue_bg"}`
  at the end of every line of the answer (parent + any sub-bullets); use
  `{color="gray_bg"}` for a "note". Do **not** use one `<callout>` per answer.
  Label each `**[n] <topic> (resolved).**` and answer everything you reasonably can
  (technical best practices, tooling fixes, trade-offs); be honest about what you
  can't. Break multi-part answers into indented sub-bullets.
- **Brevity applies here too.** Two or three answers that change what someone does,
  not six that restate the body. Each answer is a few tight sub-bullets and a
  source link — this section is where interpretation lives, so keep the body free
  of it, but don't let it sprawl either.
- **Footnotes both ways.** Number the answers `[1]`, `[2]`, … and drop the matching
  bold `**[n]**` marker in the body next to the topic each one answers, so readers
  can move between the note and its answer.
- **Links.** Link each answer to its supporting source. Where feasible also link the
  specific Notion block — but block-anchor links need per-block IDs the Notion MCP
  may not expose; when it doesn't, rely on the numbered footnotes + the subpage link
  below rather than faking anchors.
- **Actionable answers → the Prompt Library database (one row per prompt).**
  When an answer implies work Claude could do (draft copy, code snippet, schema,
  reproduce a page), **create one row** in the Notion database
  **`🤖 Claude — SpannerOS Prompt Library`** (database
  `ccc63b83-0f2c-4762-82b0-e60b3b9426dc`, data source
  `collection://65b8e1c4-4e97-4db8-9ff3-5ef055a9f903`, under the SpannerOS hub). Since
  2026-10-21 this replaces the old single page, which is archived: **never append to the
  old page** and never create a per-meeting subpage. Fetch the data source first and use
  its exact property names. Properties:
  - `Name` (title): the prompt's short name, without a "Prompt N —" prefix.
  - `Meeting` (select): Staffing Strategy, SpannerOS Sync, SpannerOS Standup, SpannerOS
    Design Review, Forge Working Session, TPL Sync, Weekly Team Meeting, Tin K5 Exec
    Review, Website Standup, or Other.
  - `Meeting date` (date): `date:Meeting date:start` as `YYYY-MM-DD`, `date:Meeting date:is_datetime` = 0.
  - `Source notes` (url): the meeting's notes page.
  - `Area` (select): Staffing, Forge & BD, Planner & Harvest, SpannerOS build, Website &
    SEO, Camp Loma, Client programs, or Team ops. Pick the closest one.
  - `Status` (select): `Not run` for a new prompt.
  - `Run note` (text): leave empty until the prompt has been run.

  The row body holds the full written-out prompt: **Goal / Context / Steps / Constraints /
  Output / Inputs to fill**, thorough enough to paste into Claude. The rows replace the old
  checkboxes: mark one run by setting `Status` to `Run` and writing the date and output
  link in `Run note`. Link each actionable answer to its row (`▶ Actionable:
  <blue>[prompt name](row-url)</blue>`), or to the database when several prompts apply.
  Add a new `Meeting` or `Area` option only when none fits, and say so in the reply.
  - If the meeting's real output is a document you're also writing (an SOP, a spec),
    that document replaces the prompt — say so rather than adding a prompt to write
    the thing you just wrote.
- **List the meeting's prompts as bullets** near the end of the notes (one prompt per
  bulleted line, each linking to its row in the Prompt Library database) — never an inline `·`-separated run
  (Mason, 2026-07-24).
- **Open Questions — Need Your Input (for Claude):** the questions you could NOT
  resolve, in a single `<callout icon="❓">` block, followed by the numbered
  questions. State the easiest way to answer: reply in the meeting's Slack thread or
  comment on the page, and the author relays it back to Claude. One line each.

Distinguish Claude's additions from the team's notes via the "Claude AI"
label and the 🤖 / ❓ icons; don't fabricate answers.

**Callout gotcha (formatting).** A `<callout icon="…">` must contain a **single
paragraph** (tab-indented). Do **not** nest a numbered list or multiple blocks
inside one callout — the tags render as escaped literal text. Put the callout
header in its own callout, then place any numbered list as normal blocks after
it. Basic verified syntax: `<callout icon="🤖">` … content … `</callout>`.
Place these two sections after the Sources section.

### 9. Sync statuses back to the prior notes page (not optional)

Change only Status and Notes cells, and keep anyone else's edits.

Carrying status forward onto the new page isn't enough on its own; keep the other
systems in agreement:

- **Update the prior meeting-notes page in place.** For each carried-over action
  item whose status changed, open the previous meeting's notes page and update that
  item's Status/Notes there too (same source link), so the old page and the new
  carry-over table don't disagree. If an item is now Done, mark it Done on the prior
  page rather than leaving it open. (Reviewing the current transcript + prior notes
  and reconciling both directions is the point — not just appending a fresh table.)

The Overall Planning task matrix is retired (Mason, 2026-10-15): don't link matrix task IDs, set a Task IDs property, or hand anything to matrix-task-sync.

### 9b. HTML copy of notes pages (ask before publishing)

**If the user hasn't already said, ask: "Publish the HTML copy to the portal
(viewable by spannerpd.com email addresses only)?"** Ask before writing any HTML
file into the portal's `public/` folder, because files there go live at the next
content sync without a commit. No answer, or a no, means don't put it there; say
so in the reply. If yes, follow the rest of this step.
One HTML file per Notion page: a TPL page and its SpannerOS companion are two files,
and the weekly meeting is three.

- **Where:** `~/Developer/spanner-internal-website/public/_SpannerOS/meetings/YYMMDD-<slug>-notes.html`
  (a companion adds `-spanneros-`, e.g. `261113-tpl-sync-spanneros-notes.html`).
  Live URL: `https://spanneros-wip.pages.dev/_SpannerOS/meetings/<file>`.
- **Start from the newest `*-notes.html` in that folder.** Copy its `<style>`, sticky
  navy nav with the Spanner lockup, hero, band, expandable-screenshot `<dialog>` and
  script verbatim (strip any base64 images when you read it). Don't restyle from
  scratch. Wide layout (1320px max), 17px body, responsive, light and dark.
- **Head:** `<title>`, `spanner-title`, `spanner-section` = `system`,
  `spanner-status` = `live`, `spanner-description`.
- **Content mirrors the Notion page, it isn't a paste:** hero (overline, headline with
  one accent phrase, date, time range PT, who spoke), band with related pages, Key
  outcomes as cards, one section per topic opening with the one-line top-line box,
  Actions and carry-over tables with status chips, Sources, open questions. Same
  wording, hedges, third person and facts as Notion.
- **As concise as the Notion page, with the backing tucked away.** Under each topic add one
  `<details><summary>Timestamped detail</summary>…</details>`, closed by default. Inside: a few
  short lines from the transcript that back the topic, each with its Pacific time and speaker.
  Excerpts, not the whole transcript, and the same rules on what to leave out. No script or
  extra controls; the plain `<details>` element is enough.
- **Screenshots:** reference the portal copies by root path
  (`/screenshots/YYYY-MM/<file>.png`) inside `<figure><button class="th"><img ...>`;
  they expand in the dialog. Same captures and caption times as Notion. Don't embed
  base64 (files balloon to 3 MB).
- **Cross-links:** the HTML links to its Notion pages and the other HTML pages. Add the
  portal links to Notion only once the HTML is live.
- **Before delivering:** run the Spanner design review (brand colors, fonts, sizes, no
  ALL CAPS) and fix in the same pass. Check every tag closes and every
  `/screenshots/...` path exists on disk.
- **Live check:** `git status` and `git log -1 -- <file>` in the portal repo.
  Committed means live now; untracked means live at the next content sync. Say which in
  the reply. Don't commit unless the user asks.
- When an HTML copy is published, every Slack notes post carries its link, on the line above the Notion link (or instead of it). If it isn't live yet, say so in the reply rather than posting a dead link.
- Mention the HTML copies and whether they're live in the existing reply.

### 10. Optional follow-ups (only when asked)

- Post the notes link to the relevant Slack channel (Slack can't render the
  SSO-gated images inline — don't try). Read the last notes post there and match
  its shape: lead with what changed or what someone has to do, claim nothing that
  isn't on the page, and tag people only when asked, using verified Slack IDs.
- The portal capture hotkey is `screenshot-to-portal.sh` in the
  `spanner-internal-website` repo root (`--window` flag = mid-meeting one-click
  window capture) for any teammate who wants to set up capture or asks how it
  works.

## Edge cases

- **No screenshots in window (or author doesn't capture):** 
  write standard notes and don't mention missing images or pad with out-of-window
  ones.
- **Missing connector/source:** name the missing connector, use what's available,
  and ask the user to paste an export if no transcript source is reachable.
- **Screenshot of the chat/Claude itself:** usually a workflow test; ask before
  embedding it in client- or team-facing notes.
- **Ambiguous meeting reference:** if two meetings share the day (standup + sync),
  match by time of the screenshots or the current user's calendar, then confirm
  with the user only if still ambiguous.
- **Same screenshot relevant to two topics:** link it (blue text) at each mention
  — per the every-mention rule — rather than embedding.
- **The notes came out long:** cut the commentary around the bullets, not the
  findings, the links or the caveats. See **Voice and length**.
