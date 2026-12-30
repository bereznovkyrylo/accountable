# Spec: the Accountable MVP

**Status:** Draft. All decisions in section 3 are open and need approval.

Source: `docs/intent.md`. Stack: `docs/TECH_STACK.md`. Look: the `ascii-ui` skill (`docs/BRAND.md` does not exist).

## Summary

Accountable MVP is a sales CRM for one salesperson, running locally on their own computer with no internet connection. It covers organizations, contacts, deals, activities, a drag-and-drop pipeline board and a dashboard. Data is kept in one SQLite file and loads with realistic sample data.

## Contents

1. Glossary
2. Requirements
3. Decisions
4. Architecture
5. Data model
6. Sample data
7. API
8. Design
9. Testing
10. Commands
11. Delivery order
12. Traceability to success criteria
13. Change log

## 1. Glossary

Each term is defined here only. Other sections refer to it.

| Term | Meaning |
|---|---|
| Stage | One of `new`, `qualified`, `proposal`, `negotiation`, `won`, `lost`, in that order. The set is fixed. |
| Default probability | The probability for each stage: New 10, Qualified 25, Proposal 50, Negotiation 75, Won 100, Lost 0. |
| Open deal | A deal whose stage is not Won and not Lost. |
| Late deal | An open deal whose close date is before today. A deal with no close date is never late (D11). |
| Main contact | The contact on a deal (`contact_id`). Optional. |
| Expected revenue | `round(sum(value * probability / 100))` over a set of deals. |
| Pipeline value | The total value of open deals. |
| Sales funnel | For each stage from New to Won, in order, the total value of deals at that stage or a later one. Lost deals are left out (D4). |
| Activity | A note, call or email on exactly one contact or one deal. |
| Timeline | The activities of one contact or deal, newest first by happened-at (D13). |
| Auto entry | An activity of type `note`, with no follow-up, added by the app when a deal's stage changes: "Moved from X to Y" (D12). |
| Follow-up | An activity with a follow-up date that is not done. |
| Overdue follow-up | A follow-up whose date is before today. |
| Upcoming follow-up | A follow-up due today or within the next 7 days (D6). |
| Position | The order of a deal inside its stage column, ascending from 0. |
| Delete impact | The counts of linked records that a delete will remove or change. |

## 2. Requirements

Each functional requirement has acceptance criteria. Tests in section 9 refer to these IDs.

### Functional

**F1. Navigation.** Five sections: Dashboard (landing, `/`), Organizations, Contacts, Deals, Pipeline. A persistent sidebar or top bar links them.

Acceptance:
- Opening `/` shows the Dashboard.
- Every section is one click away from every screen.
- The current section is marked in the navigation.

**F2. Tables** (Organizations, Contacts, Deals), each with:
- search box (matches any visible text column; case-insensitive);
- click-to-sort headings, toggling ascending and descending;
- an "add" button opening a form;
- edit and delete on every row;
- Contacts: a status filter (all, lead, qualified, customer).

Acceptance:
- Typing in the search box shows only rows with a match in a visible text column, ignoring case.
- Clicking a heading sorts ascending; clicking it again sorts descending.
- A record added, edited or deleted from the table is still there (or still gone) after a refresh and after a restart.
- The Contacts status filter shows only contacts with the chosen status; "all" shows every contact.

**F3. Delete with confirmation.** A dialog says what will happen to linked records, with counts from the delete impact:
- Organization: its contacts, deals and all their activities are deleted.
- Contact: its activities are deleted; deals where it was main contact are kept with no main contact.
- Deal: its activities are deleted.

Acceptance:
- Nothing is deleted until the user confirms.
- The dialog counts match the records that the delete removes or changes.
- After an organization delete, its contacts, deals and their activities no longer exist.
- After a contact delete, its activities no longer exist, and its deals still exist with no main contact.
- After a deal delete, its activities no longer exist.

