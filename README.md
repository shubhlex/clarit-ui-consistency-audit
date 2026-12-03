# Lexim Clarit - UI Consistency Audit (AI-agent briefing + decided points)

> **If you are an AI coding agent, read this whole top section before touching anything.**
> The 35 numbered points further down are the *decisions*. **Points get added and updated over time - check the change log in section I.** This section is the *context, scope, safety rules and method* for applying them.
> **Precedence:** if a numbered point contradicts or is vaguer than sections D and F below, **sections D and F win** (they hold the clarified, final interpretations). Point 24 is ON HOLD - do not implement it.

---

## A. What this is and why it exists

Lexim Clarit is a Django 5 eQMS with ~45 module apps. Each developer owns a few modules and built them separately, so the UI drifted (headers, tabs, filter bars, tables, forms, buttons, audit trail, etc.).

The team held a meeting, reviewed **every half-built and fully-built module**, and for each UI element picked the **best implementation from whichever module did it best**. That module becomes the reference for that element everywhere. So:

- There is **no single "golden module"**. CAPA is the reference for some things (header, filter bar, spacing), Complaints for others (table footer/pagination), "Advisory Notices, Field Actions and Recalls" (`fieldaction`) for others (tabs-as-routes, Records tab, audit-trail drawer), Audit & Inspection (`internalaudit`) for the approvers UI, and so on. See section C.
- Modules are **not identical** (different purpose, different workflow stages, different roles). Apply the *look, structure and behaviour* of each decision, **not** one module's business logic. Where a point does not fit a module (e.g. no role-based approvals, so no "Needs Attention" content), adapt sensibly or skip and say so - never force it.
- The screenshots in `media/` are the visual source of truth for each point. Open and look at them; do not rely on the text alone. File names map to point numbers (`3.png` -> point 3, `5_a/b/c.png` -> point 5, etc.).
- **How current each module is (as of 2026-12-03):** points 1-32 are applied in **Deviation** and **Nonconformance/NCMR** (24 on hold in both). **Points 33-35 and the updates dated 2026-12-02** (change log, section I) are applied in **NCMR** (`ncmr` branch, merged by PR #127); **Deviation** has them too, with the Deviation updates dated 2026-12-03 (branch `deviation-module`, commit `025b297`), **except point 35 in part**: its upload boxes and not-yet-saved file rows still use folder and page emojis. The 2026-12-03 Deviation updates have not been checked in NCMR. Deviation is still the main working example. NCMR is the reference only where this document names it (e.g. the dossier layout in point 27, the approver view in point 13, the left record panel in point 34). For anything in points 1-26, Deviation is a useful working example, but the reference map in section C and the rules in section F still decide.

## B. Scope - whose modules, which branch

- This audit is applied **module by module, on that module's own branch**. Only work on the module(s) of the branch/folder the user is currently in (the user's modules: **Nonconformance/NCMR, Deviation, Manufacturing (eDHR/EBR)**). **Never touch other developers' modules**, even if you notice they are inconsistent - just mention it.
- Check the branch first: run `git branch --show-current` inside `lexim-clarit/`. `modules/manufacturing/` exists only on the `manufacturing-module` branch.
- The current module's code usually lives in `lexim-clarit/modules/<app>/` (views, urls, services), `lexim-clarit/templates/<app>/`, and `lexim-clarit/static/qmsui/{css,js}/`.

## C. Reference map (where to copy each pattern from)

Paths are relative to `lexim-clarit/`. **Verify the file still exists and read it before copying**; line numbers drift.

| Element (point) | Reference module | Where to look |
|---|---|---|
| Page header card, icon, button size and hover (1) - **button colour is point 17** | CAPA | `templates/capa/list.html`, `templates/capa/workspace.html` |
| Filter bar: search, filter, rows-per-page; spacing between tabs / filter bar / table (3) | CAPA | `templates/capa/list.html` - layout and spacing; **the dropdown look comes from point 23**, not from CAPA |
| Table footer + pagination, no trailing blank space (5) | Complaints registry | `templates/complaints/list.html` |
| Tabs as separate routes/templates (2) | Field Actions, Internal Audit, Deviation (already do this) | `templates/fieldaction/{registry,overview,attention,records,admin}.html` + `base_fieldaction.html`, `modules/fieldaction/urls.py`; `templates/deviation/*`; `templates/internalaudit/*` |
| Tab bar *visual* style, margins, font, size (2) | CAPA | tab bar at `modules/capa/views.py` (~line 1018, `tabs` list) and `templates/capa/list.html` |
| Records tab as table + Year/Month/Status filters (9) | Field Actions | `templates/fieldaction/records.html` (see `media/9.png`) - for the table and filters only; **columns are decided by point 29** |
| Approvers table + "Add an approver" (18) | Internal Audit (new inspection/audit form) | `templates/internalaudit/new.html`, `static/qmsui/css/audit_new.css` (see `media/18_a.png` - compact button; `18_b.png` shows the wrong full-width button) |
| Audit Trail / Signatures right-side collapsible panel (19) | Field Actions | `templates/fieldaction/detail.html` (~line 1627, `toggleSidePanel`, `switchSideTab`) |
| Info box: ID, Initiation Date (no time), Initiator (16) | CAPA workspace for the placement; NCMR for later steps | `templates/capa/workspace.html` (see `media/16_c.png`); NCMR `templates/nonconformance/workspace.html` (`.ncx-infobox`) |
| Overview KPIs + charts (10) | No single reference - design per module | see point 10 |
| Registry columns + Action (3-dot) menu (2) | Deviation for columns and menu items; **icons and the vertical ⋮ button as in section F** | `templates/deviation/registry.html`, `templates/deviation/_row_menu.html`; icons: see `media/2.png` |
| Form look: white main card containing grey section cards (22) - **container/background only** | Adverse Events & Vigilance, Complaints | `templates/vigilance/workspace.html`, `static/qmsui/css/*vigilance*`, `templates/complaints/workspace.html` (see `media/22_a.png`, `22_b.png`) |
| Dropdown (select) look (23) - forms, dialogs, **filter bars and rows-per-page** | Field Actions | `static/qmsui/css/fieldaction.css`, `static/qmsui/css/fieldaction_initiate.css` (see `media/23_a.png`, `23_b.png`) |
| Comments & Attachments block (25) | Adverse Events & Vigilance (`25_a.png` is the target; `25_b.png` is the same block *without* point 22 applied) | vigilance workspace template + CSS |
| Approval / Review Decision screen (26) | Audits & Inspections | `templates/internalaudit/inspection_review.html`, `review.html`, `report_review.html` (see `media/26.png`); Deviation already implements e-sign via `/auth/iam/reauthenticate/` (`static/qmsui/js/deviation_workspace.js`, `modules/deviation/services.py::verify_proof`) |
| Dossier layout (27) | NCMR - **layout only** (no colours, no heading numbers, no initials column) | `templates/nonconformance/dossier.html` (see `media/27_a.png`, `27_b.png`, `27_c.png`; the file can differ between branches) |
| Dossier "Supporting Attachments & Uploaded Evidence Files" table (28) | Field Actions - **structure only**, not its colours | `templates/fieldaction/dossier.html` (see `media/28_a.png`, `28_b.png`) |
| Records tab columns (29) | The point itself (`media/29.png` is a concept only, from another UI) | see point 29 and section F |
| Section headings in the workspace's left record panel (30) | The point itself (`media/30.png` shows the **current, too small** headings) | see section F |
| Long titles in tables (31) | The point itself (`media/31.png` shows the **current, wrapping** titles) | see section F |
| Status capsule colour (32) | The point itself (`media/32.png` shows the **current, coloured** capsules) | see section F |
| Page background, cards, active step (33) | CAPA, Deviation | `media/33_b.png` (target) vs `33_a.png` (wrong) |
| Left record panel (34) | NCMR | `templates/nonconformance/workspace.html` (`renderCaseRecord`, `renderAttachments`; see `media/34_c.png`) |
| Line icons instead of emojis (35) | NCMR | inline SVG icons in `templates/nonconformance/workspace.html` |

> Important: **CAPA is NOT the reference for tab names/URLs.** CAPA currently uses one page with `?tab=` and prefixed names ("CAPA Registry", "CAPA Records"). Point 2 is a decision that *CAPA itself will also change*; copy CAPA's visuals, not its tab naming/routing.

## D. STRICT RULES (non-negotiable)

