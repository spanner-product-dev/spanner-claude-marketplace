---
name: project-launch
description: >
  Launch a Spanner project from its deal in SpannerOS. Use whenever someone says "launch a new project",
  "new project setup", "launch this deal", "launch checklist", "BD to PD checklist", "project kickoff",
  "set up a new program", "new client project", or anything like starting the BD-to-PD transition, and to
  resume or finish a launch already partly done ("run through the list", "what else can be done"). It reads
  the deal and its launch checklist on os.spannerpd.com and does the open items in order: program, plan,
  agreement and Drive folders, planner, launch deposit invoice, win post, Slack, meetings and company lists.
  Also use for the DATA STACK step on its own: "allow access in DATA STACK".
---

# Spanner project launch

**The deal in SpannerOS is where a launch starts, and its launch checklist is the list of work.** Read the
checklist on the deal page, do what is open, tick it there, and finish with what is left for people. The
checklist can change (a Director edits it): when an item here and on screen differ, follow the screen and say so.

## Before you start

**You need** a browser signed in to **os.spannerpd.com** and to Google with the Spanner account as the default
(`/u/0`; planner scripts fail when a personal account is first), and the Google Drive, Google Sheets, Notion,
Slack and Google Calendar connectors. If one is missing, say which steps will be left for the user and go on.
The user signs in; never type a password.

**Work by clicking in SpannerOS.** No database queries or scripts, and no repo needed.

**Ask before anything is created, saved, sent, shared or posted**, one short question naming what and where.
Reading needs no question. Never send an email or an invoice, never post to a client, never touch the BD
Pipeline Bookings / Wins sheet.

**Roles.** Creating a program needs an admin or a TPL. Drafting and approving invoices needs the Director or
finance. If the person can't do a step, list it for someone who can.

**Only the DATA STACK step?** ("allow access in DATA STACK", or the prompt the checklist copies): do Step 5's
DATA STACK part and nothing else.

## Step 0: Open the deal

1. Go to `https://os.spannerpd.com/forge/launch` and search the client, or open the deal from
   `https://os.spannerpd.com/forge`. No deal at all: say so and ask; with a yes, make one with **new deal**
   (`/forge/new`).
2. Read the deal page: stage, client, owner, facts, linked program, **agreement terms**, links, and the whole
   launch checklist, done items too. A launch is often partly done already. Work only what is open and say
   what you skipped. Before making a program, folder, planner or channel, look for one that exists.
3. **Launch or pre-launch?** A launch is Closed Won: a signed agreement, a PO, or the client's clear verbal
   go. Signed but not ticked: with a yes, tick **Closed Won** on the deal's ladder with the agreement link.
   None of the three is **pre-launch (BD)**: open the list with **start the launch checklist**, and then
   - no win post, no invoice, no launch announcement;
   - in the planner, BD Pre-launch (F4) stays ticked, the phase (B6) starts `[BD] `, Agreement # (B7) is `PENDING`;
   - look for an existing `[BD]` planner for this client first (`__SUMMARY` Combine tab and the Budget Forecast
     Tool folder), so the forecast doesn't count the work twice.
4. **Tin programs:** switch the checklist to the **slim** list (ask first). Tin has no launch invoice.
5. Ask, in one batch, only what the deal and the agreement don't say: BD DRI, TPL and Buddy; contractors (and
   whether Giles has approved them); referral bonus; does the client use Gmail; external Slack channel or
   shared tools; exec review and kickoff times.

**Mark an item** with its **done** or **N/A** button. Some tick themselves (linked program, TPL, pasted links,
invoice); don't tick those by hand. A link item has a box on it: paste the link and **add link**, which also
puts it on the program.

## Step 1: Program

