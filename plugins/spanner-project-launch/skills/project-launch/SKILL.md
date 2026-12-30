---
name: project-launch
description: >
  Automate the Spanner BD-to-PD Launch Checklist for new projects. Use whenever someone says
  "launch a new project", "new project setup", "BD to PD checklist", "project kickoff", "set up a new program",
  "program launch", "launch checklist", "new client project", or any variation of starting the BD-to-PD
  transition, and to resume or finish a launch already partly done ("run through the list", "what else can be done").
  It creates Notion pages, Project Tracker entries, Google Drive folders and templates,
  the __SUMMARY forecast row, the Harvest project (via the planner's Provision script) and draft
  deposit invoice, the SpannerOS project (prod, imported from Harvest), the Forge deal and its launch checklist,
  Slack channels and the #spanner-team win post, Google Calendar meetings, and notification email drafts, then
  provides a punch list for the remaining manual steps. Also use for just the two planner sheet steps
  on their own: "add this planner to __SUMMARY", "allow access in DATA STACK".
---

# Spanner BD-to-PD Project Launch Automation

This skill automates the BD-to-PD Launch Checklist that Spanner runs for every new project. It handles
setup across Notion, Google Drive, Harvest, SpannerOS, Slack, Google Calendar, and Gmail, then gives clear instructions
for the steps that still need a human.

## Before You Start (read once per session)

**Connectors needed:** Notion, Google Drive, Slack, Google Calendar, Gmail, Harvest (MCP), Supabase (read-only via db-read.sh, for
SpannerOS staging) and the `~/Developer/spanner-planner` folder (Step 3.6), plus a browser tool
(Claude's built-in browser pane, or Claude in Chrome) for the Google Sheets / Apps Script / Drive
website steps. If any is missing, say which steps will fall back to the punch list and continue.

**The user must be signed in to Google in that browser.** If Google shows "Verify it's you", the
user signs in — never type credentials. The Apps Script steps also need a one-time script
authorization per person (see Browser Automation Notes). **The Spanner account must be the
browser's default Google account (`/u/0`).** Planner scripts fail when a personal account is
signed in first. The tell is that scripts only work in an incognito window (Torence, 2026-09-30).

**Resume first: a launch is often already partly done.** Before Step 0, check what exists, because BD often runs
the skill weeks ahead (BD mode) or another session did part of it. Read, in this order: the Notion project page and
its BD to PD Launch Checklist (count `- [ ]`), the Forge deal and its launch checklist on prod (Step 3.7), Harvest
(`list_projects`, `list_invoices`), the SpannerOS program (`db-read.sh --prod`) and the BD Slack thread or brief.
Then work only the open items, and say which ones you skipped because they were done. (Hexla MoGen, 2026-11-11:
planner, Harvest, SpannerOS program, folders, deck and Slack channel all existed; the Forge deal did not.)

**Permission prompts:** several steps write to company-wide files (the __SUMMARY forecast, the
case-studies sheet, the rate tracker, DATA STACK, #spanner-team). The session may ask the user to
approve those writes — that is expected. If a write is refused, stop that step, say exactly what
was and wasn't written, and carry on with the rest.

### Test runs

A test run uses client **Sandbox** (already an option in the Project Tracker) and a project name
like "Claude Launch Test". The user may name a variant such as "Sandbox-Mason": use it everywhere
(page titles, planner, folders, Slack) but set the tracker's Client property to "Sandbox". Use a
real past program's proposal as the strawman if the user names one — including its fee table for
the planner baseline (3a step 9). On a test run:
- Put the person running the skill in every people slot (BD DRI, TPL, Buddy) unless told otherwise.
- Calendar events: the runner is the only attendee; add "(TEST)" to titles and "TEST — safe to
  delete" to descriptions.
- Email drafts: addressed only to the runner, subject prefixed `[TEST]`.
- Slack: make the internal channel **private**; the #spanner-team win post is a **draft only**.
- Company lists (Step 3f): still written, marked TEST (see 3f).
- Harvest: set `HARVEST_USE_TEST_COPY=true` so the Provision script uses the COPY templates; invoice drafts get
  `[TEST]` in the subject and `SANDBOX TEST — DO NOT SEND.` in the notes.
- End the punch list with a cleanup list of everything created, with links.

## Important Context

A program launch is triggered when there is (a) a fully signed agreement, (b) a PO from the client,
or (c) a verbal agreement between the client and Spanner to launch.

The checklist has these sections, each detailed below:
1. Biz Dev wrap-up (BD)
2. Notion Project List (BD/TPL)
3. Project Planner setup (TPL)
4. Harvest setup (TPL)
5. Launch invoice (TPL)
6. Project folders (TPL)
7. Executive Summary and Dashboards
8. Slack channels (TPL)
9. Shared tools with client (TPL)
10. Meetings (TPL)
11. Launch Checklist Complete (TPL)

### Launch vs. pre-launch ([BD]) mode — decide this first

If **none** of (a), (b) or (c) is true yet (proposal out, no signature, no PO, no verbal go), the run is
in **BD mode**. Ask in Step 1 Batch 1 and default to BD mode when the answer is "not yet". BD is often
run weeks before launch, sometimes by BD and not the TPL. In BD mode:
- **Look for an existing BD planner first.** Search the __SUMMARY `Combine` ProjectURLs rows and the
  Budget Forecast Tool folder for `[BD]` planners for this client and its product or code names. Timeless
  Way already had one from Sep 25 under a product name, "Auralink | [BD] Array v0 Sampling Fixture".
  If one exists, ask the user whether to reuse it. Don't create a duplicate that double-counts.
- **Planner:** check **BD Pre-launch** (F4), set the project/phase field (B6) to `[BD] {Phase}`, and set
  **Agreement #** (B7) to `PENDING`. The Step 3a reminder to uncheck F4 applies only at real launch.
- **Harvest (3.5):** Provision can still run so the project is ready at signature. Put the **proposal**
  URL in the JSON `link`, leave `signed` null, and leave `po` out. The script labels that link
  "Signed agreement:", so give the user this paste-ready replacement for the Harvest notes (Edit
  project → Notes): `Proposal: {link}` on one line, then `Signed agreement:` left blank.
- **Slack:** create the internal channel, but **no launch post and no #spanner-team win draft**.
  An unsent draft for a not-yet-won program blocks other posts in that channel. Put the win post
  text in the punch list, or schedule it well out (e.g. 2 months) if the user asks.
- **Launch invoice:** put the paste-ready text in the checklist, but skip the 6b-0 Harvest draft and
  the 6b Slack request until it's signed.
- **Close-out:** never. The checklist stays In Progress until launch. On signature, re-run for the
  remaining items: uncheck F4, drop `[BD]`, set Agreement #, archive the agreement, then the invoice
  and win post.

**Paste-ready text goes where it's used.** Anything the user has to copy into another app (invoice subject,
description, notes, PO number) goes into the Notion checklist item as `plain text` code blocks. Anything a
script reads (the agreement facts) goes into the planner. Never make the user open another file to find it.

---

## Step 0: Create the Project Page in Notion (Manual — Required First)

The project page and its launch checklist are created via a **Notion template button** on the
Active Projects page. This button lives at:

`https://www.notion.so/spannerpd/Active-Projects-ed1d7d57705d4767af8af87be34eda8d#1af7b5cbf3854c66ba94de35d7949e4b`

**Tin client projects** use the same skill. The user clicks the **Tin** checklist button instead
(template `2ede8162d2ee4d7280255efa151c657c`) and gives you that page's URL. Tin has no launch invoice
(see 6b-0).

**Tell the user**: "Before I can automate the rest of the checklist, you need to click the
'New Project' button on the Active Projects page in Notion. This creates the project page and
launch checklist from the template. Once it's created, share the URL of the new project page
with me and I'll take it from there."

The template page is **locked** — ask the user to unlock the new page (••• menu → Unlock) when
they create it, or they won't be able to edit or move it later. (Claude's API edits work either way.)

The new page keeps the template's title, **including the `_Template_` prefix** (e.g.
"_Template_[Client] | [Project] | New Program Starter Kit @today") and the "Template page is Locked"
callout. That is expected — it is the new instance, not the template. Confirm by checking that it
sits under Active Projects and was just edited; the real template is linked at the bottom of
Active Projects ("DO NOT DUPLICATE THIS PAGE") and must never be renamed.

Wait for the user to provide the newly created project page URL. Use `notion-fetch` to read it
and extract whatever information was pre-populated by the template (title, child pages, etc.).
Also look for the launch checklist child page that was created alongside it.

Save both URLs:
- `PROJECT_PAGE_URL` — the main project page
- `CHECKLIST_PAGE_URL` — the BD-to-PD Launch Checklist child page

---

## Step 1: Gather Project Information

After the user has created the project page via the Notion button and shared the URL, collect
the remaining project details using AskUserQuestion. Ask in batches to avoid overwhelming
the user. You need:

### Batch 1 — Core details
- **Client name** — must match one of the existing clients in the Project Tracker, or be a new client name
- **Project name** — the full project name (e.g., "Gigamon | ME Design Support")
- **Project description** — a brief summary of the project
- **Program type** — T&M (Time & Materials) or Fixed Fee
- **Signed agreement and PO** — Drive links (the Harvest setup and deposit invoice are built from them).
- **One part of a bigger deal?** — If the agreement is Part 1 of an RFP or a phased program, ask whether the Forge
  deal stays as that part (value = the signed fee) or covers the whole RFP, and whether later parts get their own deal.
  (Skylight Buddy, 2026-11-13: the Trial deal was the whole RFP but carried the $12,000 Part 1 value.)
- **NDA** — is an executed NDA in place? Spanner's Terms & Conditions say the agreement is governed by one.
  Check the BD Slack channel first (Meditimer, 2026-11-03: "are we under NDA with Henry yet?" "not yet").
  If not, add it to the Forge agreement summary's open items and the punch list, and tell the BD DRI.
  If there's neither (and no verbal go), confirm **BD mode** (see Important Context) and ask for the proposal link instead.

### Batch 2 — People
- **BD DRI** — the Business Development person responsible (name or email)
- **TPL (Technical Program Lead)** — who will lead the project
- **Buddy** — the person providing close principal review and partnering with the TPL
- **Contractors** — name, who leads, and whether Giles has approved. Look in the BD Slack channel first; the BD DRI's
  team post (Skylight, 2026-11-12) usually names the leads, contractors, hours and kickoff dates. A contractor-led
  program also needs the contractor agreement and insurance certificates on the punch list.
- **If the TPL in the planner or SpannerOS differs from the latest Slack or email, update them to match** (Mason,
  2026-11-13), in this order: planner `TPLName` (Sheet1 B8) first, because planner sync lets the sheet win; then
  `projects.tpl_user_id` through a one-row prod script; then the Notion Project Tracker TPL and the Forge deal owner.

### Batch 3 — Dates & Phases
- **Launch date** — when the project starts
- **End date** — anticipated end date (can be approximate)
- **Current phase** — one of: Phase 0 - Concept, Phase 1 - Definition, Phase 2 - Detail Design, Feasibility, Feasibility & Architecture, Engineering Support, Manufacturing Support, Concept Refinement, Strategic Assessment, Technology Development
- **Project phases planned** — which phases: Phase 0, Phase 1, Phase 2

