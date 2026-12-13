# Ultimate To-Do List

A single-file HTML priority list, organized the way I work on paper:
**Call · Quote · Email · Text · Accounts to Write · Follow-up Notes**.

Open `index.html` in any browser — no install, no server. Live at https://joe-ray-sites.github.io/ultimate-todo-list/

**Passcode lock** — the page opens to a 4-digit passcode screen. It stays unlocked for the browser tab session, re-locks after 15 minutes away, and **⋯ → Lock now** locks it immediately. Only a salted hash of the code is stored in the file. This keeps casual viewers out; it is not strong security, since the page is static and the code check runs in the browser.

## How it works
- **To work** — your active items, grouped by category. Type in the "Add to…" line and press Enter (pasting a multi-line list adds one item per line).
- **Check the box** and the item drops off the main page into **Completed** (with a few seconds to Undo). Uncheck it there to bring it back.
- **Worked it but not done?** Tap **Notes** on the item: log what happened, pick a follow-up date (Today / Tomorrow / +3 days / Next week or any date). The latest note shows under the item, and the item stays on your list.
- **Follow-ups** — everything with a follow-up date, grouped Overdue / Today / This week / Later. The tab badge turns red when something is due.
- **Everything is editable** — click any item title, detail, note, category name/icon, or the page title to edit in place. The ⋯ menu lets you add, rename, reorder and delete categories.

## Your data
Saved automatically in this browser's local storage (per device/browser). Use **⋯ → Export backup** to save a `.json` file and **Import backup** to restore or move it to another device. **Print / save as PDF** gives a clean two-column sheet.
