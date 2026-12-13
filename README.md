# Ultimate To-Do List

A single-file HTML app with two sections:

- **To-Do** — priority list organized the way I work on paper: **Call · Quote · Email · Text · Accounts to Write · Follow-up Notes**.
- **Leads** — lead pipeline by type: **Life & Annuity · Personal Lines · Commercial**.

Open `index.html` in any browser — no install, no server. Live at https://joe-ray-sites.github.io/ultimate-todo-list/

**Passcode lock** — the page opens to a 4-digit passcode screen. It stays unlocked for the browser tab session, re-locks after 15 minutes away, and **⋯ → Lock now** locks it immediately. Only a salted hash of the code is stored in the file. This keeps casual viewers out; it is not strong security, since the page is static and the code check runs in the browser.

## How it works
- **To work** — your active items, grouped by category. Type in the "Add to…" line and press Enter (pasting a multi-line list adds one item per line).
- **Check the box** and the item drops off the main page into **Completed** (with a few seconds to Undo). Uncheck it there to bring it back.
- **Worked it but not done?** Tap **Notes** on the item: log what happened, pick a follow-up date (Today / Tomorrow / +3 days / Next week or any date). The latest note shows under the item, and the item stays on your list.
- **Follow-ups** — everything with a follow-up date, grouped Overdue / Today / This week / Later. The tab badge turns red when something is due.
- **Everything is editable** — click any item title, detail, note, category name/icon, or the page title to edit in place. The ⋯ menu lets you add, rename, reorder and delete categories.

## Leads
Each lead has a **type** (Life & Annuity / Personal Lines / Commercial), a **name**, and a **referral source**, plus optional phone/email, product, premium, notes and a follow-up date.

Color key (from the turquoise palette):

| Color | Stage |
|---|---|
| White `#FAFFE3` | New — not worked yet |
| Yellow `#FFDF00` | Quoted — in process |
| Green `#7EC974` | Go to close |
| Turquoise `#0BE8DE` | Closed — on the books |

- Quick-add in any type card (name + "Referred by"), or **+ New lead** for the full form.
- Tap a lead's color dot to change its stage. Closing a lead opens it so you can enter the **policy number, date written, premium and product**. One lead can carry several policies.
- **On the books** groups every policy by the month it was written, with a total for each month. Closed leads still missing a policy number show up under **Needs policy info**.
- **Premium** is the one-page view: pick a year to see YTD premium (vs. the same point last year), policy count, monthly average, a 12-month chart, and a table of all 12 months by lead type. Tap a month to open it in On the books.
- **Where leads come from** (on the On the books tab) shows leads, open, closed and close rate per referral source. Filter the pipeline by source or stage (tap a color in the key).

## Recruits
Independent agencies you've brought on or are bringing on. They use the same color key: **New**, **In process**, **Go to close**, and **Brought on — signed** (turquoise).
- Each recruit has an agency name, principal/contact, phone/email, location, the lines they write, and a referral source.
- Bringing an agency on asks for the **date signed** and **agency code**. **Brought on** lists them by month, along with a **Where recruits come from** table.

## App icon
The mountain logo lives in `icons/`. `logo.svg` is the master. There's a favicon (`favicon.ico`, `icons/favicon.svg`, `icons/favicon-*.png`), an iPhone home-screen icon (`icons/apple-touch-icon.png`, 180px), web-app icons (192/512 plus a maskable one), a 1024px square icon, and a 1200×630 link-preview image. On iPhone, open the site in Safari, then Share → **Add to Home Screen**.

## Sync across devices
Data syncs through a **private** GitHub repo (`joe-ray-sites/ultimate-todo-data`, file `data.json`).
Each device connects once via **⋯ → Sync across devices** (or the "Sync off" pill in the header) with a fine-grained token:
Resource owner `joe-ray-sites` → only `ultimate-todo-data` → Repository permissions → **Contents: Read and write**.

- Edits push ~2 seconds after you make them; other devices pull when the app opens, when you switch back to it, and about every 45 seconds while open.
- Changes merge record-by-record (newest edit wins, deletes propagate, notes from two devices are both kept), so editing on two devices at once doesn't lose work.
- Works offline; changes sync when you're back online. Every sync is a commit in the data repo, so there's full history if you ever need to roll back.
- The token is stored only in that device's browser.

## Your data
Saved automatically in this browser's local storage on each device, and synced if you've connected sync. Use **⋯ → Export backup** to save a `.json` file and **Import backup** to restore or move it to another device. **Print / save as PDF** gives a clean two-column sheet.