### Batch 4 — Project-specific options
Ask these in **one** AskUserQuestion batch, with your best guess first, so the user answers once. Look first, then
ask only what you can't tell:
- **Referral bonus?** — Does this program qualify for a referral bonus/commission? (Yes/No/NA). An existing client
  is usually N/A.
- **Uses contractors/partners?** — Will contractors or partners be involved? (Yes/No). No makes the Giles check, the
  contractor forecast to Karina and Harvest's subbed-contractors item N/A.
- **Client uses Gmail?** — Determines whether to create an external shared Google Drive (Yes/No). Check the deal's
  contact emails: none on Gmail or Google Workspace (e.g. Proton Mail) means the external drive and its three
  sub-items are N/A unless the client asks.
- **Needs external Slack channel / any new Slack channels?** — Create a client-facing ext-CLIENTNAME-spanner
  channel? (Yes/No). Mason sometimes says no new channels at all for a repeat client (Hexla, 2026-11-11).
- **Needs shared CAD/whiteboard tools?** — Setup shared dev tools with client? (Yes/No)
- **MSA?** — Look in Signed Agreements for the client's folder first. One agreement per program and no MSA means
  the MSA item is N/A.
- **Company lists now?** — Add to the rate tracker and future case studies list now, or wait for signature (3f).
- **Exec review time** — the user may leave it open; then leave the meeting items open too.

---

## Step 2: Notion Setup (Automated)

### 2a. Rename and Populate the Project Page

The project page was already created in Step 0 via the Notion template button. Now:

1. Use `notion-fetch` on the `PROJECT_PAGE_URL` to see the current template content
2. Use `notion-update-page` to rename the page title to `{Client} | {Project Name}`
3. Update the page content to fill in project-specific details (links, team members, etc.)
   using `update_content` — find template placeholder text and replace it with real values

Also locate the launch checklist child page. It should have been created by the template
automatically. Use `notion-fetch` to confirm it exists and save its URL as `CHECKLIST_PAGE_URL`.

**Replace every `[Client]` / `[Project]` placeholder in the project's page tree.** The template
creates many subpages titled like `[Client] | [Project] | Team & Collaborators`. Find them with
`notion-search` (query `[Client] [Project]`, `page_url` = the project page, `page_size` 50; run a
second query `Client Project` to catch "Shared | Client | Project"-style titles). For every result
whose path is under this project page:
- **Pages** (`type: page`): rename with `notion-update-page` → `update_properties` → `title`,
  replacing `[Client]`/`Client` with `{Client}` and `[Project]`/`Project` with `{Project Name}`
  (e.g. `Shared | {Client} | {Project Name}`).
- **Databases** (results with `type: block`, e.g. Action Item List, EIL, Meetings and Project Notes,
  PRD Database, Phase 0 Checklists): rename under the **title-only exception to Safety Rule 1**.
  For each one: `notion-fetch` it, confirm the project page (`PROJECT_PAGE_URL`) is in its
  `ancestor-path` and its title contains `[Client]`/`[Project]`, take the `collection://` ID from
  its `<data-source>` tag, then call `notion-update-data-source` with **only** `data_source_id`
  and `title` (e.g. `{Client} | {Project Name} | EIL`). Keep the rest of the name as is; the icon
  is separate and stays. Never pass `statements`, `description`, `in_trash` or `is_inline`.
  (Proven 2026-09-29 on 5 databases; page templates and schemas were unchanged.)
- **Leave property names alone**, even ones that contain `Client | Project` (e.g. the relation
  "Client | Project | EIL"). Renaming them is a schema change and stays forbidden.
Re-run both searches afterwards and confirm no page or database titles still contain `[Client]`.

### 2b. Rename the Launch Checklist

Use `notion-update-page` to rename the checklist page (it already has the 🚀 icon — don't add
the emoji to the title):
- Title: `{Client} | {Project Name} | BD to PD Launch Checklist`

### 2c. Add to Program Launch Checklists "In Progress" section

The Program Launch Checklists page is at: `4eee597dc8c642078d44dbd5fe83d03a`

Use `notion-update-page` with command `update_content` to add a mention of the new checklist
page to the "In Progress" section:

```
old_str: "# In Progress {toggle=\"true\"}"
new_str: "# In Progress {toggle=\"true\"}\n\t<mention-page url=\"{CHECKLIST_PAGE_URL}\"/> "
```

Anchor on the heading line alone — matching an existing mention inside the section fails because
fetched URLs don't match the stored form. This puts the new checklist first in the section.

### 2d. Add Entry to Project Tracker Database

**⚠️ CRITICAL — READ-ONLY SCHEMA RULE:**
**NEVER use `notion-update-data-source` on the Project Tracker.** Do not ALTER, ADD, DROP,
or RENAME any columns. Do not modify the multi_select options. The `notion-create-pages` tool
automatically creates new multi_select options when you pass a value that doesn't exist yet —
no schema changes are needed or allowed. Modifying the schema with `ALTER COLUMN SET` on a
multi_select property **replaces all existing options**, which deletes every existing value
across all rows in the database. This is destructive and irreversible.

The Project Tracker data source is: `collection://efb9ea40-a2ae-4130-8d34-4cd0a39c8101`

Use `notion-create-pages` with parent `data_source_id: efb9ea40-a2ae-4130-8d34-4cd0a39c8101`:

Properties to set:
- `Name`: "{Client} | {Project Name}" (this is the title property)
- `Client`: JSON array, e.g. `["Gigamon"]` — the client name **must match an existing
  option** in the database. Before creating the entry, fetch the data source schema to
  get the current list of Client options and verify the client name exists. If the client
  is new and not in the options list, **do NOT use `notion-update-data-source` to add it**.
  Instead, tell the user: "The client '{name}' doesn't exist in the Project Tracker yet.
  Please add it manually in Notion (open the database, click a Client cell, type the new
  name, and press Enter), then let me know and I'll continue." Wait for confirmation
  before proceeding. This is the only safe way to add new multi_select options — using
  `notion-update-data-source` with ALTER COLUMN replaces ALL existing options and
  destroys data across every row.
- `Description`: project description text
- `Status`: "Kickoff Process"
- `Current Phase`: the selected phase
- `Project Phases`: JSON array of selected phases, e.g. `["Phase 0", "Phase 1"]`
- `Project Page`: URL of the project page created in step 2a
- `date:Launch Date:start`: launch date in ISO format
- `date:Launch Date:is_datetime`: 0
- `date:End Date:start`: end date in ISO format
- `date:End Date:is_datetime`: 0

Note: BD DRI, TPL, and Buddy are person properties requiring Notion user IDs. Search for users
using `notion-search` with `query_type: "user"` to find the right IDs, then set:
- `BD DRI`: JSON array of user IDs
- `TPL`: JSON array of user IDs
- `Buddy`: JSON array of user IDs

---

## Step 3: Google Drive Setup (Automated)

### 3a. Create Project Planner from Template

**Do NOT copy or read the Project Planner template via the Drive API** — Google flags it
"ineligible to be used in generative AI contexts", so API calls on it fail. The planner must be created
using the template's built-in Apps Script function. This ensures the client name, project name,
TPL, and other fields are properly populated throughout the spreadsheet.

The Project Planner template spreadsheet ID is: `1G4igU0bjZiR5xU7-_nT1JuhbC1Dd-ucjYjqGgAQth6I`

**Destination folder:** The planner is saved to the **Budget Forecast Tool** folder.
- Folder ID: `16b85a8ykDu4tPUDr7sttPuGrw_-zj_om`

**Process:**
1. Open the Project Planner **template** spreadsheet with the browser tool:
   `https://docs.google.com/spreadsheets/d/1G4igU0bjZiR5xU7-_nT1JuhbC1Dd-ucjYjqGgAQth6I/edit`
2. Wait for the custom menus to load (look for "Planner" in the menu bar)
3. If the "Authorize Scripts" button is visible or prompted, click it first and complete the OAuth flow
4. Click the orange **Click to create a new project** button on the template (same as
   **Planner** menu → **Create New Project...**). A "Project Setup" dialog opens.
5. Fill the dialog: **Client Name** `{Client}`, **Project Name** `{Project Name}`, **Phase Name**,
   **Duration (Weeks)**, **Engineering Budget ($)** and **Materials Budget ($)** from the
   agreement. Text fields accept typed input (click the field, then `type`).
   - **Launch Date must be set IN THE DIALOG.** The setup script uses it for more than B15 — in
     particular it sets the `weekOffset` cell (Sheet1 G28), which shifts the whole weekly chart.
     Setting B15 after creation leaves G28 wrong. Typing into the native date picker does not
     work; instead `find` "Launch Date" (the dialog is an iframe — `find`/`read_page` see into it)
     and use `form_input` on that ref with `YYYY-MM-DD`. If `form_input` doesn't stick, try JS in
     the dialog frame: set the input's `.value = 'YYYY-MM-DD'` and dispatch `input` and `change`
     events. Take a screenshot and confirm the date shows before clicking Create.
     **What worked (Timeless Way, 2026-09-30):** a single typed string didn't take. Clicking the date
     field and pressing the keys one at a time (month, day, year) did. Try that first.
   - **Project Type** select: set it with `form_input` the same way (T&M or Fixed Fee).
   - If the launch date truly can't be set in the dialog, stop and ask the user to enter it in
     the dialog themselves before you click Create. Don't create the file and patch B15 later.
6. Click **Create Project File**, wait ~60s for "Success!", then click **Open Project Now**.
7. Capture the new planner URL from the tab info.
8. **Check and fix what the dialog doesn't set** (see Browser Automation Notes for the cell-edit
   method). Rows 7–24 are a collapsed group — expand it (the `+` left of row 6; click OK on the
   "Heads up" protection warning) before editing or reading them.
   - Verify `dateLaunch` (B15) shows the launch date and `weekOffset` (G28) is set. If the chart
     shows "PLEASE ENTER -1 IN CELL G28" or similar, the date didn't go in through the dialog —
     tell the user; don't hand-patch.
   - Named range `weeksInProject` (B14) must equal the agreement's duration in weeks. The
     dialog's **Duration (Weeks)** field sets it — always fill that field — and fix B14 if it
     doesn't match (e.g. the duration changed, or the field was left blank).
   - Also check `engineeringBudget` (B12) and `materialsBudget` (B13) match the agreement.
   - Named range `TPLName` (Sheet1 B8) — defaults to "TPLName"; set it to the TPL's first name
     as used in the __SUMMARY sheet's TPL column (e.g. "Mason", "Damien", "Niall").
   - **Approve the planner's own IMPORTRANGE links: Sheet1 `J1:L1`** ("Sheets Access" row; each
     shows `#REF!` until approved, and row 4 then reads "Approve Access Above"). Hover each
     `#REF!` cell and click **Allow access** until all three read TRUE. The cells sit to the right
     of the frozen columns, so use a wide viewport (Browser Automation Notes).