1. **Do not break anything that already works.** This is a *consistency* task, not a refactor. Change only what a numbered point requires, in the smallest way that achieves it. No drive-by cleanups, renames, reformatting, dependency changes or "while I'm here" fixes. **If a point is already implemented in the current module (it already matches the decision/screenshot), leave it exactly as it is** - do not re-implement, "improve" or restyle it; just mark it "already consistent" in the audit. Only the gaps get changed.
2. **Never change behaviour/data/compliance logic for the sake of looks.** Workflow state machines, stage gating, e-signatures (21 CFR Part 11), audit-log writes, role/permission checks, validation, API contracts, models/migrations, and stored `stage_data`/`signatures`/`audit_log` JSON must keep working exactly as before. UI-only changes should stay UI-only. If a point seems to require a backend/model change, stop and ask first. The only backend exceptions the team has approved are: **(a) point 26** - a module that fakes signing (e.g. NCMR before its 2026-11-29 pass, which accepted initials/no password) must verify the user's real account password using the same one-time proof mechanism Deviation uses (`/auth/iam/reauthenticate/` -> `proof_store().consume()`, see `modules/deviation/services.py::verify_proof`); the data recorded in `signatures`/`audit_log` must stay identical in shape, and this must be done as its **own separate step with tests**, because existing tests/demo scripts that sign without a password will need updating and the real Cognito check cannot be fully tested locally (Cognito bypass); **(b) point 8** - only if a module's ID generator is wrong, and only after proposing it in the audit and getting approval.
3. **Audit trail and signatures must remain complete and immutable.** Point 19 changes where/how they are *displayed*, never what is recorded or who can see it.
4. **Don't touch shared files without asking.** Files used by every module (`templates/base.html`, `templates/partials/*`, `templates/qmsui/partials/*`, shared CSS/JS under `static/qmsui/` that other modules load, `config/*`, `platform_apps/*`) are shared with other developers who are doing the same audit. Prefer changes scoped to the current module's own templates/CSS/JS. If a fix truly needs a shared file, tell the user, explain the blast radius, and wait for approval.
5. **Do not remove or rename URL names/routes that other code, tests, the IAM route table (`platform_apps/iam/routes.py`) or the sidebar rely on.** When adding the per-tab routes (point 2), keep the old URLs working (redirect) and register the new routes wherever the module's existing routes are registered.
6. **Existing records must keep working.** E.g. new ID format (point 8) applies to newly generated IDs only; never rewrite or migrate existing records' numbers without explicit approval.
7. **Cognito bypass files** - `cognito_auth/identity.py`, `platform_apps/iam/adapters/cognito.py`, `platform_apps/iam/services/authz.py`, `platform_apps/iam/services/role_members.py` - are intentionally modified locally. **Never stage, commit, restore or edit them.** Never run `git reset --hard` / `git checkout .`.
8. **No Node/npm/build step.** Frontend is Django templates + vanilla JS + CSS. Don't add libraries; for charts reuse whatever the project already uses (check `static/` and existing Overview tabs).
9. **Do not commit or push** unless the user asks. When git commands are needed, print them in the reply for the user to run.
10. **Don't guess silently.** If a point is ambiguous for this module, or the screenshot and text disagree, pick the least-invasive interpretation, state it clearly in your summary, and ask when the choice is risky.
11. **Reference modules are read-only.** When copying a pattern from another module (e.g. dropdown CSS from Field Actions, approvers CSS from Internal Audit, card styling from Vigilance), **copy/adapt the styles and markup into the current module's own files**. Never edit the reference module's files and never make the current module depend on another module's CSS/JS file unless the user approves.
12. **Preserve form and filter behaviour when restyling controls.** For point 23 (custom dropdown look, **including filter and rows-per-page dropdowns - filtering, sorting and pagination must work as before**) keep the native `<select>` as the source of truth (same value, same `change` events, same `required`/`disabled` handling, same saved data), keep dependent dropdowns working (e.g. country following region), keyboard access (arrow keys, Enter, Esc, Tab), close-on-outside-click, and Save Draft/Submit payloads exactly as before. Single "I confirm..." checkboxes (including the e-signature confirmation) are **not** multi-selects and stay as they are.

## E. Method (follow this order)

1. Read this README fully and **look at every image** in `media/`.
2. Read `claude-stuff/notes/` for a note on the current module, and `DOCS/HANDOFF.md`.
3. **Audit first, no edits:** for the current module, go through points 1-35 (24 is ON HOLD: just list it as "on hold") and produce a checklist: *already consistent / needs change / not applicable (why)*, with the file(s) involved. Show it to the user and get a go-ahead unless they said to proceed directly.
4. Implement point by point (small, reviewable steps). After each point, re-check the pages you touched. **Recommended order:** point 22 first (form containers/backgrounds - points 16 and 25 depend on it), then 16 and 25, then the rest (1-15, 17-21, 23, 29-35), then the dossier points 27 and 28 together, and point 26 **last** (it includes the real-password backend step). Skip 24 (on hold).
5. **Verify before claiming done** (from `lexim-clarit/`, Python 3.11 venv):
   - `python manage.py check` -> 0 issues
   - `python manage.py test tests.<relevant_test_module> --keepdb` -> all pass
   - Open the module in the browser: no JS console errors; click through registry, every tab, initiation flow, one existing record, save draft, submit/sign flow, audit panel, action menu, dossier (on screen **and** in print preview). Also check at 50% zoom (point 4) and a narrow window.
   - `git status`: the 4 Cognito bypass files untouched/unstaged; only intended files changed.
6. Finish with a short report: what changed per point (files), what was skipped/not applicable and why, anything needing a decision, and anything you noticed in shared code or other modules but deliberately did not touch.

## F. Working interpretations of unclear points (edit if the team decides otherwise)

These resolve small contradictions/gaps in the notes below so agents behave consistently. **If the user states a different decision, the user wins.** This section also overrides any contradictory or vague wording in the numbered points below.