**F4. Organization page.** Details plus its contacts and deals, each linking to its page.

Acceptance:
- The page lists every contact and deal of the organization, and no others.
- Each listed record links to its own page.

**F5. Contact page.** Details, its organization (link), its deals where it is main contact, and its timeline. Button to log an activity.

Acceptance:
- The page shows the organization link, or none if the contact has no organization.
- The page lists every deal where the contact is main contact.
- An activity logged here appears at the correct place in the timeline.

**F6. Deal page.** Details (stage, value, probability, close date, organization, contact) and its timeline, including auto entries. Button to log an activity.

Acceptance:
- The page shows all listed details.
- After a stage change, the auto entry appears in the timeline.
- An activity logged here appears at the correct place in the timeline.

**F7. Activities.** Type (note, call, email), exactly one of contact or deal, description, happened-at, optional follow-up date, done flag. Can be created, edited and deleted from a timeline. A follow-up can be marked done from the timeline or the dashboard.

Acceptance:
- An activity can be created, edited and deleted from a contact or deal timeline.
- Marking a follow-up done in one place shows it as done in the other, and removes it from the dashboard follow-ups.
- An activity with both or neither of contact and deal is rejected.

**F8. Stage moves.** Whenever a deal's stage changes (drag, or form edit; D10):
- probability becomes the new stage's default probability;
- if the new stage is Won or Lost, the close date becomes today; moving to an open stage leaves it alone;
- an auto entry is added to the deal's timeline.

Acceptance:
- After a move, probability equals the new stage's default probability, in the deal page and the deals table.
- A move to Won or Lost sets close date to today. A move to an open stage keeps the close date.
- Each stage change adds exactly one auto entry. A reorder inside a column adds none (D9).
- A probability set by hand stays until the next stage change.

**F9. Pipeline board.** One column per stage. Cards show name, organization, value, probability, close date; late deals are marked. Drag between columns or within a column, dropped anywhere. Order persists. Each column has an "add deal" action that creates a deal in that stage. Board header: pipeline value and expected revenue of open deals. Each column header: its own total and expected revenue (D14). All update immediately on drop, before the server answers, and roll back with an error message if the save fails.

Acceptance:
- A card dropped in another column changes the deal's stage (F8).
- A card dropped at any place in any column stays at that place after a refresh.
- Board and column totals change on drop, before the server answers.
- If the save fails, the card and totals go back to the previous state, and an error message shows.
- A deal added from a column starts at that stage, at the end of the column.
- Empty columns accept drops.
- Moving a card is possible with the keyboard alone.

**F10. Late deals** stand out in the deals table and on the pipeline card.

Acceptance:
- Every late deal has a `[LATE]` mark in the deals table and on its card.
- No other deal has the mark.

**F11. Dashboard.** Shows:
- Won deals count by month (bar chart) and won revenue by month (line chart), last 6 months (D5, D6);
- pipeline value and expected revenue (stat tiles);
- pipeline visual: open value by stage (one horizontal stacked bar);
- sales funnel;
- recent activity (latest 10 activities, including auto entries);
- follow-ups: overdue, then upcoming, each with a done control and a link to its contact or deal.

Acceptance:
- Every figure matches the stored data.
- After a deal moves to Won, the won counts, won revenue, pipeline figures and funnel change to match.
- A new follow-up shows in the overdue or upcoming list, as its date requires.
- Recent activity shows the 10 newest activities, auto entries included.

**F12. Sample data** loaded when the database is new (see section 6).

Acceptance:
- On first start, every screen shows sample data.

**F13. Reset.** `npm run seed` deletes all data and reloads the sample data.

Acceptance:
- After `npm run seed`, all user changes are gone and the data equals the sample data.

### Validation