9. **Load the Baseline from the proposal's fee table** (Baseline Plan, rows ~36–44; one row per
   rate/role, week columns start where row 28 shows week `1`, i.e. the launch week):
   - Map each proposal line to the planner row with the same rate and the closest role
     (e.g. "Senior Mechanical Engineer $250" → `Sr PD` $250; "Principal / Exec $300" → `PR Exec`).
     If no row matches the rate, ask the user.
   - Enter the proposal's avg hrs/wk in each week column for that line's weeks, in sequence
     (e.g. 105 hrs/wk × 2 wks then 20 hrs/wk × 4 wks → 105,105,20,20,20,20).
     Use **full weeks even for a mid-week launch**. Don't pro-rate week 1 or add a partial final week
     (Mason, 2026-09-30).
   - Rows 34–35 above the roles are the **Hours** and **Rate | Name** header rows. Never write into or move them.
   - Leave the other role rows as they are. Only rows with hours count as "used": they become the Harvest
     tasks, and the Harvest Create step moves them to the top of the baseline (Step 3.5).
   - **Verify:** D59 (Weekly Baseline Plan total) must equal the proposal's Engineering Subtotal
     and D58 the total hours. If not, stop and show the user the difference.
   - Estimated Forecast staffing (names) only with names from the user. Never assign
     contractors without the user confirming Giles approved.

After creation, verify the planner is in the Budget Forecast Tool folder (`16b85a8ykDu4tPUDr7sttPuGrw_-zj_om`)
by checking its metadata with `get_file_metadata`. If it was created elsewhere, tell the user to
move it to the Budget Forecast Tool folder.

Save the resulting planner URL — add it to the Notion project page links.

**Note**: The generated planner is named `{Client} | {Project Name} - Project Planner`.
Do not rename it manually — use the **Planner → Update File Name** menu option if a rename is needed.

**Important**: Remind the user:
- Do NOT add this on a Monday before Harvest approval is complete
- Unclick the BD checkbox (Cell F4) — this activates the planner for revenue forecasting.
  **Only at real launch.** In BD mode, F4 stays checked (see Important Context).
- Load staff in the Baseline and Estimated Forecast sections

### 3a-2. Add the Planner to the __SUMMARY Forecast Sheet

**Sheet steps on their own.** When asked only to add a planner to __SUMMARY or to allow access in DATA
STACK (the SpannerOS launch checklist copies a prompt for each), do this section and/or the DATA STACK
step in 3f and nothing else: no Notion, Drive, Harvest or other launch steps. Ask for the planner link if
it wasn't given. __SUMMARY comes first, because DATA STACK reads its list from it.

Add the new planner to **__SUMMARY Spanner Forecast / Budget Report Calculator**
(`1nLjHU0WUh-fYUA_Xvm61izUDFpG6TN8gN4Dpw1A4s1o`, tab **Combine**, gid `1287641798`).

- **Check it isn't there already:** read `Combine!B2:B47` for the planner's spreadsheet ID. If found, use
  that row and add nothing.
- Put the planner URL in the first empty cell of the **ProjectURLs** named range (`Combine!B2:B47`),
  after telling the user which row and getting a yes.
  Every other column in that row is a pre-filled formula — do not touch them.
