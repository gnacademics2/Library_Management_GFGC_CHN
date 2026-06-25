# Library Manager (PWA)

A full library management app for daily use — catalog, members, circulation
(issue/return/renew), fines, and printable reports. Works offline once
installed, and stores all data only on the device it's used on.

## What it does

- **Dashboard** — books/copies/members counts, active issues, overdue count,
  today's activity, outstanding fines, quick-action buttons.
- **Catalog** — add/edit/delete titles, accession numbers, rack location,
  copies in stock, academic year added, bulk **import from Excel/CSV**, CSV
  export.
- **Members** — register students/staff, member ID, **stream** (B.A., B.Sc.,
  B.Com., B.B.A., M.A., or any custom value), class/semester, academic
  year/batch, contact, bulk **import from Excel/CSV**, CSV export.
- **Circulation** — issue a book (type-ahead search by accession no/title and
  member ID/name, auto due date), return with automatic fine calculation,
  renew (if not overdue, capped by your renewal limit).
- **Fines** — register of every fine charged, paid/unpaid status, totals.
- **Reports** — circulation register for any single date or date range,
  overdue list (with contact info), **stock report** (totals, category-wise
  breakdown, full listing — filterable by academic year), member-wise
  borrowing history. Each can be printed or exported to CSV.
- **Settings** — college name, current academic year, fine rate, loan period,
  max books per member, renewal limit, accession number prefix, and full JSON
  backup/restore.

## Importing your existing catalog

Catalog → **Import from Excel/CSV** accepts `.xlsx`, `.xls`, or `.csv` files.

- The first row of your sheet should be column headers. Common variations are
  recognised automatically and in any order: *Accession No, Title, Author,
  Publisher, Year, Category, ISBN, Location, Copies, Academic Year*.
- Only **Title** is required — everything else is optional; accession numbers
  are auto-generated for rows that don't have one, and copies default to 1.
- Click "Download template (.csv)" inside the import dialog for a ready-made
  starting file with the right headers.
- You'll see a preview of what will be imported before anything is added —
  nothing is written to your catalog until you confirm.
- This needs an internet connection the first time it's used (to load the
  spreadsheet-reading library); the rest of the app works fully offline.

## Importing members (all streams in one file)

Members → **Import from Excel/CSV** works the same way. Recognised headers:
*Member ID, Name, Type, Stream, Class/Semester, Contact, Academic Year*.

- Only **Name** is required. Member IDs are auto-generated if left blank.
- Put students from every stream — B.A., B.Sc., B.Com., B.B.A., M.A., or
  staff — in a single file; just give each row its own Stream value, and the
  app will sort them out. The preview shows a per-stream count before you
  confirm the import.
- "Type" defaults to Student unless the cell contains "Staff".
- Once imported, use the Stream filter on the Members page to view or export
  any one stream on its own.



## Academic year

Set your current academic year once in Settings (e.g. `2025-26`) — it's used
to pre-fill new books and members, and shown in the sidebar. Each book and
member record keeps its own academic year too, so you can still tag historical
entries differently, and filter the catalog or the Stock register report by
year — handy for NAAC/NBA "books added year-wise" tables.

## Reports with date ranges

The Circulation register report takes a **From** and **To** date — leave them
the same for a single day's register, or widen the range for a week, a month,
or a full semester. There's a "Today" shortcut to jump back to the current
date.

## Getting a stock report

You don't need to dig through tabs for it — a **"Stock report"** button sits
on the Dashboard (Quick actions) and on the Catalog page header, both jumping
straight to Reports → Stock report. It includes overall totals (titles,
copies, available, currently issued), a category/subject-wise breakdown, and
the full title-by-title listing — filterable by academic year, and ready to
print or export to CSV.

## College & library heading (letterhead)

The college name and place from Settings appear as a heading banner at the
top of the app on every screen, with the library name underneath (defaults to
"LIBRARY", editable in Settings → "Library name" — e.g. "Central Library") —
and the same heading prints automatically at the top of every report
(Circulation register, Overdue, Stock report, Member history), so a printed
copy reads as an official document on its own, even without the sidebar.
Each report also keeps its own title and date visible in print (e.g.
"Overdue books report — as on 25 Jun 2026"). Just set the college name, place,
and library name once in Settings and it updates everywhere.

## Hosting it (same as your Work Diary app)

1. Create a new GitHub repository (or a folder in an existing one), e.g.
   `Library_Manager`.
2. Upload these four items keeping the folder structure exactly as-is:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` (folder with `icon-192.png` and `icon-512.png`)
3. In the repo settings, enable **GitHub Pages** → deploy from the `main`
   branch, root folder.
4. Your app will be live at:
   `https://<your-username>.github.io/<repo-name>/`
5. Open that link on your phone or laptop, and your browser will offer
   **Install app** (or use the "Install app" button in the sidebar) — it then
   behaves like a normal app icon and works offline.

You can also just open `index.html` directly from a folder on your computer
without hosting it anywhere — everything (including install-to-home-screen)
still works the same way, except the very first load needs internet access
once to fetch the two Google Fonts.

## Data & backups

All books, members, and transactions are stored in the browser's local
storage on that one device — nothing is sent anywhere. Because of that:

- **Back up often.** Settings → "Download backup (.json)" saves everything.
  Keep a copy in your Google Drive or email it to yourself before NAAC/NBA
  reporting periods or before clearing browser data.
- **Restore** with the matching button in Settings if you switch devices or
  need to recover from a backup file.
- If you want the same data to show up on more than one device (e.g. your
  desk computer and a circulation-counter laptop), back up on one and restore
  on the other — there's no automatic syncing between devices.

## Day-to-day use

- **Add the catalog once**: enter your existing titles via Catalog → "Add
  title" (or build them up gradually as books are first issued).
- **Issuing**: Circulation → Issue a book → start typing the accession number
  or title, and the member's ID or name — both have autocomplete.
- **Returning**: Circulation → Return/renew → search, then Return. If it's
  late, the fine is calculated automatically from your configured per-day
  rate and shown before you confirm.
- **Circulation register for your records**: Reports → Circulation register,
  pick a date or a range, then Print or Export CSV.

## Defaults (change anytime in Settings)

- Loan period: 14 days
- Fine: ₹2/day late
- Max books per member: 3
- Max renewals per issue: 2