| Field | Rule |
|---|---|
| Organization name | required, unique ignoring case |
| Contact name | required |
| Contact email | optional, valid email format |
| Contact status | `lead`, `qualified` or `customer`; default `lead` |
| Deal name | required |
| Deal value | integer USD, 0 or more, whole dollars |
| Deal probability | integer 0 to 100 |
| Deal close date | optional date |
| Deal contact | if both organization and contact are set, the contact's organization must match (D7, D8) |
| Activity | exactly one of contact or deal; description required; type is note, call or email |

Errors show next to the field, in the form, in red.

### Non-functional

- Runs locally with `npm run dev`; no internet needed (fonts bundled, no CDN).
- Every change is saved to SQLite before the UI treats it as done; refresh and restart keep it.
- Laptop or desktop screens (1280 px wide and up); no phone layout.
- Lists perform fine with a few hundred rows; no server paging in the MVP.
- No console errors or warnings in the browser.
- Plain business English, US dollars shown as `USD 48,000`.
- Accessible to WCAG 2.2 AA: everything, including moving deals on the pipeline, works with a keyboard and a screen reader.
- No tooling for backups (D15).

### Out of scope

As in the intent: sign-in, users, phone layout, AI, integrations, other currencies, extra reports, tags and custom fields, editing stages, import and export.

## 3. Decisions

Choices this spec makes where the intent is unclear or silent. Reverse any of them and the spec changes with it. Status is `open` (needs approval) or `decided`.

| ID | Topic | Decision | Status |
|---|---|---|---|
| D1 | `docs/BRAND.md` is missing | The intent says the brand guidelines take priority. This spec treats the `ascii-ui` skill as the brand until a brand file exists. | open |
| D2 | Light mode only, or light and dark? | The intent says the MVP is "light mode" (Look and feel), but success criterion 7 asks for light and dark. The spec builds both, switched by `prefers-color-scheme`, as the skill defines them. There is no manual toggle. | open |
| D3 | Web font needs internet | The skill loads JetBrains Mono from Google Fonts, but the app must work offline. The spec bundles the font with `@fontsource/jetbrains-mono` (weights 400 and 700) and skips the Google link. | open |
| D4 | Sales funnel is undefined | "How much value reaches each stage" is read as the sales funnel defined in the glossary. | open |
| D5 | Revenue by month | "Won month by month" groups Won deals by their close date, which the app sets to today when a deal moves to Won. | open |
| D6 | Designer's calls the intent leaves open | Upcoming follow-ups are those due within 7 days; charts show the last 6 months, including the current one. | open |
| D7 | Changing a contact's organization | This can break the "contact belongs to the deal's organization" rule for deals where they are the main contact. The API rejects the change with a `409` naming the deals. The user fixes the deals first. | open |
| D8 | Deal with an organization and a main contact without an organization | This breaks the same rule, so it is rejected. | open |
| D9 | Reordering inside a column | Changes position only. It creates no timeline entry, and the probability stays as it is. | open |
| D10 | Probability set by hand | Needs a field on the deal form (0 to 100). It is kept until the stage changes, as the intent says. A form edit that changes the stage applies F8, the same as a drag. | open |
| D11 | "Late" deal | As defined in the glossary. Close date is optional. | open |
| D12 | Auto timeline entries | Normal activities of type `note`, with no follow-up. If a user later edits the text, nothing marks it as automatic. | open |
| D13 | Activity "when it happened" | Defaults to now and can be edited. Timelines sort by it, newest first. | open |
| D14 | Pipeline column totals | Won and Lost columns show totals too, but the board's top totals cover open stages only, as the intent says. | open |
| D15 | Backups | No tooling for backups. Data lives in one SQLite file. Reset (`npm run seed`) deletes it. | open |

## 4. Architecture

```
accountable/
  package.json          npm workspaces: frontend; scripts dev, test, seed
  pyproject.toml, uv.lock
  backend/              FastAPI + SQLAlchemy Core + SQLite
  frontend/             React + Vite + TypeScript
  e2e/                  Playwright Test
  data/                 accountable.db (git-ignored)
```