- **Canonical tabs and order** (point 2 lists four, point 9 adds Records): `Registry`, `Overview`, `Needs Attention`, `Records`, `Administration` - same as the Field Actions reference. Registry is the default landing tab. `Needs Attention` exists in **every** module (every user has tasks in whichever module they work in): it lists the records the logged-in user must act on (approve, review, sign, complete). If nothing is pending, show a friendly empty state - never hide the tab.
- **Needs Attention sections (2)**, in this order: **Assigned to Me** (records awaiting the logged-in user's action), **Due in 7 Days**, **Overdue**, **Pending Extension Requests**. Show only the sections the module has data for, and never add a field or feature just to fill one. All rows come from real records. The tab shows a **red count** when something is waiting. Working example for a module with one section: NCMR shows **Assigned to Me** only, because it stores no due date and has no extension request. Working example with all four: Deviation (`attention_groups()` and `attention_count()` in `modules/deviation/services.py`). Its red count is the records in **Assigned to Me**, each counted once. **Due in 7 Days** and **Overdue** also list a record when one of its action items is due soon or late (for the item's assignee and the record's QA Engineer), with a **Why it is here** column; a record is listed once, Overdue first.
- **Centering (4)**: page width/centering is set **per module** in that module's own wrapper/CSS (not in `base.html`), so fix it in the current module only: constrain the page content to a max-width container with `margin: 0 auto` (CAPA's content width is the model) so it stays centered when zoomed out. No shared-file edit is needed.
- **Tab URLs**: each tab gets its own route and template, e.g. `/<module>/` (registry), `/<module>/overview/`, `/<module>/attention/`, `/<module>/records/`, `/<module>/admin/` (the pattern Deviation and Field Actions already use). Old `?tab=` links must redirect.
- **Administration tab (11)**: keep the tab visible; clicking it shows an "under development until RBAC is complete" message (alert/modal) and does not navigate or load a page.
- **Initiation page header (1, 12)**: same header card as the module page (icon + module title, no ISO/FDA line, no "?" icon, no one-line description). Right side shows only the contextual button(s), e.g. `Back to <Module>`, **green like every button (point 17)**, with the size, shape and icon of the CAPA header button. **"Save Progress" is not in the header** (point 12: only one save-draft button, at the bottom of the form).
- **Number/ID in tables (6)**: plain text, not a link, no underline, dark/black, same style as `media/6.png` (the CAPA number cell). Opening the record is done through the row Action menu -> "Open Workspace". Also update any helper text such as "Underlined numbers open the full record workspace" so it no longer claims numbers are clickable.
- **Step progress bar (13)**: show only the step title (e.g. "Capture", "Containment"), no leading number, no "Stage/Phase N" text. Lock/state icons may stay; a locked step uses a **plain line lock icon, never an emoji** (point 35), and the active step is greenish (point 33). **Step headings have no numbers either**: the workspace step heading and the left record panel show only the title ("Capture the nonconformance", not "1. Capture the nonconformance"), with no number circle. Do not change the registry's "Stage" column text. **Approver view:** when the logged-in user is on a record **only as an approver**, hide the whole progress bar, both while their decision is pending and after it. People who fill in the record's steps still see it, **except on a step where they are only making a review or approval decision**: there the bar is hidden too, and it returns on the steps where they do the work (Deviation: the QA Engineer has no bar on the QA Engineer Review step, and has it again on Open and Closure). This changes only what is displayed. Reference: Nonconformance/NCMR (`isUserPureApprover()`, `hidesProgressBar()` and `renderStepper()` in `templates/nonconformance/workspace.html`) - `hidesProgressBar()` also covers an admin who is on the record only as a selected approver, and changes only what is shown.
- **ID format (8)**: `PREFIX-YYYY-NNNN` - prefix, year, then a **4-digit zero-padded sequence that counts up** and restarts each year (`NC-2026-0001`, `NC-2026-0002` ... `NC-2026-0077`; past 9999 it simply grows). 4 digits is the standard because CAPA (`CAPA-2026-0163`) and NCMR already use it; Field Actions currently uses 3 digits (`FA-2026-001`) but that is another developer's module. Only change a module whose *new* IDs don't follow this (hex suffixes, wrong padding, etc.). Note the generator is backend logic (the standard helper is `platform_apps.numbering.services.next_number(org_guid, "<PREFIX>-<YEAR>", width=4)`; NCMR numbers may come from a DB trigger/service) - changing it is a backend change, so propose it and get approval first. Never renumber existing records.
- **Buttons (17)**: one consistent set - `Save Draft` (bottom only), `Save & Continue` / next-step button, and a short `Submit` or `Complete` on the final step. **Every button is the primary green**, including Save Draft, header buttons (Create, Back, Workspace, Dossier, Audit Trail), dossier buttons, upload / add / download buttons and row action buttons such as "Open in Workspace". **Warning buttons keep their warning colour**: red for Cancel record, Reject and Remove (NCMR also keeps its orange Reopen). **No small buttons**: do not shrink a button because it sits in a table, card, tab or action-item list. Not covered: tabs, pagination, dropdown controls, the row ⋮ menu, close × icons and shared panels (e.g. Feedback). *Not decided:* the colour of a dialog's "Cancel" / "Dismiss" button (NCMR keeps it white; Deviation made it green on 2026-12-02) - ask the user. **"Add an approver"** and similar add buttons are solid green too, not outlined. **A step's bottom buttons sit on one line**, right-aligned, at the bottom of the task column, at normal size (tighten only the side padding if needed; on a narrow window the last button may wrap). They do not float over the page. Same size, radius, hover, disabled and **loading-spinner** behaviour everywhere; every async button must disable itself and show a spinner while its request is in flight to prevent double submits. **Keep labels short (1-3 words) and sizes uniform - no long wordy buttons.** If a button currently has long text that stretches it (e.g. "Submit for QA Manager Approval"), shorten the visible label to the action ("Submit") and move the extra detail into a tooltip/`title`/helper copy - without changing what the button does. Don't change the button's handler or endpoint.
- **Tooltips (15)**: move helper text under inputs into an `i`/`?` tooltip only where it genuinely helps; very short/obvious hints can simply be dropped; any text that is a *validation or error message* stays visible.
- **Approvers table (18)**: with nobody added, the table shows one centred line, **No approvers added yet.**, under the column headings.
- **Audit Trail panel (19)**: the panel is there **from the first screen**, including a brand-new record, with a first entry such as "<Module> draft initiated.". If a module creates no record until the first save (Deviation), show that line and say it is recorded with the first save; never store an invented audit entry just to fill the panel.
- **Placeholders (14)**: remove only the literal `e.g.` prefix; keep the example (e.g. `e.g. Germany` -> `Germany`).
- **Registry columns, Action menu, Overview, Needs Attention (2, 10)**: the standard Registry columns are Number, Title, Source, Current Stage, Owner, Days Open, Target Due, Status, Action (Deviation is the reference). Use each module's equivalent existing data for each column; if a module has no such data, show "—" or skip the column and report it - **never add model fields or backend logic just to fill a column**. Action menu = Open Workspace, View Dossier, View Audit Trail; only show an item if that page already exists for the module (don't build new pages without asking). Overview (10): KPI bar = Open, Closed, Due, Overdue, Average Closure Time; charts = Monthly Performance and Yearly Performance (+ optionally one status breakdown) - 2-3 charts max, computed from the module's real data, no hard-coded numbers.
- **Point 21 scope**: "same margin/padding/font size/weight as CAPA" applies only to the elements covered by the other points (header, tabs, filter bar, table, buttons, forms). It is **not** a license to restyle the whole module.
- **Forms (22) - container/background reference only**: copy only the *structure and colours*: a white main card containing grey-ish section cards with a heading each. **Do not** copy anything else from the Complaints/Vigilance screenshots: helper text under fields (point 15 still applies), regulatory/"Auto" badges, ISO/regulation lines under headings, or `e.g.` placeholders (point 14 still applies). Sections/fields are whatever the current module already has - only wrap/style them. This is the foundation for 16 and 25: the info box (16) must be clearly visible (see "Info box (16)" below).
- **Info box (16)**: it sits **inside the white main card, under the first step's heading** - not as its own card above the workspace. Style: light grey panel with a thin border. On later steps it is **not** repeated on the right (task) side; it appears **once**, at the top of the first step's block in the left record panel (point 34). Date only, no time (CAPA's screenshot `16_c.png` shows a time - do not copy it).
- **Dropdowns (23)**: restyle to the Field Actions look (see rule 12 in section D). Functionality must be unchanged. This covers **every dropdown in the module**: forms, dialogs, **and the filter bars and rows-per-page ("10 / page") dropdowns on every tab** - no default browser dropdown stays. **This replaces any earlier module-level decision to keep filter dropdowns native.** The open menu must not be cut off by the filter bar or table. Multi-select (24) is still on hold. Dropdowns that live in shared files follow rule 4 (ask first).
- **Action menu (2)**: the row menu button is **three vertical dots (⋮)**. Every option has an icon in one matching style: Open Workspace (folder) and View Dossier (document) as in `media/2.png`, and a fitting icon in the same style for View Audit Trail. `2.png` shows only two options - **do not remove View Audit Trail** (the existing rule still applies: show only items whose page exists). Use inline/existing icons, no new library. Opening, closing, keyboard use and not being clipped by the table must keep working. A module may build this menu in more than one place (Deviation: `templates/deviation/_row_menu.html` **and** `DV.rowMenu` in `static/qmsui/js/deviation_common.js`) - update all of them.
- **Section headings in the left record panel (30)**: in the workspace, at every stage, make the section headings of the read-only record on the left (e.g. "A. EVENT AND CONTAINMENT", "B. Impact and Risk (ISO 14971)") **larger and comfortable to read, but still a little smaller than the step heading** (e.g. "INTAKE"). **Colour: the normal dark text colour, not green or any other colour** (updated 2026-12-03). Field labels and values do not change size - if headings share a style with labels (Deviation's `docSections()` uses the same `k` class for both), give the headings their own style. **No letters or numbers in front of these headings** ("Event and Containment", not "A. Event and Containment"), as in the dossier (updated 2026-12-03; this was decided for the left record panel only - the editable form's section headings were not discussed). The size change must not leak into the dossier, which follows point 27.
- **Long titles in tables (31)**: applies to the **Title** column in **Registry, Needs Attention and Records**. A long title stays on one line and ends in "..."; hovering shows the full title. Cut by the available width (CSS), **not** a fixed character count, and do not shorten the data: search, sort and any export use the full title, and the workspace, dossier and print show it in full. **The table must look even: consistent column spacing, no large blank gaps between columns (including after the "...") and no leftover space at the table edge** (point 5). Only Title is shortened; it takes the width the other columns leave and shrinks first, so that Source, Stage, Owner etc. do not wrap when there is room. On narrow screens they may wrap, or the table may scroll sideways inside its card. The Action menu must not get clipped.
- **Status capsules (32)**: **all status capsules in the module are neutral: grey background, black text** - in tables, cards, panels and anywhere else, for **every** status (Open, Closed, Draft, Overdue, Pending, Approved, Rejected, Completed, Cancelled, etc.). One single neutral style, no red/green/yellow/blue. Change colour only: the status words, capsule shape, status values, filters and logic stay (keep class names that scripts rely on). Things that are not status capsules (buttons, required `*`, error messages, banners, charts, KPI numbers, selected multi-select values) are not covered by this point. **Point 27 is unchanged:** the dossier has no colour and shows statuses as plain black text without a capsule shape.
- **Outdated parts of older screenshots**: where a screenshot added for one point shows something a later point changed, **the later point wins**: default browser dropdown lists (`3.png`, `9.png`) -> point 23; coloured status capsules (`4.png`, `5_b.png`, `5_c.png`, `9.png`) -> point 32; linked record numbers (`5_a.png`, `5_b.png`, `5_c.png`, `29.png`) -> point 6; horizontal "⋯" menu buttons (e.g. `32.png`) -> vertical ⋮ (point 2); white or dark-blue buttons -> green (point 17); an info box outside the main card -> point 16; numbered step headings -> points 13 and 34; emoji icons -> point 35; green or lettered headings in the left record panel (`30.png`) -> point 30. Everything else those screenshots show for their own point still applies.
- **Page background and cards (33)**: grey page, white cards, in **every** system theme. A module must not force white backgrounds (or any other override) under `prefers-color-scheme: dark` - that was the cause of NCMR's all-white page. Check the screens in both light and dark system modes.
- **Left record panel (34)**: one card "<Module> Record" with the record number, and two tabs: **Completed steps** and **Attachments**. One block per completed step, headed by the title only (no numbers, no number circle; heading size per point 30). Files are listed on the Attachments tab with a line icon and a green Download button with a real download icon. Change the look only: all content already shown there must still be shown. **Comments** are the last block under Completed steps: a block headed "Comments" with one white bordered box per comment, the name in bold on the left, the step and time on the right, the text below. **Labels use the free space:** an answer that is alone, or one of two, on its row stretches over the empty space so its label stays on one line; full rows of three stay three across.
- **Icons, not emojis (35)**: every emoji used as an icon (lock, hourglass, warning, document, folder, paperclip, download) becomes a line icon in the module's own markup. Plain text symbols (✓, arrows) are not emojis. Emojis typed by users in their data are left alone.
- **Multi-select (24) - ON HOLD**: the team has not decided the multi-select UI yet. **Do not implement, and leave existing checkbox groups untouched.** (Known instance: Deviation "Markets where the product was distributed"; NCMR has none.)
- **Comments & Attachments (25)**: target = `media/25_a.png` (Vigilance), same block as NCMR's `25_b.png` but without point 22 applied. After point 22 is done, compare the block with Vigilance's real CSS and fix any remaining difference (e.g. the "No files attached yet." text colour/size/weight, heading weight) by matching Vigilance's values. Point 22 alone only fixes container/background colours. **No Post button:** the block has no separate Post / Add comment button. Typed comments and chosen files are saved with `Save Draft`, the `Save & Continue` / `Submit` button, or the signature. What gets recorded (author, time, step, audit entry) stays as it is.
- **Approval / Review screen (26)**: stays **inside the existing workspace window** (no new page/route). Layout: record summary (read-only) on the left, Review Decision card on the right. The Audit Trail / Signatures right-side collapsible panel (point 19) is unchanged. Review card: Decision (Approve / Reject), Review Comments / Justification, 21 CFR Part 11 e-signature box (Email ID read-only + real account Password + confirm checkbox). **The confirm checkbox sentence is the same everywhere a signature is asked for** (review card, cancel dialog, any sign pop-up with a checkbox): "I confirm that this electronic signature is the legally binding equivalent of my handwritten signature." **Asterisks:** Decision, Email, Password and the confirm checkbox keep their red `*` (always required); the Comments/Justification field shows the red `*` and is mandatory **only when Reject is selected**, optional (no `*`) when Approve. A rejection reason is mandatory on reject. **Button label:** "Sign & Confirm Approval" when Approve is selected, "Sign & Reject" when Reject is selected (changes with the Decision dropdown). Signing must use the user's real login password (point 26 backend exception in section D rule 2). Comments & Attachments appear at the bottom of every stage, **with one exception: the person making a review or approval decision. For them the Review Decision card is the only place to type or attach, so do not also show a Comments & Attachments box on that screen. Comments and files already saved show read-only with the record.** Use existing fields; if a stage has no storage for them, ask before adding any.
- **No initials as a signature (26, 27):** typing initials never counts as signing; signing uses the real account password. Accordingly, **the "Account Initials" column is dropped from the dossier's signature table** (it is visible in NCMR's `27_c.png` - do not copy it, and NCMR removed it in its 2026-11-29 pass, together with its real-password step). This changes the display only: stored signature data, including any initials already saved, is never edited or deleted. Removing the column does **not** by itself make a module's signing real.
- **Dossier layout (27):** the whole dossier page follows NCMR's layout: the buttons at the top (Back to Workspace, Print / Save PDF, Edit in Workspace); the white sheet; the title block (top line, "... Dossier: <NUMBER>", record title, generated time, lifecycle state, divider); section headings with dividers; label-and-value rows; long text in grey boxes; tables with grey header rows; and NCMR's font sizes and weights. **Layout only:** each module keeps its own sections and fields; which buttons appear follows the module's existing permissions and record locks (never enable editing just because NCMR shows the button); dates stay readable (do not copy raw values like `07:50:25.034922+00:00`). **No section numbers or letters:** remove the leading "1.", "2." (and sub-section letters such as "A.", "B.") from headings only - numbers inside data (record numbers, stage names such as "Stage 3 · Evaluation", text the user typed) stay.
- **Dossier colours (27):** everything on the white sheet is black text, including lifecycle state, quantities, decisions, cancellation rows, category labels/chips (plain text) and links. **It must still look good and be easy to scan:** use font weight and size, spacing, dividers, borders and light grey backgrounds (table headers, long-text boxes) for hierarchy. File names stay clickable and are **black and underlined** so they look clickable. The buttons above the sheet keep their normal colours.
- **Regulatory citations in the dossier (27):** ISO/FDA text stays in the dossier where the module already has it (e.g. NCMR's top line and headings), in black - point 1's removal applies to page headers, not the dossier. **Never invent a citation and never borrow another module's.** A module without approved citations uses the top line "Quality Management System Record" with plain headings; citations can be added later only from text the PM/QA approved. (The team-decided heading "21 CFR Part 11 Electronic Signatures Audit Trail" in point 28 is used by every module.)
- **Dossier signature table (27, 28):** columns, in this order: **Workflow Stage, Signer Name & Role, Signing Timestamp, Regulatory Meaning**. Keep every signature row, including cancellation rows. Use the module's existing data: if the signature record does not store the role signed as, show name (and email); **never fill in the person's current role**, it may differ from the role they signed in. No new model fields. Label the time zone truthfully (write "(UTC)" only if the values shown are UTC).
- **Dossier ending (28):** the last two sections of every dossier, in this order, with nothing after them: **Supporting Attachments & Uploaded Evidence Files**, then **21 CFR Part 11 Electronic Signatures Audit Trail**. Attachment table columns (Field Actions structure): Attachment Name, Category / Context, Size, Uploaded By, Upload Date - fill from what the module stores, "—" otherwise. List the record's files from every step that is relevant to that module, each file once; show an empty state such as "No external files attached." if there are none. Passing already-stored data to the dossier for read-only display is allowed (no model or stored-data change); use the existing file links and **never show anyone a file they cannot already access**. Do not remove existing dossier content such as saved comments (they go under **Comments**, see the next rule); if files are also shown elsewhere in the dossier (links beside a step's own entry), mention it in the audit.
- **Dossier comments (27, 28):** if a module saves general comments, show their text in a **Comments** section just before Supporting Attachments, with the writer, step, date and time. If a record has none, show "No comments." **Do not repeat a file list there: files go in the attachments table.** Links beside a step's own entry (review, approval, action item) stay. Entries with only files are not listed under Comments. A module that doesn't save general comments has no Comments section. This applies to the **dossier only**; the workspace keeps **Comments & Attachments** (point 25). A module that saves comments or files which its dossier does not show yet has to show them (NCMR does since its 2026-11-29 pass); check how they are stored first. Working example: Deviation (`dossierHTML()` in `static/qmsui/js/deviation_workspace.js`).
- **Dossier safety (27, 28):** change the dossier only. If it shares rendering code or CSS with another screen (e.g. Deviation's `docHTML()` in `deviation_workspace.js` also draws the record on the left of the workspace, which approvers read), the other screen must look and behave exactly as before. Existing print behaviour (e.g. repeating record number, page numbers) must keep working.
- **Records tab columns (29):** exactly **Number, Title, Source, Owner, Action**. The **Records tab only** - the Registry stays as it is. Keep search, Year, Month and **Status** filters (Status still works although it has no column), rows-per-page and pagination as they are. Use the module's existing data ("—" if missing); the number stays plain black text (point 6) and the Action menu stays the same. Do not copy anything else from `29.png` (blue ID link, breadcrumb, subtitle, fonts). Point 29 overrides the columns shown in `9.png`. If a module's PM acceptance criteria ask for other Records columns, this team decision wins - tell the user so the PM can be informed.

## G. Per-module status (update only when the user asks)

| Point | NCMR | Deviation | Manufacturing |
|---|---|---|---|
| 1 Header | ☐ | ☐ | ☐ |
| 2 Tabs as routes + names | ☐ | ☐ | ☐ |
| 3 Filter bar | ☐ | ☐ | ☐ |
| 4 Centered layout | ☐ | ☐ | ☐ |
| 5 Table footer/pagination | ☐ | ☐ | ☐ |
| 6 No ID hyperlink | ☐ | ☐ | ☐ |
| 7 Registry has no side box | ☐ | ☐ | ☐ |
| 8 ID format | ☐ | ☐ | ☐ |
| 9 Records tab (table + filters) | ☐ | ☐ | ☐ |
| 10 Overview (KPIs + 2-3 charts) | ☐ | ☐ | ☐ |
| 11 Administration placeholder | ☐ | ☐ | ☐ |
| 12 Single draft button | ☐ | ☐ | ☐ |
| 13 No info boxes / plain stepper | ☐ | ☐ | ☐ |
| 14 No "e.g." | ☐ | ☐ | ☐ |
| 15 Tooltips | ☐ | ☐ | ☐ |
| 16 Info box (ID, date, initiator) | ☐ | ☐ | ☐ |
| 17 Consistent buttons + spinners | ☐ | ☐ | ☐ |
| 18 Approvers UI | ☐ | ☐ | ☐ |
| 19 Audit/Signatures panel | ☐ | ☐ | ☐ |
| 20 No Master Data / Guidance card | ☐ | ☐ | ☐ |
| 21 CAPA spacing/fonts (scoped) | ☐ | ☐ | ☐ |
| 22 Form cards (white main + grey sections) | ☐ | ☐ | ☐ |
| 23 Dropdown look | ☐ | ☐ | ☐ |
| 24 Multi-select | ON HOLD | ON HOLD | ON HOLD |
| 25 Comments & Attachments block | ☐ | ☐ | ☐ |
| 26 Approval/Review screen + real password | ☐ | ☐ | ☐ |
| 27 Dossier (NCMR layout, no colour/numbers/initials) | ☐ | ☐ | ☐ |
| 28 Dossier ends with Attachments + Signatures | ☐ | ☐ | ☐ |
| 29 Records tab columns | ☐ | ☐ | ☐ |
| 30 Larger section headings in left record panel | ☐ | ☐ | ☐ |
| 31 Long titles shortened, even table | ☐ | ☐ | ☐ |
| 32 Neutral status capsules | ☐ | ☐ | ☐ |
| 33 Grey page, white cards, greenish active step | ☐ | ☐ | ☐ |
| 34 Left record panel (two tabs, no numbers) | ☐ | ☐ | ☐ |
| 35 Line icons instead of emojis | ☐ | ☐ | ☐ |

## H. Copy-paste prompt (use in any module/branch)

```text
Read DOCS/CONSISTENCY/README.md completely (sections A-I and all 35 points; point 24 is on hold) and look at every image in DOCS/CONSISTENCY/media/. Then make the module I'm currently working in (<MODULE NAME>, on the current git branch) UI-consistent with the decided points.

Rules: follow section D strictly. Change only what the points require, do not break or alter anything that already works (workflows, e-signatures, audit logs, permissions, URLs, data), do not edit shared files (base.html, partials, shared CSS/JS) or other modules without asking me, and never touch the 4 Cognito bypass files.

Step 1: do NOT edit yet - give me the audit checklist for this module (per point: already consistent / needs change / not applicable, with files). Step 2: after I approve, implement point by point, then run manage.py check, the relevant tests, and tell me what to click-test in the browser. Don't commit; print any git commands for me to run.
```

*(To skip the approval step, replace "Step 1/Step 2" with "audit and implement directly, then report".)*

**Shorter prompt for a module that already had a consistency pass** (fill in the module and the point numbers that are new or changed):

```text
Re-read DOCS/CONSISTENCY/README.md completely from disk, even if you read it before (all of sections A-I, plus all 35 points; do not rely on memory), and look at the images for points <NEW OR CHANGED POINTS>. A point listed here that was UPDATED since the last pass is not "already consistent" just because it was applied before. This module (<MODULE NAME>, on the current git branch) already had a consistency pass. Also read its note in claude-stuff/notes/. Now bring it up to date for points <NEW OR CHANGED POINTS>, and for any rule in section F that was added or changed since that pass.

Rules: follow section D strictly. Do not redo or restyle anything that is already consistent. Do not break anything that already works (workflows, e-signatures, audit logs, permissions, URLs, data, printing, other screens that share the same code), do not edit shared files or other modules without asking me, and never touch the 4 Cognito bypass files.

Step 1: do NOT edit yet - give me the audit checklist for those points and rules (already consistent / needs change / not applicable, with files), and tell me if you notice that something done earlier has regressed. Step 2: after I approve, implement, run manage.py check and the relevant tests, and tell me what to click-test in the browser. Don't commit; print any git commands for me to run.
```

## I. Change log (newest first)

**How to use it:** find when the current module had its last consistency pass (its note in `claude-stuff/notes/`, or ask the user), then check every entry after that - **both new points and updates to old points**. If unsure what exactly changed, run `git log -p -- README.md` inside `DOCS/CONSISTENCY/`. **Whenever this README's decisions change, add an entry here.**

| Date | New points | Updated points and rules |
|---|---|---|
| 2026-12-03 (Deviation) | - | From the Deviation work on the 2026-12-02 findings. **2**: due and overdue action items listed, "Why it is here". **13**: no progress bar while only reviewing. **17**: step buttons on one line; green add buttons. **18**: "No approvers added yet.". **19**: panel from the new-record screen. **30**: left-panel headings black, no letters (**replaces** "keep colour and letters"). **34**: comments block; labels use free space |
| 2026-12-03 | 33 (grey page and white cards), 34 (left record panel), 35 (line icons, not emojis) | From the 2026-12-02 findings, as applied in NCMR. **1/17**: all buttons green and one size, warnings keep their colour. **2**: Needs Attention sections and red count. **13**: no numbers in step headings; plain lock icon. **16**: info box inside the main card. **26**: one e-signature checkbox sentence |
| 2026-11-29 | - | No decision changed. Status wording only: NCMR now has points 1-32 applied (24 on hold) on its `ncmr` branch (sections A, D2(a), F and the notes under points 27 and 28) |
| 2026-11-28 | - | **27/28**: the dossier shows saved comment text in a **Comments** section before the last two sections, with no repeated file list there (files are in the attachments table); the workspace is unchanged |
| 2026-11-28 | 30 (larger section headings), 31 (long titles shortened), 32 (neutral status capsules) | **2**: Action menu icons, vertical ⋮ button. **23**: new dropdown look also for filter bars and rows-per-page. **27**: sub-section letters ("A.", "B.") also removed in the dossier |
| 2026-11-27 | 27 (dossier layout), 28 (dossier ending), 29 (Records columns) | **26/27**: no "Account Initials" column. Clarified dossier colours, citations, signature table; added the shorter prompt in H |
| 2026-11-27 | - | **13**: approver view has no progress bar. **25**: no Post button. **25/26**: one comment input on review screens |
| 2026-11-25 | 21-26 (24 on hold) | **2** (Registry columns, Action menu, Needs Attention), **10**, **16**, **18** expanded; sections D/F clarified |
| 2026-11-24 | 20 | - |
| 2026-11-23 | 1-19 | First version with the AI-agent briefing |

---

## Decided points

1. Keep the header section as CAPA - remove things like the ISO FDA green line (if there's any), question mark (if there's any), and button; it should be the same. Hover effect/color should be the same as the CAPA header!

- for eg: "ISO 13485:2016 §8.5.2 · FDA 21 CFR §820.100 · ISO 14971 · 21 CFR PART 11" - remove these stuff.

- make sure you see the header during the initiate page as well, there it should also be consistent! (just the buttons will get change as per the page like if its the initiation page then the button will be Back.. and etc. this is easy hope you will figure out)

- let me repeat- In the header, when we start or initiate the form, the header section should be the same as what I described for the main page of the modules; only the icon on the left-side heading and the button should work exactly how they do when we hover (Capa). We don't want the iso fda text etc. as i mentioned above, no question mark icon, no single-line description. Save progress, buttons back to Capa, or the back button color hover should be consistent.

> **Clarification (final):** on the initiation page the header shows only the module icon + title and a **Back** button (no "Save Progress" there). Saving a draft is done by one `Save Draft` button at the **bottom** of the form (point 12).

> **Update 2026-12-02:** the header buttons are **green** (point 17). The rest of this point is unchanged.

![Media for point 1](media/1.png)

<hr/>

2. The tab system should have separate HTML and URL: So like those tabs: the Registry, Overview, Records, etc.. (across all modules) are in one page only, so it should be like it should have separate URL/route, so if they want so they could open dedicatedly that tab only in any different page.

- Margin padding, fonts, size, etc. should remain the same as in CAPA 

- Tab names will be consistent, like remove the module prefix from the tab names (eg. CAPA Records, NCMR Records NO!, it should be simple - Records, Registry.. like that across all the modules - Heading should be only “Registry no prefix of Module name”). So these are the tabs that should be (this first list omits Records; the **final** tab set and order is Registry, Overview, Needs Attention, Records, Administration - see "Main Page structure" below and section F): 
    - Overview
    - Registry
    - Needs Attention (**every** module has this tab; users see here what they have to approve, review or act on - see the "Needs Attention Tab/Page" bullets below)
    - Administration 

- The Main Page structure - just to sum up:
    - The module/ page should have the following TABS for every module:
        - Registry - To display all documents in a tabular format.
        - overview - To display the module's performance and status through dynamic graphs.
        - needs attention - To highlight documents requiring action.
        - records - To maintain year-wise and month-wise records.
        - Administration - To manage module-specific settings and responsibilities.

- **The Registry should display all documents in a standard table with the following columns: Number, Title, Source, Current Stage, Owner, Days Open,Target Due Date, Status, Action** (this is correctly implemented in Deviation currently)
    - The Registry layout/UI should remain the same across all modules.

- Action (3-dot menu): (And here make sure beside the options there should be there respective icons as well.)
    - Open Workspace
    - View Dossier
    - View Audit Trail

> **Clarification:** the menu button is **three vertical dots (⋮)**. Keep all three options, each with an icon (the screenshot shows only two). Details in section F, "Action menu (2)".

> **Update 2026-12-02 (Needs Attention):** the sections are **Assigned to Me, Due in 7 Days, Overdue, Pending Extension Requests**; show only those the module has data for; show a red count on the tab. Details in section F, "Needs Attention sections (2)".
>
> **Update 2026-12-03:** records with an action item due soon or late are listed too, with the reason. Details in section F, "Needs Attention sections (2)".

![Media for point 2 - Needs Attention with the red count and the reason column (Deviation)](media/2_b.png)

![Media for point 2 (The Action menu option icons)](media/2.png)

- Needs Attention Tab/Page: This section should highlight documents that require immediate attention.

    - It should include:
        - Documents approaching their due date (within the next 7 days).
        - Overdue Documents.
        - Pending Extension Requests.
The information and requirements should be customized according to each module. Include only the categories the module actually has data for (e.g. skip "Pending Extension Requests" if the module has no extension feature), plus records awaiting the logged-in user's action.

<hr/>

3. Filter Bar (search, filter, no. of pages) should be the same as CAPA in all across the modules; look for the margin padding and space above and below that section ( space of tabs and header, space between Table and Filter bar and make sure everything's consistent across all the modules)

> **Note:** the open dropdown list in this screenshot is the old browser default. Dropdowns, including filter and rows-per-page ones, now use the look from **point 23**.

![Media for point 3](media/3.png)

<hr/>

4. The page and the content in it, like everything is not center-aligned: See as we zoom out they are going to top left - see the image: So instead it should be centered.

![Media for point 4](media/4.png)

<hr/>

5. There should not be any space at the end when records end in the table - so there's currently spaces/gap left say let's see in NCMR like when a defect title is short and another is a little large so it leaves gap there in the table so this should not be there, and also the page number and footer section margins, etc., are not consistent;. So i'd say and what is decided is - take the example/reference of the Complaint registry table: just remove the extra margin from the left, right, and top and all so that it has the same pagination across all.

![Media for point 5 - there's currently spaces/gap left](media/5_a.png)
![Media for point 5](media/5_b.png)
![Media for point 5 - Remove that extra margin from left, right](media/5_c.png)

<hr/>

6. The Number Hyperlink fix (NCMR, Complaints etc..): So actually currently in lot places/modules there is hyperlink in the number so like clicking on that it is opening the clicked respective record/workspace - say NC-2026-0077, CMP-2026-T5-62ea0c etc.. SO remove the hyperlink from the modules - the number or whatever the ID is; make it black and bold normal; the rest will be as is. This is because already you know in the actions menu there is 'Open Workspace' so it is cool.

- make like this, simple no hyperlink:

![Media for point 6](media/6.png)

<hr/>

7. The registry Page will be like CAPA: no right-side section (like in NCMR that MRB Governance slider/box remove that - we do not have to add it anywhere), no left section, nothing like this:

![Media for point 7](media/7.png)

<hr/>

8. In the Number or ID, like CAPA number or complaint number or NCMR etc.. The format of the number should be Name-YEAR-number that's it and its already working fine in some modules i guess - (NC-2026-0077, etc).

<hr/>

9. The Records Tab - The year, months, and all filteration: So in some modules its folder based like 2025, 2026 boxes folders etc.. BUT now its decided to keep that tabular view with filters for different years and months etc. so for the reference see how it is done in - "Advisory Notices, Field Actions and Recalls" module, below is the screenshot for your reference: So see like this tabular view the records tab will be like this.

> **Columns:** this point decides the tabular view and its filters; the Records tab **columns are decided by point 29**.

![Media for point 9](media/9.png)

<hr/>

10. Overview Tab: For this, what we are suggesting is to keep 2-3 charts and only the KPI bar for now (May vary things a little for other modules). When any advisor or customer who is using the products needs that. So this tab should show the Data Analysis of these things, not just that (not customised, but what it really should show based on every customer POV). So yeah make those graphs, progress bars and all for the Overview tab - based on that specific module whatever is relevant to that.

- The Overview page/tab should display the overall health and performance of each module through dynamic graphs.
Graphs should include:
- Total Open Documents
- Total Closed Documents
- Documents Due
- Overdue Documents
- Average Closure Time
- Monthly Performance
- Yearly Performance

The graphs should automatically update based on the module's data.

> **Clarification:** the KPI bar holds the count/number items (Open, Closed, Due, Overdue, Average Closure Time); the 2-3 charts are Monthly Performance and Yearly Performance (+ optionally a status breakdown). All numbers come from the module's real data; adapt to what the module actually tracks.


<hr/>

11. **(Final decision: the Administration tab stays visible; clicking it shows an "under development until RBAC is complete" message and does not navigate. It is not hidden.)** Administration Tab should be hidden until we complete all the modules and implement the RBAC (Role based access control) - so maybe keep the tab button over there but as someone clicks on it show an alert saying - the relevant message that under development after RBAC will done blah blah like that...

<hr/>

12. While initiation step - say of NCMR or whatever - Save progress and save draft are doing the same thing; there should be one single button out of the two. So - keep the draft button at the bottom only! no duplications.

<hr/>

13. Remove those boxes where it shows the CAPA number or NCMR number, status and the middle part in the image basically, those boxes NCMR number, Status, current stage, initiate date etc, these should not be there. Then, in the progress bar where it shows which step it is, we do not have to show the numbers like 1,2,3,4, and also we don't have to show the text like 'stage 1'...2.., things like Phase 1, 2.., etc only we have to show the headings - no 1,2,3.. number no text like stage, phase..etc...

![Media for point 13](media/13.png)

> **Approver view (details in section F, "Step progress bar (13)"):** a user who is on a record only as an approver does not see the progress bar at all, before or after deciding.

> **Update 2026-12-02:** step **headings** have no numbers either (workspace and left record panel), and a locked step shows a plain line lock icon, not an emoji.

![Media for point 13 - lock icon: A is wrong, B is right](media/13_b.png)

> **Update 2026-12-03:** no progress bar either on a step where the person is only making a review or approval decision, even if they work on later steps. Details in section F, "Step progress bar (13)".

![Media for point 13 - the QA Engineer's review step has no progress bar (Deviation)](media/13_c.png)

<hr/>

14. In the placeholders, remove the “e.g.” Let the example be there, but remove these "e.g." letters:

![Media for point 14](media/14.png)

<hr/>

15. Remove The text below the input fields and put that data into a tooltip with “?” icon or “i” icon (only wherever it is relevant/required) and if someone hovers it, it should show the text, the detail out there.

![Media for point 15](media/15.png)

<hr/>

16. For the Unique ID (CAPA no. , NCMR no.). Show auto-generated numbers like the image, but remove the time from initiation date. - Because see after point 13 those boxes will get removed right - so there should be a place where the relevant and important detail should be visible so:

![Media for point 16](media/16_a.png)

- And hey please make sure this mistake should not happen: Like the background color of the main page there (at back) and this box containing the - Deviation Number, Initiation Date, Initiator - its kinda like the same which is not looking good, the box is not visible uniquely its kinda looking attached to the background coz of the same colors. so i hope you got the issue, so this should not happen

![Media for point 16 - (the mistake)](media/16_b.png)

> **Rule:** the info box must be visibly distinct from the page background (e.g. white or clearly bordered card inside the page layout). Contents: Number (auto-generated; a "confirmed when you save" preview is fine for new records), Initiation Date (date only, no time, e.g. `25 Nov 2026`), Initiator. This depends on point 22 being applied first.

- This point (16) is connected to the point 22 so you will have better context once you read that as well.

> **Update 2026-12-02:** the box goes **inside the main card**, under the first step's heading, as a light grey panel with a thin border. Later steps show it once, at the top of the first step's block in the left record panel. Details in section F, "Info box (16)".

![Media for point 16 - the box inside the main card (CAPA); ignore the time](media/16_c.png)



<hr/>

17. Buttons for the next step should be the same for all the steps, and all the modules should have the same set of buttons (final set: `Save Draft`, `Save & Continue`, and `Submit`/`Complete` on the last step - see section F) - basically these next and all buttons should be consistent across all modules. A Complete or Submit button that is it what is required keep it short and simple, there is no need to make a large button with text in it - so make sure everything should be consistent the hover effects the loader and all.

- make sure every button should have a loading spinner effect, so that we could stop unnecessary repetitive clicks.

> **Update 2026-12-02:** **all buttons are green** (warnings stay red) and **one size** - no small buttons anywhere. Details in section F, "Buttons (17)".

![Media for point 17 - wrong: smaller Approve / Reject buttons](media/17_a.png)
![Media for point 17 - wrong: white and dark-blue buttons; Save & Continue shows the right green](media/17_b.png)

> **Update 2026-12-03:** a step's bottom buttons sit on **one line**; they do not float over the page. Details in section F, "Buttons (17)".

![Media for point 17 - wrong: the last button on a second line](media/17_c.png)
![Media for point 17 - right: all four on one line (Deviation)](media/17_d.png)

<hr/>

18. For adding the approvers, follow this UI below: i gues its in the audit and inspection module im not sure you can check and confirm it:, so make sure the places wherever the approvers adding is there so make sure that table and adding UI and all should be like this:

![Media for point 18](media/18_a.png)

and hey do not stretch the width of the 'Add Approver' button completely like this:

![Media for point 18](media/18_b.png)

Make this approver UI as i said exactly like media/18_a.png, see where the similar/identical UI is being used in the other module and implement it correctly.

> **Update 2026-12-03:** the "Add an approver" button is **solid green** (point 17), and an empty table says **No approvers added yet.** (`18_a.png` still shows the right layout).

![Media for point 18 - wrong: outlined button](media/18_c.png)
![Media for point 18 - right: empty line and solid green button (Deviation)](media/18_d.png)

<hr/>

19. Regarding the AUDIT TRAILS & SIGNATURES: So there's a new UI for this that is being decided to keep the audit trails: so for reference see the 'Advisory Notices, Field Actions and Recalls' module see how it can be slided/collapsed from the right side there so it should be like this across all the modules: and yeah also keep the signatures like in this way.

![Media for point 19](media/19_a.png)
![Media for point 19](media/19_b.png)

> **Update 2026-12-03:** the panel is there from the first screen of a new record, with its first entry. Details in section F, "Audit Trail panel (19)".

![Media for point 19 - wrong: no panel on a new record](media/19_c.png)
![Media for point 19 - right: panel and first entry on a new record (Deviation)](media/19_d.png)


<hr/>

20. Remove the "Master Data Inspection & Guidance" card (the box shown under the task panel on the workspace page: item, spec, critical component, approved supplier, regulatory authorizations) from the workspace. No replacement is needed; the form fields and dropdowns keep working exactly as before. After this, the only side content on the workspace is the Audit Trail / Signatures panel (point 19). Applies to any module whose workspace has a similar guidance / master-data info card under or beside the task area (first found in NCMR; CAPA's workspace also mentions "Guidance" - its owner should check).

![Media for point 20](media/20.png)

<hr/>

21. Margin, padding, font size, and weight should be the same as CAPA. *(Scope: only for the elements covered by the other points - header, tabs, filter bar, table, buttons, forms - not a global restyle of the module.)* Margin padding, fonts, size, etc. should remain the same as in CAPA 

<hr/>

22. For the Form UI: Take the 'Adverse Events & Vigilance' and 'Complaints' module for example/reference of how the form field(s) should look like - the card inside the main card with the specific headings, so on and so forth, like this UI.

![Media for point 22](media/22_a.png)

See focus on the colors and all how good it is loooking like theres the MAIN box that has background white i guess - then inside that whatever the section is its in one box in that MAIN box and those boxes inside the MAIN box has the color (greyisshh kinda) - which is imp coz that is differentiating and it looks good.

- and remember the points 16 - (this point (22) and the point 16 are kinda connected): if you implement this (22) then that media/16_a.png box (containing the - Deviation Number, Initiation Date, Initiator.) that should be properlly visible coz now we are fixing the background colors and the boxes and forms and all UI.

- SO yeah obviously this were just for reference - for other modules the sections can change coz they have different forms right? But yeah as you know this doc is for pointing out and deciding the Common UI consistency that we need to follow. So make sure whatever module you're working on implementing this, so make sure everything should allign and makes sense as per that module. 

![Media for point 22](media/22_b.png)

<hr/>

23. For Dropdown fields/options UI: Hey so wherever in the form the dropdown field is there, onclicking dropdown is opening and there are options to select - So its been decided to keep this UI like it is in the - 'Advisory Notices, Field Actions and Recalls' module' - this has the updated one. See in the screenshots:

- so yeah use this kinda UI for the dropdown fields. Make sure the functionality and logic and all should work correctly.

- and also implement this dropdown UI in the filteration section there in Registry Tab, and you know all the tabs wherever in the filteration there is the dropdown, use this new UI only. like the all records, show 10 pages and all. so yeah make sure wherever there is the dropdown, do not make it the default html dropdown, make it the new UI that is decided - functionality should properly work.

> **Clarification:** this is a look-and-feel change only. Keep the native `<select>` as the source of truth so values, `change` events, required/disabled state, dependent dropdowns and saved data work exactly as before (section D rule 12). Copy the styles into the current module's own CSS (rule 11).

> **Filter bars:** this includes the filter and "10 / page" dropdowns on every tab, replacing any earlier module-level decision to keep them as browser defaults. Filtering, sorting and pagination must work as before.

![Media for point 23](media/23_a.png)
![Media for point 23](media/23_b.png)

<hr/>

24. **ON HOLD - DO NOT IMPLEMENT YET. The multi-select UI has not been decided (the screenshot below shows the *current* checkbox grid, not the target). Leave existing checkbox groups untouched until the team updates this point.** Original note: Use this kinda dropdown in place of tick boxes where more than one thing needs to be selected: use a multi-select dropdown like this: (wherever it is needed):

![Media for point 24](media/24.png)

<hr/>

25. Comments & Attachments: For all the pages, wherever there is the comments and attachments section: itshould be like this: (It is implemented in Nonconformance/NCMR just only the background is not matched - so it will be fixed because we have the point 22 now so it will be fixed automatically and become consistent)

- make sure you've gotta fix the font weights and all please make it consitent - like see that 25_b.png there the 'No files attached yet' - this is looking so light, but in the 25_a.png its looking fine - is it because of the point 22 or what? like is it once the point 22 will be implemented this thing will also be fixed - okay so whatever it is analyse things correctly and then act accordingly - so you see how important it is to fix the UI background and all and make it consistent.

> **Clarification:** `25_a.png` is the target (Vigilance). `25_b.png` is the same block in NCMR *without* point 22 applied. Apply point 22 first, then compare with Vigilance's real CSS and match any remaining difference (e.g. the "No files attached yet." text looks lighter/smaller in `25_b` - that is a separate text style, not fixed by the background change alone). Heading size/weight and the grey-vs-white fill of the upload box should also end up identical to `25_a`.

> **No Post button:** comments and files are saved with `Save Draft`, `Save & Continue` / `Submit`, or the signature. There is no separate Post button.

![Media for point 25](media/25_a.png)
![Media for point 25](media/25_b.png)

<hr/>

26. For the Approval UI, Review Decision, accept, reject UI: So what's decided is that: wherever there is the approval step/stage for whoever assigned user - They should see a UI like this: left side there would be the document to read (the record summary) and at right side the Review Section: with youknow approve/reject (properly working). This was implemented under the 'Audits and Inspections' module so you can have a look into that as well for REFERENCE!

- MAKE SURE PLEASE DO NOT KEEP THOSE RED MANDATORY * INDICATORS: only when say user/approver - wants to reject then only make the justification/comment field mandatory/required - else if they are approving then keep the comments optional.

![Media for point 26](media/26.png)

- And also an important thing: see somewhere like say see in NCMR its the dummy signatures or say the SC-initials are taking as signing, so this should not be there. Use the actual Account password (password used by the user to login) to eSign/signoff approval decision.. This behaviour should be consistent accross all the modules. 

- If an approver rejects a document, providing a rejection reason must be mandatory.
- Comments and attachments should be available at the bottom of every stage.

> **Final clarifications for point 26 (these override the wording above):**
> - Approval stays **inside the existing workspace window** - no separate review page or new route. (Deviation already does approvals in the workspace; the audit should check whether the left-record / right-review layout is already there.)
> - Point 26 does **not** change the Audit Trail / Signatures collapsible right-side panel (point 19).
> - Red `*`: Decision, Email ID, Password and the confirm checkbox keep their `*` (always required). The **Comments / Justification** field shows `*` and is mandatory **only when Reject is selected**; when Approve is selected it is optional with no `*`.
> - Button label: **"Sign & Confirm Approval"** when Approve is selected, **"Sign & Reject"** when Reject is selected (it switches with the Decision dropdown).
> - Real account password check (approved backend change, separate step with tests - see section D rule 2).
> - Initials never count as a signature, so the dossier signature table has **no "Account Initials" column** (display only; stored data is untouched). See points 27-28 and section F.
> - **One place to type on a review screen:** for the person deciding, only the Review Decision card takes comments and files. "At the bottom of every stage" does **not** mean a second Comments & Attachments box under it. Comments and files already saved show read-only with the record.

> **Update 2026-12-02:** every e-signature confirm checkbox uses exactly: "I confirm that this electronic signature is the legally binding equivalent of my handwritten signature."

![Media for point 26 - the checkbox sentence](media/26_b.png)

<hr/>

27. Regarding the Dossier: The Dossier section/page should be like it is in NCMR (take NCMR for reference of layout and all everything), BUT with some little changes: that are:
- Do not keep any colors like red-colors words, any green color etc… So do not keep any colors in the Dossier at all, it should be normal black colored text and yeah with necessary font weights and sizes (keep them sizes and weights normal as it is do not mess anything else that is already being fixed!! - we’ve just decided that to remove them colors)
- And also one more thing, do not keep the numberings as well, like that “1…, 2 Immedia…” NO need of keeping the numberings, just the heading will do.
- so long story short: For Dossier we will take reference from NCMR, but no color and numbering.

> **Final clarifications (full rules in section F, "Dossier ..." bullets):** copy NCMR's **layout** only; every module keeps its own sections, button rules and data. All text on the white sheet is black (links black and underlined; grey backgrounds and dividers stay so it remains easy to read; buttons above the sheet keep their colours). Remove heading numbers only. Drop the "Account Initials" column; keep Workflow Stage, Signer Name & Role, Signing Timestamp and Regulatory Meaning. Keep citations a module already has, never invent or borrow any. Change the dossier only - other screens sharing its code, and printing, must keep working. NCMR's own dossier follows these since its 2026-11-29 pass.

![Media for point 27](media/27_a.png)
![Media for point 27](media/27_b.png)
![Media for point 27](media/27_c.png)

<hr/>

28. One more point for Dossier: at last there should be these two for all modules: First the Supporting Attachments & Uploaded Evidence Files and then the 21 CFR Part 11 Electronic Signatures Audit Trail - So currently the field action (Advisory Notices, Field Actions & Recalls) has the supporting attachments.. so take reference from there.

> make sure - build the supporting attachments and all as per the specific modules whatever is relevant to it.

> **Clarification:** Field Actions is the reference for the attachments table's **structure only** - the teal links, blue labels and heading numbers in the screenshots are not copied (point 27). NCMR's dossier has this section since its 2026-11-29 pass. Show only files the viewer can already access; no stored data changes.

> **Comments in the dossier (details in section F, "Dossier comments"):** saved comment text goes in a **Comments** section just before these two. Files are listed only in the attachments table, so no second file list sits under Comments.

![Media for point 28](media/28_a.png)
![Media for point 28](media/28_b.png)

<hr/>

29. Regarding the Records Tab: So currently as we’ve decided for the records tab, so Records tab and the Registry tab are looking almost the same (on the basis of columns if we say) - So for the RECORDS tab Let's keep these columns: Number, title, Source, Owner, Action(menu) - FOR RECORDS TAB/PAGE/SECTION ONLY. Registry untouched.

> the image/screenshot is just for reference from some other UI, understand and Focus on the concept.

> **Clarification:** the columns are **Number, Title, Source, Owner, Action**. Search, Year, Month and Status filters stay as they are. From the screenshot take only the column idea - not the blue ID link (point 6), breadcrumb, subtitle or fonts.

![Media for point 29](media/29.png)

<hr/>

30. Regarding the font size and all: SO actually see in the workspace as any user opens at any stage, so at the left box you know where all the things are there listed from starting stage to present stage ok - so see the "A. EVENT AND CONTAINMENT", "B. Impact and Risk (ISO 14971)" you know these headings they are looking a bit small, so like increase the font size here, it should be visible properly and comforting to the eyes.

> **Clarification (screenshot = current state):** make these section headings larger but still a little smaller than "INTAKE"; keep their colour; field labels stay as they are. "A.", "B." stay in the workspace and are removed in the dossier. Details in section F.

![Media for point 30](media/30.png)

> **Update 2026-12-03 (replaces "keep their colour" and "A.", "B." stay above):** these headings are in the **normal dark text colour** with **no letters or numbers**.

![Media for point 30 - wrong: green heading with a letter](media/30_b.png)
![Media for point 30 - right: black heading without a letter (Deviation)](media/30_c.png)

<hr/>

31. Regarding the Text(long)/title in the Registry Tab's Table: So see in the registry tab table like as we've decided to make sure that the gaps are not inconsistent between the columns and all, so i currently its like its warping the text if it is getting long, let's say example of: see the Title: "Thermal curing oven temperature excursion above upper specification limit during distal tip bonding" - so see the title is long, so its wraping up the text in new lines ok - but let's do this - something else have been decided for this that is: if the length is too long so let's cut the title - show the words until a point and then show three dots (...) like: Thermal curing oven temperature excursion above... something like that (this was example - you have to maintain it as per that the table look consistent - no extra gaps should be in between columns and etc.)

> **Clarification (screenshot = current state):** applies to the Title column in Registry, Needs Attention and Records. One line ending in "...", full title on hover, cut by available width. Only Title is shortened. The table stays even, with no extra gaps. Details in section F.

![Media for point 31](media/31.png)

<hr/>

32. Regarding the Capusles (Open, Closed..) of the Status Column: so what have been decided is See currently/previously these status capsules,- open, closed, and all - all these were, colored like reddish colored, greenish colored, and etc - So we have decided to not to put these colors - Let's keep it simple, minimal, a neutral color for all status like greyisshh is good - simple black text and grey bg.

> **Clarification (screenshot = current state):** **all** status capsules in the module, in tables and everywhere else, become grey with black text. Point 27 is unchanged: the dossier stays without colour, with statuses as plain black text. Details in section F.

![Media for point 32](media/32.png)

<hr/>

33. Page background and cards: the main page background is a little **grey**, and the cards on it are **white** - the same in every module. The active step in the progress bar is **greenish**. (NCMR looked all white; Deviation and CAPA are correct.)

> **Rule:** this must hold in light **and** dark system themes - do not force white backgrounds for dark mode.

![Media for point 33 - wrong: all white](media/33_a.png)
![Media for point 33 - right: grey page, white cards, greenish active step](media/33_b.png)

<hr/>

34. Left record panel in the workspace (the read-only record of completed steps): keep it like NCMR - the record title and number, two tabs **Completed steps** and **Attachments**, one block per step with the heading only (**no numbers**), and a real download icon in the Attachments tab instead of an emoji. CAPA uses the same kind of left section.

> **Clarification:** `34_a.png` and `34_b.png` show NCMR **before** the fix (numbers written twice, emoji icons); `34_c.png` is the target. Change the look only - everything shown there before must still be shown.

![Media for point 34 - wrong: numbers in the circle and in the heading](media/34_a.png)
![Media for point 34 - wrong: emoji icons on the Attachments tab](media/34_b.png)
![Media for point 34 - right: NCMR after the fix](media/34_c.png)

> **Update 2026-12-03:** the Comments block looks as in NCMR, and an answer with free space beside it uses that space so its label does not wrap. Details in section F, "Left record panel (34)".

![Media for point 34 - the Comments block (Deviation)](media/34_d.png)
![Media for point 34 - wrong: labels wrapping with empty space beside them](media/34_e.png)
![Media for point 34 - right: a lone label stays on one line (Deviation)](media/34_f.png)

<hr/>

35. Icons: wherever an **emoji** is used as an icon (for example the lock, hourglass, warning sign, document, folder, paperclip or download arrow), replace it with a proper line icon.

<hr/>