1. **No program yet:** Workbench → **launch a program** (`/programs/new`): client (pick it; type a new one only
   if it isn't there), project name, short name, launch date, weeks, engineering, materials and expense
   budgets, and **every role in the agreement with its rate**. Use the role names the agreement terms use, or
   the plan can't be filled in. Show the user the values before saving.
2. On the deal page, **program** → choose it → **link**.
3. On the checklist, **set TPL** and **set BD DRI**.
4. On the program's setup: description, current and planned phases, launch and end dates, and the PO number
   if there is one.

## Step 2: Plan

On the deal page, under the agreement terms, **fill the program from these terms**. It fills the baseline,
payment milestones, deliverables and schedule, tells the TPL, and never overwrites what is there. Read what it
says was not filled in and tell the user. SpannerOS may already have done this at Closed Won.

Check the baseline totals against the agreement's engineering subtotal and hours; if they differ, show the
difference and stop. No terms on the deal: say so, and ask the user for the fee table before typing anything.
Loop the BD DRI and Giles in before any contractor goes on the program.

## Step 3: Agreement and folders

**Archive the signed agreement.** Copy it into the Signed Agreements folder
`1WdX33ToNSkRoIt5imdimEuKEHpCFmCS3` (in the client's subfolder if there is one) as
`Spanner_{Client}_{Project}_Proposal_Fully_Signed_YYMMDD` (signing date). Paste its link on the checklist. If
there is an MSA, put a copy beside it; otherwise N/A.

**Project Drive folder.**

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

3. **Shortcuts in Program_Management**, to the signed agreement and to the client's `{Client} - BD` folder in
   BD Proposals (`1NlFgqtAtol-7j7XsRRImaclmas2tPOK0`). The Drive connector can't make shortcuts, so use the
   Drive website: open the source's folder, right-click the file → **Organize** → **Add shortcut**, click the
   search icon, paste the Program_Management folder URL, Return, click the result, **Add**. Verify with
   `search_files` (`mimeType = 'application/vnd.google-apps.shortcut'`). Don't make them through the local
   file system. If the menu won't open, give the user those clicks.

Paste the folder's link on the checklist.

**External shared folder** (only if the client uses Gmail or Google Workspace): create
`{Client} | Spanner` and paste its link. The user makes the TPL a Manager and gives two more Spanner people
full rights. Otherwise mark the external folder items N/A and say why.

## Step 4: Project planner

Planners are still needed. Do this after the program and plan, because the planner is made from them.

1. **Who is on it:** on the checklist's planner section, say who is on each role and load the estimate. Names
   only from the user.
2. **Create the planner:** on the deal page, under **Create the planner**, **create the planner from
   SpannerOS** (from the launch list, follow its link to the deal page). It makes a sheet with client, project,
   budgets, dates, TPL, baseline and estimate filled in. It works on the live site only.
3. In the new sheet (named `{Client} | {Project} - Project Planner`, Budget Forecast Tool folder), check B6
   (phase), B12–B15 (budgets, weeks, launch date), B8 (TPL), and that D59 and D58 match the agreement. Fix
   only what is wrong, and say what you changed.
4. **Approve access:** Sheet1 **J1, K1 and L1** must read TRUE. For each `#REF!`, ask, then **Allow access**.
   Then **Run Authorization** once if the button shows.
5. Paste the planner link on the checklist.

If the button isn't there, use the template (`1G4igU0bjZiR5xU7-_nT1JuhbC1Dd-ucjYjqGgAQth6I`) → **Planner →
Create New Project**, with the launch date set in the dialog, and tell the user why the button was missing.
The template does not fill the baseline: enter the program's hours per week in Baseline Plan, on the row with
the same rate.
Don't copy the template through the Drive connector.

**Real launch only:** untick BD Pre-launch (F4), delete the BD placeholder text, and drop `[BD]` from B6 with
**Planner → Update File Name**. Don't add staff on a Monday before last week's time approval is done.

## Step 5: Forecast sheets

### __SUMMARY

Add the new planner to **__SUMMARY Spanner Forecast / Budget Report Calculator**
(`1nLjHU0WUh-fYUA_Xvm61izUDFpG6TN8gN4Dpw1A4s1o`, tab **Combine**, gid `1287641798`).

- Put the planner URL in the first empty cell of the **ProjectURLs** named range (`Combine!B2:B47`).
  Every other column in that row is a pre-filled formula — do not touch them.
- Do not add rows beyond row 47 (formulas in BC2 depend on the range).
- After entering the URL, column C shows `#REF!` until the IMPORTRANGE link is approved: hover
  that cell and click **Allow access**. Within a few seconds the row fills in (#, client, project).
- Verify by reading `Combine!A{row}` / the rendered row.

### DATA STACK

**Allow access** in the DATA STACK sheet (`1dfJ0J06Vcj9d1CY4Hv4WTpEcJr_JCzAgmGBiwG_TlUM`, tab **AccessTab**,
gid `1900729131`). The planner must be in `__SUMMARY` first. Find the row whose column B holds the planner's spreadsheet ID (the same
row number as in __SUMMARY `Combine`; B comes from there, so type nothing). Column D of that row shows
`#REF!` until approved: hover it, ask the user, then click **Allow access**. Done when D shows the client
name. If other rows show `#REF!`, tell the user which and leave them alone.

### Contractor forecast (only with contractors)

On the checklist, **draft the email to Karina** opens a filled-in Gmail draft. The user attaches a screenshot
of the planner forecast and sends it.

## Step 6: Launch deposit invoice

Skip in pre-launch and for Tin. Approval in SpannerOS is how finance hears about it: **no Slack request**.

1. On the checklist, **type the invoice** (or Ledger → invoices → new) for this program.
2. **Untick "practice invoice"**: it is ticked by default, and a practice invoice records nothing and ticks
   nothing. Subject `Product Development and Engineering | {Project} | Launch Deposit` (fixed fee: `| Payment 1`).
   One line of item type **Launch Deposit**, the agreement's deposit (fixed fee: payment 1). Terms in days from
   the agreement. Set **how it is credited later** to what the agreement says; ask if it doesn't say. Show the
   user everything, then **save draft**.
3. Check it against the agreement and that the program has the PO number. The Director or finance presses
   **approve invoice**; do it only if the user is one of them and says so.
4. Sending is Karina's, from the same invoice page. Never press send. The three checklist items tick
   themselves as the invoice is made, approved and sent.

## Step 7: Announce and meet

- **Win post** (not in pre-launch): the checklist shows the message for #spanner-team, built from the deal.
  Edit it with the user (add the referral bonus if there is one: $1,000 per client referral, minimum $20k
  engineering program, first pay cycle after launch). No dollar amounts for the program. With a yes, press
  **post**. It can't be posted twice.
- **Internal Slack channel:** search for `#{client}` first. Otherwise create a **public** channel named for the
  client only (add the project name only for a client's second program). `bd-{client}` stays as BD history.
  Paste its link on the checklist, then, with a yes and only at real launch, post a short kickoff note.
- **External channel** if asked: private, `ext-{client}-spanner`. **Shared tools** are set up by people.
- **Meetings:** each meeting item has **new calendar event**, filled in. Add the guests and time, show the
  user, then save.
  - Exec review: Mondays, 30 minutes, weekly to the end date, with a Meet link; TPL, Giles and Arne optional;
    planner link in the description.
  - BD-PD internal kickoff: BD DRI and the full PD team; execs optional.
  - Client kickoff: PD team and client contacts; execs optional.

## Step 8: Company lists and the project page

Show the user exactly what will be added and where, then:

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
   - Check the client allows it.
   - Fill B (client), C (TPL first name), D (launch year), F (project name); H if the
     proposal summary is available. Leave the rest blank.
   - Read the row back with its neighbors above and below, and confirm every cell landed.
2. **Project rate tracker** (Notion `448dc1dfe5c64845904daf600a34eeb6`, "Rates for Active
   Programs"). Add one line with the program name under **# Fixed Fee Programs** or the
   current **# T/M … Rates** heading, in alphabetical position, matching the existing style
   (e.g. "Feno - HW V2 Def/Arch Sprint"). Note any non-standard rate the user mentions.

### Notion project page

Still made at every launch; it can be done any time in the run.

The project page is created via a **Notion template button** on the
Active Projects page. This button lives at:

`https://www.notion.so/spannerpd/Active-Projects-ed1d7d57705d4767af8af87be34eda8d#1af7b5cbf3854c66ba94de35d7949e4b`

**Tin client projects:** the user clicks the **Tin** button instead (template `2ede8162d2ee4d7280255efa151c657c`).

**Tell the user**: "For the project page, you need to click the
'New Project' button on the Active Projects page in Notion. This creates the project page and
its subpages from the template. Once it's created, share the URL of the new project page
with me and I'll take it from there."

The template page is **locked** — ask the user to unlock the new page (••• menu → Unlock) when
they create it, or they won't be able to edit or move it later. (Claude's API edits work either way.)

The new page keeps the template's title, **including the `_Template_` prefix** (e.g.
"_Template_[Client] | [Project] | New Program Starter Kit @today") and the "Template page is Locked"
callout. That is expected — it is the new instance, not the template. Confirm by checking that it
sits under Active Projects and was just edited; the real template is linked at the bottom of
Active Projects ("DO NOT DUPLICATE THIS PAGE") and must never be renamed.

With the new page's URL:

1. Use `notion-fetch` on the project page URL to see the current template content
2. Use `notion-update-page` to rename the page title to `{Client} | {Project Name}`
3. Update the page content to fill in project-specific details (team members, description)
   using `update_content` — find template placeholder text and replace it with real values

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
  For each one: `notion-fetch` it, confirm the project page URL is in its
  `ancestor-path` and its title contains `[Client]`/`[Project]`, take the `collection://` ID from
  its `<data-source>` tag, then call `notion-update-data-source` with **only** `data_source_id`
  and `title` (e.g. `{Client} | {Project Name} | EIL`). Keep the rest of the name as is; the icon
  is separate and stays. Never pass `statements`, `description`, `in_trash` or `is_inline`.
  (Proven 2026-09-29 on 5 databases; page templates and schemas were unchanged.)
- **Leave property names alone**, even ones that contain `Client | Project` (e.g. the relation
  "Client | Project | EIL"). Renaming them is a schema change and stays forbidden.
Re-run both searches afterwards and confirm no page or database titles still contain `[Client]`.

The template also makes a Notion launch checklist page. It is **not used**: the checklist is in SpannerOS.
Don't tick it, add it to any list, or add a Project Tracker entry.

## Step 9: Report what is left

Re-read the checklist on screen. List what was done, with links, and then only what is still open, each with
who does it: typically HubSpot Won, the Bookings / Wins sheet, referral bonus, sending the invoice, the
contractor forecast, shared tools, external drive rights, and anything you could not do. Say plainly what you
did not verify. When every item is done or N/A, SpannerOS ticks **Launch Checklist Complete** itself.

## Reference IDs

| What | ID |
|---|---|
| Project Planner template | `1G4igU0bjZiR5xU7-_nT1JuhbC1Dd-ucjYjqGgAQth6I` |
| Budget Forecast Tool folder | `16b85a8ykDu4tPUDr7sttPuGrw_-zj_om` |
| Studio > Projects folder | `1lxV05VC_OR_Wcfmnosnr5xRGJQCrwu0q` |
| Template Folder Sample | `10-q0XVsZvvjgCnElVAij_Dx4Ns4OHyB4` |
| Signed Agreements folder | `1WdX33ToNSkRoIt5imdimEuKEHpCFmCS3` |
| BD Proposals folder | `1NlFgqtAtol-7j7XsRRImaclmas2tPOK0` |
| `__SUMMARY` forecast (Combine tab) | `1nLjHU0WUh-fYUA_Xvm61izUDFpG6TN8gN4Dpw1A4s1o` |
| DATA STACK forecast | `1dfJ0J06Vcj9d1CY4Hv4WTpEcJr_JCzAgmGBiwG_TlUM` |
| Future case studies sheet | `1BLZsjKLweZF1T22vuhEq-zr7wqBMRnieVwTYllqaeCU` |
| Rates for Active Programs (Notion) | `448dc1dfe5c64845904daf600a34eeb6` |
| Notion Active Projects page | `ed1d7d57705d4767af8af87be34eda8d` |
| #spanner-team | `C02PJEL2T5L` |

## Safety rules

These override everything above.

1. **Never use `notion-update-data-source` on a Spanner database**: it can destroy data across every row. One
   approved exception (Mason, 2026-09-29): a **title-only** rename of a database inside the new project page
   this run created, passing only `data_source_id` and `title`.
2. Never `notion-update-page` a page this run did not create, except the one line on the rate tracker above.
3. Never send an email or an invoice. Never delete anything. Never edit the planner or `__SUMMARY` formulas.
4. If a write is refused or fails, stop that step, say exactly what was and wasn't written, and go on.

## Browser Automation Notes (built-in browser + Google Sheets)

For the Google Sheets and Apps Script steps (learned 2026-09-28).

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
  const it=[...document.querySelectorAll('.goog-menuitem')].find(x=>x.offsetParent&&x.textContent.includes('Create New Project'));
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