- The browser talks to the FastAPI JSON API under `/api`. In dev, Vite proxies `/api` to the backend.
- The backend owns all rules (F3, F8, validation). The frontend never computes stored values, but it does update board totals optimistically.
- Dashboard figures come from one endpoint, so they always match the stored data.

### Libraries (proposed; popular and maintained)

| Need | Library |
|---|---|
| Routing | React Router |
| Server state | TanStack Query |
| Tables (sort, search) | TanStack Table |
| Forms and validation | React Hook Form with Zod |
| Charts | Recharts |
| Drag and drop | dnd-kit (sortable, multiple containers) |
| Backend models | Pydantic (via FastAPI) |
| Unit tests | Vitest + Testing Library; pytest + httpx |
| End to end | `@playwright/test` with installed Chrome |

## 5. Data model

SQLite, defined as SQLAlchemy Core `Table` objects. Foreign keys on (`PRAGMA foreign_keys=ON`). Dates are ISO strings (`DATE` for dates, UTC `DATETIME` for timestamps). Ids are integers.

**organization**: `id`, `name` (unique, nocase), `website`, `industry`, `notes`, `created_at`.

**contact**: `id`, `name`, `email`, `phone`, `job_title`, `organization_id` (null, FK, ON DELETE CASCADE), `status`, `created_at`.

**deal**: `id`, `name`, `organization_id` (null, FK, ON DELETE CASCADE), `contact_id` (null, FK, ON DELETE SET NULL), `stage`, `value` (integer), `probability` (integer), `close_date` (null), `position` (integer), `created_at`.

**activity**: `id`, `type`, `contact_id` (null, FK, ON DELETE CASCADE), `deal_id` (null, FK, ON DELETE CASCADE), `description`, `occurred_at`, `follow_up_date` (null), `done` (bool), `created_at`. Check constraint: exactly one of `contact_id`, `deal_id` is set.

Cascade note: deleting an organization cascades to its contacts and deals, and from those to their activities. A deal whose contact is deleted by that cascade is itself deleted by the same cascade, so SET NULL only matters when the contact is deleted alone. Delete counts shown in F3 come from a `GET .../delete-impact` call, not from the client.

**Stages and default probabilities**: a backend constant, as in the glossary.

**Positions.** New deals go to the end of their column. A move sends the target stage, and the id of the deal it was dropped before (or none for the end). The server inserts the deal there and renumbers that column 0..n-1, and the old column too if it changed, in one transaction.

## 6. Sample data

Realistic and fixed (not random) so the e2e tests can rely on it. Dates are relative to the day the seed runs.

- 8 organizations across at least 5 industries.
- About 20 contacts: roughly 7 leads, 6 qualified, 7 customers; 2 with no organization.
- About 20 deals: every stage used; 5 or more Won and 2 or more Lost with close dates spread over the last 6 months; open deals with close dates in the next 1 to 4 months; 3 late deals; 1 deal with no contact.
- About 35 activities of all three types, on contacts and on deals; at least 3 overdue follow-ups, 4 upcoming follow-ups, and a few done.
- Auto entries for some deals.

## 7. API

JSON under `/api`. Errors: `422` with `{ "errors": { field: message } }` for validation, `404`, `409` for the contact-organization conflict (D7).

| Method and path | Purpose |
|---|---|
| `GET/POST /organizations` | list (`?q=`), create |
| `GET/PUT/DELETE /organizations/{id}` | one (with contacts and deals), update, delete |
| `GET /organizations/{id}/delete-impact` | counts of records that would be deleted |
| `GET/POST /contacts` | list (`?q=&status=`), create |
| `GET/PUT/DELETE /contacts/{id}`, `.../delete-impact` | one (with organization, deals, timeline), update, delete |
| `GET/POST /deals` | list (`?q=`), create (optionally with stage) |
| `GET/PUT/DELETE /deals/{id}`, `.../delete-impact` | one (with timeline), update, delete |
| `POST /deals/{id}/move` | body `{ stage, before_deal_id }`; applies F8 and ordering |
| `GET /pipeline` | deals grouped by stage in order, with column and board totals |
| `POST /activities` | create on a contact or deal |
| `PUT/DELETE /activities/{id}` | edit (including done), delete |
| `GET /dashboard` | all dashboard figures (F11) |