- Do not add rows beyond row 47 (formulas in BC2 depend on the range).
- After entering the URL, column C shows `#REF!` until the IMPORTRANGE link is approved: hover
  that cell, ask the user, then click **Allow access** (ask every time). Within a few seconds the row fills in (#, client, project).
- Verify by reading `Combine!A{row}` / the rendered row.

### 3b. Generate Exec Summary Deck from the Project Planner

**The ONLY supported way to create the Exec Summary deck is the planner's built-in
Apps Script function — never copy a template deck.** The script creates the deck with all
charts and tables already linked to the planner data; no manual linking is needed afterward.

**Destination folder:** The exec summary is saved to the **00__Exec_Summaries** folder.
- Folder ID: `1h8PP0G6uEZ2PFbbRVN9_g29XvyPCEGx3`

**Process:**
1. Open the Project Planner spreadsheet (created in Step 3a) with the browser tool
2. Wait for the custom menus to load (look for "Planner" in the menu bar)
3. If the "Run Authorization" button is visible, click it first and complete the OAuth flow
4. Run **Planner** menu → **📊 Generate Exec Summary Deck** (not the "(Sandbox)" variant) —
   real clicks on the custom menu don't work; use the JS menu method in Browser Automation Notes.
   **Before pressing Return, read the highlighted item's text** (`.goog-menuitem-highlight`) and
   confirm it contains no "Sandbox". The Timeless Way run (2026-09-30) ran the Sandbox item anyway.
   If the Sandbox deck gets made, tell the user and let them decide whether to keep or replace it.
   Don't regenerate on your own.
5. Wait ~60s ("Building Deck" toast) — it creates a new Google Slides deck automatically
6. The new deck opens in a new tab; capture its URL and file ID from the tab info

After creation, verify the deck is in the 00__Exec_Summaries folder (`1h8PP0G6uEZ2PFbbRVN9_g29XvyPCEGx3`)
by checking its metadata with `get_file_metadata`. If it was created elsewhere, tell the user to
move it to the 00__Exec_Summaries folder.

Save the resulting deck URL and **file ID** (needed for the shortcut in Step 3c) — add the URL
to the Notion project page links.

**Note**: The generated deck is named `{Client} | {Project Name} - Project Exec Summary`
and is linked to pull data from the planner. Do not rename or move it. For subsequent data
refreshes, use **Planner → Update Exec Summary Deck** — never regenerate or re-link manually.

### 3c. Create Project Google Drive Folder (Copy from Template)

The project folder must be **copied from the template folder**, including all subfolders and
any documents inside them.

- **Studio > Projects folder ID:** `1lxV05VC_OR_Wcfmnosnr5xRGJQCrwu0q`
- **Template Folder Sample ID:** `10-q0XVsZvvjgCnElVAij_Dx4Ns4OHyB4`

**Process:**

1. **Create the top-level project folder:**
   Use `create_file` with:
   - `title`: `{Client} - {Project Name}`
   - `mimeType`: `application/vnd.google-apps.folder`
   - `parentId`: `1lxV05VC_OR_Wcfmnosnr5xRGJQCrwu0q`
   
   Save the new folder's ID — this is the `projectFolderId`.

2. **Recursively copy the template folder structure:**
   Walk the template folder tree and recreate it inside the new project folder. Use this
   recursive procedure:
   
   ```
   function copyFolderContents(templateFolderId, destinationFolderId):
     List all children of templateFolderId using search_files with parentId query
     For each child:
       If child is a folder (mimeType = application/vnd.google-apps.folder):
         Create a new folder with the same title inside destinationFolderId
         Recursively call copyFolderContents(child.id, newFolder.id)
       If child is a file (any other mimeType, including shortcuts):
         Use copy_file to copy the file with parentId = destinationFolderId
         and title = child.title (to avoid the default "Copy of" prefix)
   ```
   
   Start by calling: `copyFolderContents("10-q0XVsZvvjgCnElVAij_Dx4Ns4OHyB4", projectFolderId)`

3. **Create shortcuts in Program_Management (via the Drive website):**
   The Drive MCP can't create shortcuts, so do it in the browser:
   1. Open the folder holding the source file (for the deck: 00__Exec_Summaries,
      `https://drive.google.com/drive/folders/1h8PP0G6uEZ2PFbbRVN9_g29XvyPCEGx3`).
   2. `find` the file name, click it to select, then right-click the row → **Organize** →
      **Add shortcut** (hover Organize first; find "Add shortcut" to get its ref).
   3. In the dialog, the new project folder often is NOT under **Suggested**, and typing a
      folder name into the dialog's search doesn't work. What works: click the search icon, click
      the "Search folders or paste URL" field, `type` the **Program_Management folder's URL**
      (`https://drive.google.com/drive/folders/<id>`), press Return, click the one result, then
      click **Add**. A "Adding shortcut…" toast confirms.
   4. Verify with `search_files` (`parentId = '<Program_Management id>' and mimeType =
      'application/vnd.google-apps.shortcut'`); the result's `shortcutDetails.targetFileId` must be the file you meant.
   Do this for the Exec Summary deck, for the signed agreement once it's archived (3e), and for the checklist's
   **BD proposal folder** shortcut (the client's `{Client} - BD` folder in BD Proposals → the project folder).
   **Not through the local file system** (tested 2026-11-13): `ln -s` inside the synced folder uploads a plain file of
   type `inode/symlink`, not a Drive shortcut (the symlinks Drive shows for real shortcuts are one-way). Remove any
   such test file. Use the Drive website, preferably in Claude in Chrome once the user is signed in to Google.
   **If the Drive menus won't work in the browser pane**, don't keep trying. On Hexla (2026-11-11) the right-click
   menu opened half off-screen in the narrow pane, **Organize** wouldn't open by hover or click, Shift+Z and the
   menu's Ctrl+⌘+R did nothing, and viewport emulation stopped menus opening at all. The Drive MCP can't make
   shortcuts (`create_file` has no shortcut target). Give the user three clicks (right-click the source → Organize →
   Add shortcut → pick or paste the destination folder's URL), then verify with step 4.

Save the project folder URL — add it to the Notion project page links.

### 3d. Create External Shared Drive (if client uses Gmail)

If the client uses Gmail, create an external shared Google Drive folder. If none of the client contacts use Gmail
or Google Workspace, tick the external drive and its three sub-items N/A (in Notion and Forge) and say why:
"client contacts aren't on Gmail; reopen if the client asks for a shared folder".
- `title`: `{CLIENT_NAME} | Spanner`
- `mimeType`: `application/vnd.google-apps.folder`

**Remind the user**:
- Set TPL permissions to Manager on the shared drive
- Ensure at least one or two other Spanner people have full rights

### 3e. Archive Signed Agreement

Ask the user for the fully signed agreement (Drive link or file). If they provide it:
- `copy_file` it into the Signed Agreements folder `1WdX33ToNSkRoIt5imdimEuKEHpCFmCS3` with
  title `Spanner_{Client}_{Project}_Proposal_Fully_Signed_YYMMDD` (YYMMDD = signing date). If the client already
  has a subfolder there (e.g. `Hexla (AlphaCor Agreement)`, `AlphaCor`), put it in that subfolder.
- Paste its link on the Forge checklist's "Link the signed agreement" item (Step 3.7): that fills the program's
  `proposal` link too. On signature, run the Forge `won` step with this link as the evidence.
- Add a shortcut to it in the project's Program_Management folder (3c step 3)
- Add the link to the Notion project page and check off the Agreement items
If no agreement is available yet, leave it on the punch list.

### 3f. Company Lists (shared resources)

These three updates are approved (Mason Curry, 2026-09-28) for every launch run, **including test
runs** (client "Sandbox"). They are company-wide files, so:
- Before writing, show the user exactly what will be added and where (one short list).
- On a test run, mark each entry so it's easy to clean up: append ` (TEST)` to the program
  name, and put `TEST entry - delete` in the case-study Notes column (J).
- If the session's permission system blocks the write, stop and tell the user which file and
  what was blocked — don't retry another way. Say exactly what state the file was left in
  (e.g. an inserted but empty row).

1. **Future case studies list** (`1BLZsjKLweZF1T22vuhEq-zr7wqBMRnieVwTYllqaeCU`, Sheet1).
   Rows are alphabetical by Client (col B). Columns: A Priority, B Client, C TPL,
   D Calendar Year, E On SpannerPD Website, F Program(s), G Public Link, H Client ask,
   I What we did, J Notes, K Collateral located.
   - **Insert one row at the client's alphabetical spot** (proven on Hexla, 2026-11-11, through the Sheets MCP).
     Read col B (`get_values Sheet1!B1:B300`) to find the rows the client falls between, insert one row there with
     `insert_dimension` (Sheet1 is `sheetId` 0; `startIndex` = row − 1, `inheritFromBefore: true`), then write
     B..H with `update_values`. The row sits inside the sheet's sorted filter range (rows 3–263), so nothing else
     moves. Don't append-and-re-sort: re-sorting reorders a shared sheet other people work in.
     **Don't use `append_values` on this sheet** (Skylight, 2026-11-13): with range `Sheet1!A3` it wrote into the blank
     spacer row 4, and moving the row afterwards left an extra blank row to delete.
   - Fill B (client), C (TPL first name), D (launch year), F (project name); H if the
     proposal summary is available; J only for test runs. Leave the rest blank.
   - Read the row back with its neighbors above and below, and confirm every cell landed.
2. **Project rate tracker** (Notion `448dc1dfe5c64845904daf600a34eeb6`, "Rates for Active
   Programs"). Add one line with the program name under **# Fixed Fee Programs** or the
   current **# T/M … Rates** heading, in alphabetical position, matching the existing style
   (e.g. "Feno - HW V2 Def/Arch Sprint"). Note any non-standard rate the user mentions.
3. **DATA STACK Allow Access** (`1dfJ0J06Vcj9d1CY4Hv4WTpEcJr_JCzAgmGBiwG_TlUM`, tab **AccessTab**,
   gid `1900729131`). Do 3a-2 first. Find the row whose column B holds the planner's spreadsheet ID (the same
   row number as in __SUMMARY `Combine`; B comes from there, so type nothing). Column D of that row shows
   `#REF!` until approved: hover it, ask the user, then click **Allow access**. Done when D shows the client
   name. If other rows show `#REF!`, tell the user which and leave them alone.

Status as of v1.7.1 (2026-09-28 Sandbox-Mason run): the case-study row fill, the rate-tracker
line, DATA STACK Allow access and __SUMMARY Allow access are all proven. Inserting the case-study row at its
alphabetical spot is proven too (Hexla, 2026-11-11); append-then-sort is retired.

---

## Step 3.5: Harvest Setup (script creates, Claude prepares and verifies)

Harvest is created by the **ProjectMaster Provision script** from the planner, never by hand-duplicating
the template and never by Claude writing projects directly. Claude prepares the inputs and checks the result
with the **Harvest MCP** (read tools + draft invoices). The user clicks **Create**.

**One-time setup (already done 2026-09-29; don't repeat):** the library holds the Harvest OAuth app
(ID/secret/redirect in Script Properties, set via the Provision menu's admin prompts), and the
"Harvest OAuth callback" web-app deployment. Each user connects once via Development WIP → 🔐 Authorize Harvest.
Planners need `userinfo.email` in their manifest and the three stubs (`showHarvestProvisionDialog`,
`harvest_provisionPreview`, `harvest_provisionConfirm`). The live template has had them since
**2026-09-30**. The 09-29 commit never reached the live template, so planners copied before then lack them.
If the menu item errors `Script function not found: showHarvestProvisionDialog`, the planner is one of
those. Stop the Harvest step and ask the user for the planner's bound **Script ID** (Extensions → Apps
Script → ⚙️ Project Settings). The stubs are added from Claude Code with clasp, never from this run.
Then continue with the rest of the checklist.

### 3.5a Write the agreement facts into the planner
Extract from the signed agreement (header table + Program Fees table) and the PO, then write the JSON into the
planner's **Harvest Setup** tab, cell **A3** (create the tab if missing; A1 = label). The user never pastes it.
Shape (Gigamon example in `spanner-apps-script/_fixtures/harvest-provision/gigamon_agreement.json`):
`{title, date, signed, type, engBudget, materialsEst, depositEng, depositMat, netDays, billing, weeks, link,
fees:[{role, hrsWk, rate, weeks}], po:{number, date, netDays, link}}`
- `signed`: leave null if the agreement has no date — the script uses the PO date.
- `depositEng`/`depositMat`: from the agreement header ("Deposit $38,950 ($38,950 eng + $0 materials)").
- Writing it (browser): if the tab is missing, click **＋** (bottom-left) to add a sheet, rename it `Harvest Setup`
  (right-click the tab → Rename), then put the one-line JSON in A3 with the name-box cell method (Browser Automation
  Notes). Read it back. If writing fails, the dialog also has the box — give the user the JSON in chat as a last resort.
- Script-side (not yet proven live, 2026-09-29): the dialog loads A3, and Create saves the box back to A3.

### 3.5b Check with the Harvest MCP before Create
- `list_clients` / `list_projects` — client exists? project already exists (don't duplicate)?
- `list_project_assignments` on the template (HOURLY `25028609`, INTERVAL `27125057`; test copies
  `49282400` / `49282410` when `HARVEST_USE_TEST_COPY=true`) — tasks, rates, team.

### 3.5c User runs the preview and Create
Planner → Development WIP → **🌾 Provision Harvest Project (preview)…**. The preview loads the Harvest Setup JSON.
The user checks it, ticks any 🛑 acknowledgement (e.g. agreement Net 30 vs PO Net 45), and clicks **Create in Harvest**.
What the script does:
- Creates the project from the template (T&M, bill by task, cost budget = engineering budget, dates, notes filled
  from the agreement/PO), and copies the template team (all flagged manager).
- **Tasks = only baseline roles with hours** (plus their `NB - ` task). Role → task map: Sr PD / Senior Mechanical
  Engineer → Sr. Product Development; SR EE / SR FW → Sr. Product Development - EE/FW; PR Exec / PR ME / PR EE /
  Principal / Exec → Principal; TPL → Technical Program Lead; PD → Product Development; CTO → CTO.
  Harvest's auto-added default tasks and all unused roles are removed.
- Writes the Harvest ID to B10 and **moves the baseline rows with hours to the top** (unused rows stay below, unchanged).
  Only columns that are plain values in every baseline row move; a column mixing formulas and values stops the sort.
  The two header rows (34 **Hours**, 35 **Rate | Name**) never move. On the first real run (Timeless Way,
  2026-09-30) they were sorted down to rows 37–38; that was fixed in the library the same day.
  **After Create, check that rows 34–35 still read Hours / Rate | Name** and the used roles start at row 36.
  If they don't, tell the user; don't re-sort by hand.

### 3.5d Verify, then finish
- `list_project_assignments` (tasks + users) and `get_project_budget` on the new ID; compare to the preview.
- Compare `list_projects` `starts_on`/`ends_on` with the agreed launch and end dates. On Timeless Way,
  Harvest ended Oct 26 while the agreed date was Oct 30. Flag any difference; the user fixes it in Harvest.
  **Also compare the planner's Launch Date (B15) and week offset (G28) and Harvest's `starts_on` with the real kickoff.**
  When kickoff slips after signing (Skylight Buddy: planner and Harvest said Nov 9, launch moved to Nov 16), the planner
  date is Claude's to update in the browser (Step 3a, name-box method); Harvest's dates are the user's.
- Remove any stray task with `remove_task_from_project` only if the user approves.
- Add the Harvest link to the Notion project page; check off the Harvest items on the checklist.
- Invoice values (PO number, due-date terms) are **manual in Harvest** — the API can't set them. Put the paste-ready
  values in the checklist's Harvest item (code blocks).

## Step 3.6: SpannerOS Project (prod, after Harvest Create)

SpannerOS gets the project **from Harvest**; nobody types it in. The planner repo's importer has a
single-project mode that creates the client (if it's new), the project (linked by `harvest_project_id`,
with the display ID `{CODE}-NNN` assigned by a database trigger) and its role slots. After that, the
scheduled Harvest sync brings in hours on its own. That sync only runs the `time` leg and never creates
projects, so this step is the only way a new project gets in.

**Database refs (corrected 2026-10-29, after go-live):** **prod = `cutkctzmojpgbwtoaiic`**, staging =
`jhtdnvmuaiibgduclsif`, `lyerknxfxesoecmpipip` is abandoned (never write to it). Real launches go to
**prod**. Prod writes happen only when Mason says so in this session (he did for Blonglo, 2026-10-29) and
only through a script he confirms: write `scripts/prod-<project>-launch.sh` with a dry run by default and
one y/N before any write. Never use the service-role
key outside that script's own shell. Test runs (client Sandbox) still go to staging with `.env.staging.local`.
**Launch script contract (2026-11-04, Meditimer):** argument order never matters: an optional step name
(`forge|program|fix`), `--commit`, `--yes`; anything else stops the script. No `--commit` = dry run.
`--commit` alone asks y/N on a terminal and refuses (writes nothing) when there's no terminal. `--commit --yes`
answers its own prompts. Copy the arg loop and `ask()` from `scripts/prod-meditimer-launch.sh`.
**Who runs it:**
- **Claude Code (preferred):** Claude runs the dry run itself and shows Mason the key lines. It runs
  `--commit --yes` only after Mason says to commit **that step** in chat; a "go ahead" for an earlier step
  doesn't carry over. Each run is one step; never chain two commits in one command.
- **Cowork:** the shell can't reach Harvest or Supabase (see Network), so hand Mason the command block and he
  runs it in Terminal without `--yes` and types `y`.
- **Dry runs are Claude's.** Claude Code runs any launch script's dry run by itself, any time, with no ask: a dry run
  writes nothing (Mason, 2026-11-13). Only `--commit` waits for Mason's word.
- **Migration runners** (`scripts/live-*.sh` in spanner-planner): when Mason asks in chat ("commit on staging",
  "prod"), Claude Code may run them itself: dry run first, then `--commit`, then read the catalog back with
  `db-read.sh`. A runner that refuses `--yes` on prod and always asks y/N (e.g. `live-119.sh`) stays Mason's:
  never pipe a `y` into it. Check whether another session already applied it first (`--verify-only` writes nothing).
Don't use the app's **New project** form: it creates the row without the
Harvest link. (Proven paths: Sandbox-Mason Harvest `49283299` → `SAN-001`, staging; Blonglo Harvest `49526563` → `AABP-001`, prod, 2026-10-29.)

**Needs:** `~/Developer/spanner-planner` as a connected folder (request it if missing) with its
`.env.local` (prod) or `.env.staging.local` (test runs), plus `scripts/db-read.sh --prod|--staging` for read-only checks. Needs from earlier steps: `HARVEST_PROJECT_ID` (3.5d),
the planner's spreadsheet ID (3a), the TPL's email, the current phase, the PO number, and the payment terms the
user accepted in the Provision preview.

### 3.6a Pre-check (read-only: `scripts/db-read.sh --prod "<one statement>"`)
```sql
select p.id, p.display_id, p.name, c.name as client, c.code
from projects p join clients c on c.id = p.client_id
where p.harvest_project_id = {HARVEST_PROJECT_ID};
```
If a row comes back, the project is already in SpannerOS: skip to 3.6d.

### 3.6b Dry run (in the repo; writes nothing)
```bash
cd ~/Developer/spanner-planner
set -a; . ./.env.local; set +a          # prod; use .env.staging.local for test runs
case "$NEXT_PUBLIC_SUPABASE_URL" in *cutkctzmojpgbwtoaiic*) ;; *) echo "REFUSING: env is not prod"; exit 1;; esac
npm run sync:harvest -- --legs=clients,projects,assignments --harvest-project={HARVEST_PROJECT_ID}
```
Always keep the `case` guard (swap the ref when targeting staging). The Harvest token is Mason's, so the run goes through his terminal. Read the output:
- The `single project:` lines must name this client and project, with the project `new`.
- Any `⚠ link` / `✗ ambiguous` line, flagged budget, unmatched task or **new client** means stop and show the user.
- **New client:** the client code is **generic, assigned by the database**: the next unused four-letter code
  counting up from AAAA (migration 102; Mason, 2026-10-26). **Never suggest, approve or pick a code**, and
  don't ask Mason for one. Leave `approved_code` blank in the codes CSV (or set it to the next free
  generic code, e.g. AABP) and pass `--codes-file`. The importer's mnemonic suggestion (BLO, TIM) is
  ignored. (Mistake 2026-10-29: Blonglo got BLNG, fixed to AABP before any project existed.)
- **A new client needs two commits:** first `--legs=clients --commit`, then a projects dry run to regenerate
  `scripts/output/harvest-project-budgets.csv`, copy it, then `--legs=projects,assignments --commit
  --budgets-file=<copy>`. One commit skips the project ("not in the approved budgets CSV").
  Handle a flagged task the same way (`--tasks-file`, see `npm run sync:harvest -- --help`).
- **An existing client linked by name needs the same two commits.** When the client already exists in
  SpannerOS without a `harvest_client_id` (e.g. a Forge client renamed before the import), the dry run shows
  `link` for the client but skips the project ("client not imported") until `--legs=clients --commit
  --codes-file=<copy>` has run. Put both commits in the launch script with an `ask` between them
  (Meditimer, 2026-11-04: `scripts/prod-meditimer-launch.sh`).
- Always invoke launch scripts as `bash scripts/<name>.sh`: the executable bit can be lost when Claude
  edits the file through the bridge ("permission denied").

**Network:** as of 2026-09-29 the Cowork shell can't reach `api.harvestapp.com` or `*.supabase.co`
(HTTP 000). Claude Code runs on Mason's Mac and can. In Cowork, if the run fails on the network, don't work
around it: give the user the exact command block to paste into Terminal on their Mac, and continue from the
output they paste back.

### 3.6c Commit, only after the user says yes
Same command block with `--commit` added, plus any approved `--*-file` flags. Show the user the
counts it reports.

### 3.6d Fill the fields the importer leaves blank (one row, inside the launch script)
Show the user the values first. Put the update in the launch script (a small tsx script is fine; Blonglo used
`scripts/blonglo-fill-fields.ts`) so it runs against **the one project id** from 3.6a/3.6f, never a broader `where`:
```sql
update projects set
  tpl_user_id = (select id from users where lower(email) = lower('{TPL_EMAIL}') and is_active),
  phase = '{CURRENT_PHASE}',
  po_number = '{PO_NUMBER}',
  payment_terms_days = {NET_DAYS}
where id = '{SPANNEROS_PROJECT_UUID}' and harvest_project_id = {HARVEST_PROJECT_ID}
returning display_id, tpl_user_id, phase, po_number, payment_terms_days;
```
- Exactly one row must come back, and `tpl_user_id` must not be null. If the TPL isn't found, leave the
  column unset and tell the user.
- Only these four columns. Nothing else on `projects`, and no other table.
- TPL and payment terms must **match the planner**, because planner sync (3.6e) treats the sheet as the winner.
- Use the payment terms the user accepted in the Provision preview (for example, PO Net 45 over agreement Net 30).

### 3.6e Register the planner for planner sync
The two-way planner ⇄ SpannerOS sync covers only the planners listed in `scripts/input/planner-sync.json`
(gitignored, local). Add
`{ "docId": "{PLANNER_SPREADSHEET_ID}", "note": "{Client} | {Project} ({DISPLAY_ID})", "enabled": true }`
to `planners` with a python read-modify-write. Skip it if the docId is already there. If the file is missing,
tell the user; don't create it. Then run a dry run: `npm run sync:planners -- --project={DISPLAY_ID}`
(use the same network fallback as 3.6b). The 2-hour timer commits on its own. Run `--commit` now only if the user asks.

### 3.6f Verify (`scripts/db-read.sh --prod`, one statement per call)
```sql
select p.id, p.display_id, p.name, c.code, p.harvest_project_id, p.agreement_type, p.status,
       u.email as tpl, p.phase, p.po_number, p.payment_terms_days,
       b.engineering_budget, b.launch_date, b.total_weeks,
       (select count(*) from project_billing_roles r where r.project_id = p.id and r.is_active) as roles
from projects p join clients c on c.id = p.client_id
left join users u on u.id = p.tpl_user_id
left join project_budgets b on b.project_id = p.id
where p.harvest_project_id = {HARVEST_PROJECT_ID};
```
Compare the roles with the Harvest tasks from 3.5d. Save `DISPLAY_ID`, put `SpannerOS (prod): {DISPLAY_ID}` (staging for test runs)
on the Notion project page (Step 7), and check off the item if the checklist has one.

### 3.6g Fill the program links (SpannerOS `project_links`, same launch script)
The project's link strip takes kinds `notion`, `slack`, `drive`, `external_drive`, `proposal`, `exec_deck`, `planner`,
`shared_tools` (Harvest is not a kind; it is attached by `harvest_project_id`). After Steps 2-5 exist, upsert the
ones with a real URL, **only where that kind has no URL yet**: `notion` = project page, `slack` = internal channel,
`drive` = project Drive folder, `planner`, `exec_deck`, `proposal` = archived signed agreement, `external_drive` and
`shared_tools` if created. Skip any "add link here" placeholder. (Blonglo used `scripts/blonglo-links.ts`; the pattern
is `scripts/load-program-links-261014.sql`.) Verify with `db-read.sh` on `project_links`.

**The `notion` and `drive` links are required, not optional** (Mason, 2026-11-04; spec WF-31). SpannerOS deliverable cards link first to **this program's own copy** of each kit item: its Notion page and databases (the PRD database, the Phase 0 and Phase 1 checklists, action items, EIL) and its Drive files (e.g. the tactical plan in `Program_Management`). The app resolves those copies from the program's `notion` page and `drive` folder links by title, replacing the kit's `[Client] | [Project] |` prefix, and falls back to the master template with a "link a file" button. So: fill both links on every launch, keep the kit's page and file titles unchanged apart from the prefix, and report any kit item you renamed or skipped in the punch list. Never link one program's pages from another program, and never use a live program's page as a template source; masters are the PD Wiki process pages, Google Docs Templates and the `_Template_ [Client] | [Project] | New Program Starter Kit` page.

On **test runs**, the Sandbox variant imports as its own client (Sandbox-Mason → `SAN`). Add its
SpannerOS rows to the cleanup list. Deleting them is the user's call; Claude never deletes them.

---

## Step 3.7: Forge Deal and the Forge Launch Checklist (prod)

Forge is SpannerOS's pipeline. Every launch has a **deal** there, and since 2026-11-11 the deal carries the
**F4 launch checklist**: the same BD to PD checklist as Notion, kept in step with it, on prod. Claude reads prod
with `db-read.sh --prod`; writes go through a small launch script with the same contract as Step 3.6
(dry run by default, `--commit`, `--yes` only after Mason says "commit" for that step).

### 3.7a Find the deal
1. Prod (`db-read.sh --prod`, one statement each):
   `select d.id, d.name, d.stage, d.project_id, c.code from deals d left join clients c on c.id = d.client_id
   where c.code = '{CODE}' or d.name ilike '%{project word}%';`
   Imported Trial deals are keyed `source = 'manual'` + `source_record_id = '<Trial doc id>'` (unique).
2. Not on prod? It may only be in the **Forge Trial** (Arne's page, created after the October import). Ask Mason
   for the Forge Trial link, then read its `deals` collection with `ArtifactData` (`action: list`, `out_dir` set)
   and open the doc for this deal (doc id e.g. `alphacor-mogen`). Its fields: `client`, `project`, `owner`, `cp`
   (latest checkpoint), `dates` (per checkpoint), `contacts`, `evidence[]`, `next`, `notes`, `channel`/`channelId`,
   `hist`. The Trial is someone else's data: read only, never write to it.

### 3.7b Create or fill the deal (launch script, step `deal`)
Write `scripts/{client}-forge-deal.ts` + `scripts/prod-{client}-forge.sh` in `~/Developer/spanner-planner`, copying
the Hexla MoGen pair (`scripts/hexla-mogen-forge-deal.ts`, `scripts/prod-hexla-mogen-forge.sh`; Meditimer's
`scripts/meditimer-forge-update.ts` for an existing deal). The `deal` step refuses if a deal already exists and writes:
- `deals`: `source 'manual'`, `source_record_id` = Trial doc id, `client_id` (the **paying** client), `project_id` = the
  SpannerOS program (one deal per program), `name` `{Client} | {Project}`, `stage` from the latest checkpoint's
  `maps_to`, `value` = engineering budget, `owner_user_id` (BD DRI), `engagement_type`, `expected_start/close`,
  `ball_in_court`, `next_step`, `scan_notes`, `slack_channel(_id)` = the private BD channel, `launch_list 'full'`.
- `deal_checkpoints`: every checkpoint up to the latest, in order (`lead, call, qdm, sdef, psent, gah, agr`); a
  missing date takes the next known date, as the Trial importer does. **BD mode stops at Agreement Sent (`agr`).**
- `deal_stage_history`: **one row per checkpoint when its date is known** (`raw_to_stage` `{key} (Forge Trial)` or
  `{key} (imported)`, `changed_at` that date at 12:00 UTC, `from_stage`/`to_stage` as the importer writes them: `gah`
  and `agr` are `proposal` > `proposal`, `cwon` is `proposal` > `won`). When a checkpoint has **no known date**, write a
  single row for the furthest checkpoint you do know, name the undated one in its `raw_to_stage` (e.g. `agr (Forge
  Trial; Proposal Approved undated)`), and never date a row "now" (Mason, 2026-11-13). Then `deal_contacts`, `deal_evidence` (the Trial's evidence plus the BD
  brief and signing news, newest last, each with its link), `deal_agreement_summaries` from the agreement: type,
  fee + fee note (the fee table), status, schedule, payment, terms, program ref, `facts[]`, `open_items[]`
  (unsigned, NDA not found, no PO, deposit not drafted).
Dry run, show Mason the key lines, commit on his word, then read it back.

**An existing deal that is stale** (Skylight Buddy, 2026-11-13: the program existed and the deal sat at Proposal with
no value while the Trial said Closed Won): don't recreate it. Re-read the Trial's `deals/{doc}` and write an update
script (worked example: `scripts/skylight-buddy-deal-261113.ts` + `scripts/prod-skylight-buddy-deal.sh`) that, for that one deal
only, adds the missing checkpoints and their history rows, patches the deal facts and `next_step`, inserts the agreement
summary if none, inserts evidence prod lacks (match on `summary` or `source_record_id`) and inserts launch ticks that
aren't already set. Never change the owner, the Slack channel or the program link in that script.

### 3.7c The Forge launch checklist
- It opens at Closed Won, or **earlier on request** (BD mode: "start the launch checklist" on the deal page). It
  gates Launch Checklist Complete: every item done or N/A.
- **Tick it in step with Notion.** Write the states through the script's checklist step (`na` in the Hexla script:
  a `NA_KEYS` list and a `DONE_KEYS` list, upserted to `deal_launch_items`), or the user clicks them on the deal page.
  Don't tick items SpannerOS derives: `program` (deal linked), link items whose program link exists, `hv_link`
  (program on Harvest).
- **Link items take the link on the item** (bd_018). Paste it on the deal page, or call
  `set_deal_launch_link(deal, key, url, kind)`: a program link kind is written to the program's link strip and the
  item ticks; Harvest and the external Slack channel stay on the item (`deal_launch_items.link_url`) for Step 7.
- Item map, Notion → Forge key:

| Notion checklist item | Forge key |
|---|---|
| Tag the opportunity as Won · bookings sheet · referral · win email/post | `hs_won` · `bookings` · `referral` · `win_email` |
| Rate tracker · future case studies | `rate_tracker` · `case_list` |
| Archive the signed agreement · add its link · MSA | `agr_archive` · `agr_link` · `msa` |
| Project Tracker · BD DRI/TPL/Buddy · TPL DTO pick · project info | `tracker` · `people` · `dto_tpl` · `facts` |
| Create planner · link it · baseline · forecast as Pending · TPL named | `pl_create` · `pl_link` · `pl_baseline` · `pl_forecast` · `pl_tpl` |
| Discuss assignments · loop Giles on contractors · assign/load staff | `pl_assign_talk` · `pl_contractors` · `pl_staff` |
| `__SUMMARY` · DATA STACK · contractor forecast to Karina · untick BD · drop [BD] | `pl_summary` · `pl_datastack` · `pl_ctr_forecast` · `pl_bd_untick` · `pl_bd_prefix` |
| Harvest set up · FF payment plan · subbed contractors · Harvest link · Harvest ID | `hv_setup` · `hv_ff_plan` · `hv_subs` · `hv_link` · `hv_id` |
| Draft deposit invoice · review it · Karina sends | `inv_draft` · `inv_review` · `inv_send` |
| Drive folder · template copy · its link · agreement shortcut · BD folder shortcut | `dr_create` · `dr_template` · `dr_link` · `dr_agr` · `dr_bd` |
| External drive · its link · TPL manager · two more people | `dr_ext` · `dr_ext_link` · `dr_ext_mgr` · `dr_ext_two` |
| Exec deck · its link · dashboard slide | `ex_deck` · `ex_link` · `ex_dash` |
| Internal Slack · external Slack · shared tools | `sl_int` · `sl_ext` · `sl_tools` |
| Exec reviews · internal kickoff · client kickoff | `mt_exec` · `mt_internal` · `mt_client` |

  Notion's "SpannerOS" section has no Forge items (the `program` item covers it).
- **On signature** (step `won`, needs `--agreement=<signed URL>`): tick `cwon` with the agreement as evidence, stage
  `won`, ball to Spanner, agreement summary status "Fully signed", tick `agr_archive`/`agr_link`. Launch Checklist
  Complete (`chk`) is ticked in the app once every item is done or N/A; the close-out rule below still applies.

## Step 4: Slack Setup (Automated)

### 4a. Create Internal Project Channel

Create it with `slack_create_conversation` (Torence, 2026-11-04):
- **Internal project channel: public**, named for the **client only**: `{client-lowercase}` (e.g. `#meditimer`).
  Only when the client already has a channel for an earlier, unrelated program does the new one add the
  project name (Skylight is the example). Search for an existing `#{client}` channel first.
- **BD channels are the private ones** (`bd-{client}`, created by Forge). They stay as BD history and are not
  the program channel. If the client was renamed at launch (Henry Horowitz → Meditimer), check the BD channel
  name and the Forge deal's `slack_channel` agree.
- External channel (if needed): `ext-{client-lowercase}-spanner` — **must be private**.
- Test runs: internal channel private, to keep public noise down.
Creating a channel is a write in a shared app: confirm the name with the user before creating it. If the
connector or the session refuses, give the user the exact name to create manually.

### 4b. Post Launch Announcement

Once channels exist (or if the user provides the channel name), use `slack_send_message` to post
a launch announcement in the internal channel with key project details.
**BD mode:** no post and no draft. Unsent drafts block other posts in the channel.

---

## Step 5: Google Calendar Setup (Automated)

### 5a. Set Up Weekly Exec Reviews

Use `create_event` to create a recurring weekly meeting:
- `summary`: `{Client} | {Project Name} - Exec Review`
- `startTime` / `endTime`: default Monday afternoon, 30 minutes (the checklist standard); confirm
  with the user. Include a Week 1 instance.
- `recurrenceData`: `["RRULE:FREQ=WEEKLY;UNTIL={end date}T235959Z"]`
- `description`: Include links to Exec Summary deck and Project Planner
- Include a Google Meet URL: set `addGoogleMeetUrl: true`
- Add attendees as needed (TPL, Buddy, and optionally execs like Giles and Arne)

### 5b. Schedule BD-PD Internal Kickoff

Use `create_event` for a one-time meeting:
- `summary`: `{Client} | {Project Name} - BD-PD Internal Kickoff`
- `description`: "BD DRI to convey objectives, deliverables, and nuances. Full PD team mandatory."
- Ask user for date/time
- Attendees: BD DRI (mandatory), full PD team (mandatory), Giles and Arne (optional)

### 5c. Schedule Client Kickoff

Use `create_event` for a one-time meeting:
- `summary`: `{Client} | {Project Name} - Client Kickoff`
- Ask user for date/time and client attendee emails
- Attendees: PD team + client contacts, Giles and Arne (optional)

---

## Step 6: Notifications (Automated)

### 6a. Program Win Announcement (Slack #spanner-team)

The win announcement goes to **#spanner-team** (channel ID `C02PJEL2T5L`) as a Slack message —
not an email. Show the user the text and post with `slack_send_message` only after they say yes;
otherwise save it with `slack_send_message_draft` so they can send it themselves. For test runs,
always draft, never post.

Format (match the team's existing launch posts):
- Opener: `:rocket: We're launching a new {program type} program for {Client}: {one-line summary}.`
- Key dates, TPL / BD DRI / Buddy, contractors if any
- Referral bonus if applicable ($1,000 per client referral, minimum $20k eng program; paid in the
  first pay cycle after launch)
- Link to the Notion project page

**BD mode:** skip 6a entirely. Put the post text in the punch list, or schedule it only if the user asks.

### 6b-0. Draft the deposit invoice in Harvest (Harvest MCP)

After the Harvest project exists, create the launch invoice as a **draft** with `create_invoice` (drafts can't be sent
through the MCP; never send). T&M: the agreement's Deposit. FF: Payment 1.
**Tin projects have no launch invoice** — skip 6b-0 and the 6b Slack request for Tin (the Tin checklist has no Launch invoice section).
**BD mode:** skip 6b-0 and 6b too. Still put the paste-ready invoice text in the checklist for launch day.
- `client_id`: the project's client; `issue_date`: today; `payment_term`: `upon receipt` (agreement Deposit Net 0)
- `purchase_order`: the PO number
- `subject`: `Product Development and Engineering | {Project} | Launch Deposit` (prefix `[TEST] ` on test runs)
- one line item: `kind` **`Launch Deposit`**, `description` `Launch Deposit — Engineering ({pct}% of ${engBudget} estimate)`,
  `quantity` 1, `unit_price` deposit, `project_id` the new project
- `notes`: `Engineering deposit per agreement dated {date}: ${depositEng} ({pct}% of ${engBudget} engineering estimate) + ${depositMat} materials.`
  Add "Applied 50% against the first invoice and 50% against the second." **only if the agreement says so**: read
  the agreement first (Hexla's didn't). Say "No materials" when there are none, and name the PO only if there is one:
  an agreement headed "Terms for Blanket Purchase Order" means a PO may still come.
  (test runs: start with `SANDBOX TEST — DO NOT SEND.`)
- **Fixed fee, Payment 1** (Skylight Buddy, 2026-11-13: $7,200 of $12,000, Net 0, no PO): subject `Product Development and
  Engineering | {Project} | Payment 1`, line `Payment 1 — Upon fully signed agreement ({pct}% of ${fee} fixed fee)`
  with `kind` `Launch Deposit`; notes name the agreement date, the payment, and when Payment 2 is invoiced and its
  terms. No deposit-crediting sentence, since Payment 1 is not a deposit.
- The MCP **can't edit invoices**. Verify with `get_invoice`; anything wrong is fixed by the user in Harvest.
- Add a checklist item under **Launch invoice**: "Review and update the draft invoice in Harvest", with the subject,
  description, PO number and notes in `plain text` code blocks, the due date, and "Type: Launch Deposit".

### 6b. Launch Invoice Request (Slack, not email)

Since 2026-11-13 (Mason) the launch invoice request goes to Karina **by Slack**, not by email. Save it as a **Slack draft**
with `slack_send_message_draft` in the finance group DM (`C07PRU0U1GA`: Karina, Mason, Arne, Giles, Torence; add the TPL if
they aren't in it). Mason reviews and sends it himself. Don't create a Gmail draft for this.
- Mention Karina, the TPL, Arne and Giles (look up their Slack ids with `slack_search_users`).
- Say the program has launched (kickoff date) and the launch invoice needs a review in Harvest, with the **Harvest invoice link**
  (`https://spannerpd.harvestapp.com/invoices/{id}`) and the draft number from 6b-0.
- State what it is: T&M, the agreement's Deposit; FF, Payment 1 as designated in the payment schedule. Give the amount, due
  term and PO (or "no PO").
- Ask Karina to send it to the client when it looks right, and to say what she changes so the process can be updated.
  (Skylight Buddy, 2026-11-13: Mason sent exactly this; her own invoices use item type "Design & Engineering", so expect edits
  to the item type and subject.)
- Draft in Mason's voice (`mason-voice`). Leave the message alone once drafted: the tool can't edit a draft, and a second draft
  in the same channel replaces or duplicates it.

### 6c. Draft Contractor Forecast Notification (if applicable)

If the program uses contractors/partners, use `create_draft`:
- `to`: [Karina's email]
- `cc`: [Giles, Arne, Torence, Mason, and TPL]
- `subject`: `Contractor/Partner Forecast: {Client} | {Project Name}`
- `body`: "Please see the attached contractor/partner forecast hours for this program."
- **Remind the user** to attach a screenshot of the planner forecast before sending

---

## Step 7: Update Notion Project Page with All Links

After all resources are created, go back and update the project page (step 2a) with all the
generated links using `notion-update-page`:

- Project Planner link
- Exec Summary link
- Google Drive folder link
- External shared drive link (if created)
- Harvest link (`https://spannerpd.harvestapp.com/projects/{id}` after Create)
- SpannerOS display ID (`SpannerOS (prod): {DISPLAY_ID}`, Step 3.6)

**Copy links saved on the Forge checklist into Notion.** People paste links on Forge checklist items (Step 3.7c);
SpannerOS writes the program-kind ones to the program, and the rest wait on the item. On every run, read both:
`select item_key, link_url from deal_launch_items where deal_id = '{DEAL_ID}' and link_url is not null;` and
`select kind, url from project_links where project_id = '{PROJECT_ID}' and url is not null;` (`db-read.sh --prod`).
Then put each link where Notion shows it, with `notion-update-page` → `update_content`:

| Forge item / program link | Notion project page line | Notion checklist item to tick |
|---|---|---|
| `pl_create`/`pl_link` · `planner` | Internal Share Only → Budget Resource Planner | Planner → "Add link to main project Notion page" |
| `ex_deck`/`ex_link` · `exec_deck` | Internal Share Only → Exec Review Deck | Exec Summary → "Add Exec Summary link…" |
| `dr_create`/`dr_link` · `drive` | Internal Share Only → Internal Program GDrive | Project folders → "Add link to main project Notion page" |
| `sl_int` · `slack` | Internal Share Only → Slack (same line as the GDrive) | — |
| `agr_archive`/`agr_link` · `proposal` | Internal Share Only → Proposal/Agreement | Agreement → "Add link to main project Notion page" |
| `hv_link` (item link) | Internal Share Only → Harvest | Harvest → "Add Harvest link…" |
| `dr_ext`/`dr_ext_link` · `external_drive` | External Share → External Share GDrive | External drive → "Add link…" |
| `sl_ext` (item link) | External Share list (add a line) | Slack → external channel |
| `sl_tools` · `shared_tools` | External Share list (add a line) | Shared tools |

Replace an `[add link here]` placeholder or a missing link; if Notion already has a **different** link, ask which is
right instead of overwriting. Report what you copied.

---

## Step 8: Manual Steps Punch List

After completing all automated steps, present a clear punch list of remaining manual tasks.
Format this as a checklist the user can work through:

List only what's still open — drop anything Claude completed in this run.

### Must Do Now (always the user's)
- [ ] **Tag opportunity as Won** in the BD pipeline (not in BD mode)
- [ ] **Update BD Pipeline Bookings/Win sheet** with the new booking (not in BD mode)
- [ ] **BD mode:** the held items for launch day (uncheck F4, drop `[BD]`, set Agreement #, fix the Harvest notes' Proposal/Signed agreement links, win post, deposit invoice + request)
- [ ] Any Step 3e/3f item that couldn't be completed
- [ ] On test runs: list every TEST entry written (case studies row, rate tracker line, __SUMMARY row, Harvest test project and draft invoice) so the user can delete them

### Notion
- [ ] Any project database still titled `[Client] | [Project]` (only if the title-only rename failed — list by name)

### Project Planner Setup
- [ ] **__SUMMARY row and its Allow access** (3a-2), then **DATA STACK Allow access** (3f), if not done
- [ ] **Unclick BD checkbox** (Cell F4) — this activates the planner for revenue forecasting
- [ ] **Load staff** in the Baseline section (only if Claude couldn't load it from the proposal)
- [ ] **Load staff** in the Estimated Forecast section as Pending (note PR, TPL, PD, SPD roles)
- [ ] **Loop Giles in** before assigning any contractors to the program

### Harvest Setup
- [ ] **Run Planner → Development WIP → 🌾 Provision Harvest Project (preview)…** and click Create (only if not done)
- [ ] **Set Invoice values by hand** in Harvest (PO number, due-date terms) — values are in the checklist
- [ ] **Review the draft deposit invoice** in Harvest (Type = Launch Deposit) — values are in the checklist
- [ ] For Fixed Fee: confirm payment plan with BD DRI in Harvest
- [ ] Note any subbed contractors/partners and their budgets

### SpannerOS (prod)
- [ ] **Say "commit" for each launch-script step** (Claude Code runs it with `--yes`), or in Cowork run it in Terminal and type y — script from Step 3.6
- [ ] **Forge:** commit the deal step and the checklist step (Step 3.7); on signature, the `won` step with the signed agreement link
- [ ] Add the planner to `scripts/input/planner-sync.json` (only if Claude couldn't)

### Shared Tools (if applicable)
- [ ] Set up CAD sharing, whiteboard, or other shared dev tools with the client

### Drafts to Send
- [ ] **Review and send** the #spanner-team win post (if left as a Slack draft)
- [ ] **Review and send** the launch invoice request (a Slack draft in the finance group DM)
- [ ] **Review and send** the contractor forecast notification (if applicable) — attach forecast screenshot first

### Final Steps (gated — see Close-out Rule)
- [ ] Move the Launch Checklist to the "Completed" section of [Program Launch Checklists](https://www.notion.so/4eee597dc8c642078d44dbd5fe83d03a)
- [ ] Change the Project Tracker status from "Kickoff Process" to "In Progress"

---

## Step 9: Close the Loop in the BD Thread

Reply in the BD brief's Slack thread (usually in `bd-{client}`), tagging the BD DRI and TPL: a link to the Forge deal
(`https://os.spannerpd.com/forge/{DEAL_ID}`) and the program (`https://os.spannerpd.com/programs/{display-id}`),
how far the launch checklist is (rough share done or N/A), what's still open, and what to do on signature (paste the
signed agreement link on "Link the signed agreement"). Write it in Mason's voice (`mason-voice` skill), show the
text, and post only after he says so. Slack's markdown links break on a `|` inside the label: use `·` there.

---

## Execution Flow

When running this skill, follow this sequence:

0a. **Resume first** — read what already exists (Before You Start) and work only the open items
0. **Create project page** (Step 0) — Instruct user to click the Notion template button, then collect the new page URL
1. **Gather info** (Step 1) — Use AskUserQuestion in 2-3 batches
1b. **Decide launch vs. BD mode** — no signature, PO or verbal go means BD mode (Important Context). In BD mode, look for an existing [BD] planner before creating one.
2. **Search for Notion users** — Look up BD DRI, TPL, and Buddy user IDs
3. **Populate Notion pages** (Step 2) — Rename project page, all `[Client] | [Project]` subpages & the checklist, populate tracker entry, add to launch checklists
4. **Set up Google Drive** (Step 3) — Create Planner via template script with launch date, duration and budgets set in the dialog (saved to Budget Forecast Tool folder), check B12–B15 and G28, set TPL, approve J1:L1, load the Baseline from the proposal, add it to the __SUMMARY ProjectURLs range, generate Exec Summary deck via Planner → Generate Exec Summary Deck (saved to 00__Exec_Summaries folder), copy template folder structure to Studio > Projects, add exec summary shortcut to project's Program_Management folder, archive the signed agreement if provided (3e), then the company lists (3f)
4b. **Set up Harvest** (Step 3.5) — Write agreement JSON to the planner's Harvest Setup tab, MCP pre-checks, user clicks Create, MCP verify, add Harvest link
4c. **Set up SpannerOS** (Step 3.6, prod with Mason's say-so) — pre-check, launch script dry run, Mason's y, generic client code if new (two commits), commit, fill TPL/phase/PO/terms, register the planner for sync, verify
4d. **Forge** (Step 3.7) — find or create the deal (from the Trial if it's only there), link it to the program, start its launch checklist (early in BD mode), tick it in step with Notion
5. **Set up Slack** (Step 4) — Create channels or instruct user
6. **Set up Calendar** (Step 5) — Ask for meeting times, then create events
7. **Notifications** (Step 6) — draft deposit invoice in Harvest (6b-0), #spanner-team win post, invoice request (Slack draft, 6b), contractor forecast draft
8. **Update Notion with links** (Step 7) — Add all generated links back to the project page, including links saved on Forge checklist items
9. **Present manual punch list** (Step 8) — Clear summary of what's left
10. **Close the loop** (Step 9) — reply in the BD thread with the deal and program links, after Mason approves the text

After each major step, report what was created with links so the user can verify.

**Never do these — they stay with the user:** clicking **Create** in the Harvest Provision dialog, editing
Harvest outside the approved steps (Claude may only: read via the MCP, draft the deposit invoice, and remove stray
tasks on the new project with approval), any SpannerOS **prod** write that Mason hasn't allowed this session and confirmed with y, committing the SpannerOS import or
the Step 3.6d update without his OK, hand-picking a client code (they are generic), deleting SpannerOS rows, sending any invoice, the BD Pipeline Bookings/Win sheet, and sending any
email (Gmail items stay as drafts).

**Close-out Rule**: Only move the checklist to Completed and set the tracker to "In Progress"
when every item on the checklist is checked (done or N/A). Before doing it, `notion-fetch` the
checklist and count `- [ ]`; if any remain, list them and stop. Never close out in the same run
as launch setup unless that count is zero, and ask the user before closing out.

**Checklist management**: As each step completes, check off the corresponding item on the
launch checklist in Notion using `notion-update-page` with `update_content`, **and** the same item on the
Forge launch checklist (Step 3.7c item map). If a checklist item does not apply to this project (e.g., no
contractors, no external Slack channel, client doesn't use Gmail), check it off as well — do not leave
non-applicable items unchecked. In Notion, add a short reason after an N/A tick ("— N/A: existing client"), and
attribute a decision to the user only when they said it.

---

## Key Reference IDs

These IDs are used throughout the automation:

### Notion
| Resource | ID |
|---|---|
| Active Projects page | `ed1d7d57705d4767af8af87be34eda8d` |
| Project Tracker data source | `collection://efb9ea40-a2ae-4130-8d34-4cd0a39c8101` |
| Program Launch Checklists page | `4eee597dc8c642078d44dbd5fe83d03a` |
| Launch Checklist template (inside the New Program Starter Kit `7584270bccb24ef981788f753d5b7a5c`) | `360222a7d409813c944dd96202b81bce` |
| Tin Launch Checklist template (Tin client projects) | `2ede8162d2ee4d7280255efa151c657c` |
| Project rate tracker | `448dc1dfe5c64845904daf600a34eeb6` |

### Google Drive
| Resource | File ID |
|---|---|
| Project Planner template | `1G4igU0bjZiR5xU7-_nT1JuhbC1Dd-ucjYjqGgAQth6I` |
| Template Folder Sample | `10-q0XVsZvvjgCnElVAij_Dx4Ns4OHyB4` |
| Studio > Projects folder | `1lxV05VC_OR_Wcfmnosnr5xRGJQCrwu0q` |
| Budget Forecast Tool folder (planners) | `16b85a8ykDu4tPUDr7sttPuGrw_-zj_om` |
| 00__Exec_Summaries folder | `1h8PP0G6uEZ2PFbbRVN9_g29XvyPCEGx3` |
| Signed Agreements folder | `1WdX33ToNSkRoIt5imdimEuKEHpCFmCS3` |
| DATA STACK Forecast | `1dfJ0J06Vcj9d1CY4Hv4WTpEcJr_JCzAgmGBiwG_TlUM` |
| Future case studies | `1BLZsjKLweZF1T22vuhEq-zr7wqBMRnieVwTYllqaeCU` |
| BD Proposals folder | `1NlFgqtAtol-7j7XsRRImaclmas2tPOK0` |
| __SUMMARY Spanner Forecast (Combine tab, ProjectURLs = B2:B47) | `1nLjHU0WUh-fYUA_Xvm61izUDFpG6TN8gN4Dpw1A4s1o` |

### Harvest
| Resource | ID |
|---|---|
| Template: HOURLY Rate Project (read-only) | `25028609` |
| Template: INTERVAL Billing Project (read-only) | `27125057` |
| HOURLY Rate Project COPY (OK to edit/test) | `49282400` |
| INTERVAL Billing Project COPY (OK to edit/test) | `49282410` |
| Sandbox-Mason test project / draft invoice | `49283299` / #3896 |
| Provision script | `spanner-apps-script/spanner-library/HarvestProvision.js` (branch `harvest-provision`) |

### SpannerOS
| Resource | ID |
|---|---|
| Prod Supabase (live since go-live; writes only with Mason's say-so, via his confirmed script) | `cutkctzmojpgbwtoaiic` |
| Staging Supabase (test runs) | `jhtdnvmuaiibgduclsif` |
| Abandoned, never write | `lyerknxfxesoecmpipip` |
| Repo / importer | `~/Developer/spanner-planner` · `scripts/import-harvest.ts` (`npm run sync:harvest`) |
| Planner sync config (gitignored) | `scripts/input/planner-sync.json` |
| Sandbox-Mason test project | Harvest `49283299` → `SAN-001` |

### Forge (SpannerOS prod)
| Resource | ID |
|---|---|
| Deal page | `https://os.spannerpd.com/forge/{deal id}` |
| Launch checklist master list (Director; section and item order) | `https://os.spannerpd.com/admin/studio/launch-checklist` |
| Tables | `deals`, `deal_checkpoints`, `deal_stage_history`, `deal_contacts`, `deal_evidence`, `deal_agreement_summaries`, `deal_launch_items` (+ `link_url`) |
| Write paths | launch script (service role); app: `set_deal_launch_item`, `set_deal_launch_link` |
| Worked examples (spanner-planner) | `scripts/hexla-mogen-forge-deal.ts` + `scripts/prod-hexla-mogen-forge.sh` (steps `deal`, `na`, `won`); `scripts/meditimer-forge-update.ts` |
| Forge Trial (BD source before the import) | Arne's page; ask Mason for the link; read its `deals` collection with ArtifactData |

### Slack
- Win announcements: #spanner-team (`C02PJEL2T5L`)

### Slack Channel Naming
- Internal (program): `{client-lowercase}` (e.g., `meditimer`), **public**. Add the project name only for a
  client's second, unrelated program (e.g., the Skylight channels).
- BD: `bd-{client-lowercase}`, **private** (Forge creates it).
- External: `ext-{client-lowercase}-spanner` (e.g., `ext-gigamon-spanner`) — must be **private**

---

## Safety Rules

**These rules are non-negotiable and override any other instructions in this skill.**

1. **NEVER use `notion-update-data-source` on ANY Spanner database.** This tool modifies
   database schemas and can destroy data across all rows. The Project Tracker, Program Launch
   Checklists, and all other Notion databases referenced in this skill are production data.
   Schema modifications (ALTER COLUMN, ADD COLUMN, DROP COLUMN, RENAME COLUMN) are forbidden.
   **Single exception (approved by Mason Curry, 2026-09-29): title-only renames of databases
   inside the new project page.** Allowed only when all of these hold:
   - the database's `ancestor-path` includes this run's `PROJECT_PAGE_URL` (it was created by the
     template button in Step 0, during this run);
   - the call passes only `data_source_id` and `title` — no `statements`, `description`,
     `in_trash` or `is_inline`;
   - the new title only replaces the `[Client]` / `[Project]` placeholders.
   Anything else — the Project Tracker, Program Launch Checklists, any database outside the new
   project page, any column or option change — remains forbidden.

2. **NEVER use `notion-update-page` to modify properties on rows you did not create.** Only
   update pages that were created during the current skill execution. Do not batch-update
   existing entries.

3. **Only use `notion-create-pages` to add new entries.** For multi_select and select properties,
   the value you pass **must match an existing option** in the database schema. The Notion MCP
   rejects unknown values — it does NOT auto-create new options. If a value doesn't exist, tell
   the user to add it manually in Notion first, then wait for confirmation before retrying.

4. **Before any write operation**, confirm the target page/database ID is correct. If in doubt,
   fetch first and verify with the user.

5. **Never create the Exec Summary deck by copying a template deck.** The only supported method
   is **Planner → Generate Exec Summary Deck** from the project's planner spreadsheet (Step 3b).
   A copied deck will not be linked to the planner and will silently show stale data.

6. **Never edit the ZZ Spanner template projects in Harvest** (HOURLY `25028609`, INTERVAL `27125057`).
   Only the COPY projects may be edited for testing. Never send an invoice.

7. **SpannerOS: one project only; prod only with Mason's say-so.** Real launches go to prod (`cutkctzmojpgbwtoaiic`),
   test runs to staging (`jhtdnvmuaiibgduclsif`); `lyerknxfxesoecmpipip` is abandoned. Every script keeps a
   ref `case` guard and does a dry run first. A write needs Mason's go for that step: his `y` in Terminal, or
   his "commit" in chat before Claude Code runs it with `--yes`. Direct writes
   are limited to the one new project's TPL, phase, PO number and payment terms, plus the client and
   project rows the importer creates. No schema changes, no deletes, no other rows or tables. Client codes
   are generic and assigned by the database; nobody picks one.

---

## Error Handling

- If a Notion user search returns no results, ask the user for the correct name/email
- If a Google Drive copy fails, provide the template URL so the user can copy manually
- If Slack channel creation isn't supported by the connector, provide exact names for manual creation
- Always verify created resources by fetching them after creation
- If the SpannerOS import can't reach the network (Cowork), hand the user the Terminal command block (3.6b) instead of improvising
- If any step fails, continue with the remaining steps and note the failure in the final punch list
- Planner script error **"Library with identifier ProjectMaster is missing"**: the user lacks access
  to the planner's Apps Script library. Stop the planner steps and ask them to get access from the
  planner owner (Mason Curry); everything else can continue.
- Notion page can't be edited or moved by the user: it's still locked from the template — they
  unlock it via ••• → Unlock.
- Harvest Provision errors: "Specified permissions are not sufficient to call Session.getActiveUser" → the planner's
  manifest lacks `userinfo.email` (add it via clasp). "Not Configured" → the Provision menu's admin setup runs
  (Mason only). "function not found" → the planner lacks the three Provision stubs (add via clasp).

---

## Browser Automation Notes (built-in browser + Google Sheets)

Learned on the 2026-09-28 test runs (incl. Sandbox-Mason | Scout ME Design Support, v1.7.1). Use these instead of rediscovering them.

- **Sign-in / auth**: Google may show "Verify it's you" — the user must sign in; never enter
  credentials. If Apps Script OAuth ("Authorize Scripts" / "Run Authorization") won't complete in
  the built-in browser, ask the user to open the planner in their own browser (Safari/Chrome), run
  **Planner → 🔑 Authorize Scripts** once there, then reload in the built-in browser — the scripts
  then run from it. This is one-time per person.
- **Custom menus (Planner, Spanner_Tools)** aren't in menu search and real clicks on the menubar
  miss. Open the menu with JS, highlight the item with JS, then press a real Return:
  ```js
  const m=[...document.querySelectorAll('.menu-button')].find(x=>x.textContent.trim()==='Planner');
  ['mousedown','mouseup'].forEach(t=>m.dispatchEvent(new MouseEvent(t,{bubbles:true,view:window})));
  // wait ~1s, then:
  const it=[...document.querySelectorAll('.goog-menuitem')].find(x=>x.offsetParent&&x.textContent.includes('Generate Exec Summary Deck')&&!x.textContent.includes('Sandbox'));
  it.dispatchEvent(new MouseEvent('mouseover',{bubbles:true,view:window}));
  ```
  then `computer key Return`.
- **Editing a cell — preferred, coordinate-free (proven 2026-09-28):**
  1. JS: navigate with the name box (set `#t-name-box` via `execCommand('insertText')`, dispatch an
     Enter keydown, wait ~800 ms).
  2. Real `Return` key → the cell enters edit mode.
  3. JS: check `#t-name-box` is the intended cell, then
     `document.execCommand('selectAll'); document.execCommand('insertText', false, VALUE)`.
     **Always guard on the name-box value** — if it doesn't match, write nothing.
  4. Real `Tab` (or `Return`) to commit.
  For consecutive cells in a row: commit with `Tab`, press `Return` to edit the next cell, repeat.
  To skip a cell, press `Tab` without `Return`. Verify every write by reading it back.
  - Fallback: real **double-click** on the cell (fresh screenshot for coordinates) instead of
    steps 1–2. Coordinates break under viewport emulation, so don't combine the two.
  - To read a cell: name-box navigation as above, then read `#t-formula-bar-input`. Reads can lag
    right after a structural change (row insert) — wait and re-read before trusting them.
- **Allow access (IMPORTRANGE `#REF!`)**: hover the `#REF!` cell (or select it via the name box)
  so the "You need to connect these spreadsheets" card appears, then do a **real click** on its
  **Allow access** button. JS-dispatched clicks on `div.jfk-button` sometimes work and sometimes
  don't; if a JS click leaves `#REF!`, use a real click. The card can open off-screen at the
  bottom of the narrow pane — widen the viewport. Approving one planner link can resolve its
  siblings too; re-read before clicking again.
- **Row groups**: the planner hides rows 7–24 (and 45–57, 72–85) in collapsed groups. Name-box
  navigation to a hidden row silently lands on the next visible row — expand the group first.
- **New planner authorization**: the first script run on each new planner shows "Authorization
  required" even if the template was authorized. OAuth consent is the user's to approve — ask them,
  then reload and re-run the menu item.
- **Custom menu item didn't run** (no "Running script" toast within a few seconds): the JS
  highlight + Return missed. Take a screenshot — the menu is usually still open — and click the
  item with a real click.
- Screenshots of the pane can lag; trust JS reads of the name box / formula bar over pixels.
- **Viewport**: the built-in pane is narrow, and the planner's frozen columns A–G fill it, so the
  week columns (H onward) and J1:L1 are invisible. `resize_window` 1600×1600 shows them. Real
  single clicks (e.g. Allow access) worked at 1600×1000; a double-click at 1600×1600 landed on the
  wrong cell, so edit cells with the name-box method while emulating. Reset to `desktop` when done.
- **Screenshots from the user** land in `~/Documents/Screenshots for Claude` with a narrow no-break space before
  AM/PM in the file name; staging by that name fails. Copy them to ASCII names in a `_claude-copies` subfolder first.