List endpoints return all rows; search, sort and filter run in the browser for instant feedback with the data sizes expected. `q` exists for the API tests and later growth. Totals use the glossary's expected revenue formula.

## 8. Design

### Look

Per the `ascii-ui` skill: JetBrains Mono 400 and 700 only, the Green/Amber/Cyan/Magenta/Red palette as CSS variables with `prefers-color-scheme`, square corners, 1px lines in dim color, no gradients or extra shadows, no emoji or icon fonts, glow only in dark mode and stopped by `prefers-reduced-motion`. Text controls: `[ Save ]` buttons (primary inverted), `[x]`/`[ ]`, `>` before inputs, `[ OK ]`/`[WAIT]`/`[FAIL]` status, `-- no leads yet --` empty states, titles like `> PIPELINE`. Numbers and money right-aligned, never cut; names end in `...`. Focus is inverted or marked with `>`.

### Layout

Mockup C (`docs/mockup/mockup-c-shell.html`) is the chosen design. A top header shows a shell prompt with the current section on the left (`accountable:~/pipeline$`) and the navigation on the right (`DASHBOARD`, `ORGANIZATIONS`, `CONTACTS`, `DEALS`, `PIPELINE`), with the current item inverted. The content area is below it. Panels and tables are CSS-bordered. Each panel title sits in the top border of its panel, on the page color.

### Colors by meaning

| Meaning | Color |
|---|---|
| Primary, positive, Won | Green |
| Open stages, charts series 2 | Amber, Cyan |
| Information, calls | Magenta |
| Late, overdue, errors, Lost, delete | Red |
| Secondary text, lines | Dim |

Stage colors: New Cyan, Qualified Amber, Proposal Magenta, Negotiation Green, Won inverted Green, Lost Red. Stages are always labeled in text, so color is never the only signal.

### Screens

**Dashboard** (`> DASHBOARD`). Top row of three stat panels: Pipeline (pipeline value, expected revenue, and a text progress bar of expected revenue as a percent of pipeline value), Won last 6 months (deal count and average deal value), Revenue won last 6 months (total and best month). Then a full-width pipeline visual: open value by stage as one horizontal stacked bar in stage colors, with a key that gives each stage label and `USD` value. Then three panels side by side: line chart of won revenue per month, bar chart of deals won per month, and the funnel (bars narrowing stage by stage, with percent of New and value). Bottom: follow-ups table (columns: `[ ]` control to mark done, due, task, linked contact or deal; overdue rows first, with a red inverted days-overdue tag such as `-7d`, then upcoming rows with due date) beside the recent activity table (when, type tag, description with link).

**Table screens.** Title, then a toolbar: `> search`, status filter (Contacts), `[ + New ]`. Table below; row actions `[ Edit ]` `[ Delete ]`; names link to the record page. Empty state and no-results state in dim text.
- Organizations columns: name, industry, website, contacts, open deals.
- Contacts: name, email, phone, job title, organization, status.
- Deals: name, organization, contact, stage, value, probability, close date; late rows have a red `[LATE]` mark and red date.

**Forms** open in a modal panel, fields stacked, labels above, errors in red, `[ Save ]` primary and `[ Cancel ]`. Organization and contact pickers are searchable selects; on a deal, the contact list narrows to the chosen organization.

**Delete dialog.** States what will be deleted and kept, with counts, for example "This deletes 3 contacts, 2 deals and 9 activities." `[ Delete ]` in red, inverted; `[ Cancel ]` has initial focus.

**Record pages.** Title, a details panel, linked-record tables, and for contacts and deals a timeline panel: `[ + Log activity ]`, then entries newest first, each with type tag (`NOTE`, `CALL`, `EMAIL`), time, description, follow-up date with `[x]`/`[ ]`, and edit and delete.

**Pipeline** (`> PIPELINE`). Header: the open value by stage stacked bar, pipeline value and expected revenue. Six equal columns (horizontal scroll below 1280 px), each with a bordered header (stage name and count in the stage color, an `[ + ]` add control, total and expected revenue) and cards below it. The Won header is inverted Green. Card: a thin top stripe in the stage color, name, organization, `USD value` right-aligned, probability as a text progress bar such as `[#####.....] 50%` (open stages only), and close date. A late card has a red border and a red `[LATE]` before its date. While dragging, the card is lifted with an inverted outline and the drop position shows as a dashed line. Empty columns show `-- empty --` and still accept drops.

### States

Loading shows `[WAIT]` with the `| / - \` spinner (static under reduced motion). Load errors show `[FAIL]` with a retry button. Saving errors keep the form open.

## 9. Testing

Each test names the F-item or decision it checks.

- **Backend (pytest)**: validation rules, cascade and set-null behavior (F3), F8 move rules (probability, close date, auto entry), ordering and renumbering (F9), dashboard figures against a small fixed dataset (F11), contact-organization conflict (D7, D8), seed idempotence (F13).
- **Frontend (Vitest)**: money and date formatting, totals, late-deal rule (F10), funnel and board calculations used for optimistic updates (F9, F11), form validation, delete-dialog text (F3).
- **End to end (Playwright, `e2e/`)**: starts the app on a separate database and port. Covers the acceptance criteria of F1 to F13: add, search, sort, edit and delete for each record type; contacts status filter; logging an activity and follow-up and marking it done; dragging between and within columns and surviving a reload; adding a deal in a column; dashboard figures changing after a deal is won; `npm run seed` reset; no console errors on any screen; screenshots of each screen in light and dark mode for the by-eye check.
- **Accessibility**: every action can be done with the keyboard alone, and automated accessibility checks (axe in Playwright) find no serious issues on any screen.
- Before done, a manual pass in a real browser, as in success criterion 8, including the font check from the skill (DevTools shows JetBrains Mono).

## 10. Commands

- `npm run dev`: backend and frontend together.
- `npm test`: Vitest, pytest and Playwright; fails if any fails; uses its own database.
- `npm run seed`: reset the database to the sample data.

## 11. Delivery order

1. Repo scaffolding, scripts, database, seed, health check.
2. Backend API and its tests.
3. App shell, theme, shared table and form components.
4. Organizations, Contacts, Deals screens and record pages with timelines.
5. Pipeline board.
6. Dashboard.
7. End-to-end tests, visual pass in light and dark, `docs/STATUS.md` update.

## 12. Traceability to success criteria

| Criterion | Where |
|---|---|
| 1 | F12, section 10, `docs/STATUS.md` run instructions |
| 2 | F2, F3, F13 |
| 3 | F2, F4 to F6 |
| 4 | F8, F9, F10 |
| 5 | F5 to F8, F11 |
| 6 | F11, section 7 `/dashboard` |
| 7 | Section 8, D2, D3 |
| 8 | Section 9 |
| Accessibility (not in the intent yet) | Non-functional, section 9 |

## 13. Change log

| Date | Change |
|---|---|
| 2026-12-30 | Added status, summary, glossary and acceptance criteria. Renamed concerns to decisions (D1 to D15), moved them after the requirements, and marked all as open. Renumbered sections. |
| 2026-12-30 | Chose mockup C (shell) as the design. Updated section 8 Layout, Dashboard and Pipeline, and the F11 pipeline visual, to match it. |
