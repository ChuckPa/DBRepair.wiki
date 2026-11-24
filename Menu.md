Run DBRepair with no arguments to enter the interactive menu.

At the `Enter command # -or- command name (4 char min) :` prompt, you may enter:

- The command's **menu number** (e.g. `5`), or
- The command's **full name** or its **abbreviated short form** (e.g. `repair` or `repa`).

Text commands are **case-insensitive**. Most commands can be abbreviated to their first **4 characters**; `config` is the exception and requires the full word (6 characters) — see `Option 90` for details. `prune` also accepts the synonyms `remove` and `purge` (see `Option 21`).

You can also type `menu off` / `menu no` to suppress the menu redisplay between commands (useful when typing several commands in a row), and `menu on` / `menu yes` to restore it.

Menu options are as follows:

* [[Automatic (2)|Menu:-Automatic]] - Intelligent stop, check, repair/optimize, resume as needed.
* [[Check (3)|Menu:-Check]] - Perform integrity check of database and FTS indexes.
* [[Config (90)|Menu:-Config]] - Show current Host configuration (debugging/verification).
* [[Count (30)|Menu:-Count]] - Show the record count of every table in the main database. (Not on the on-screen menu.)
* [[Deflate (23)|Menu:-Deflate]] - Deflate a bloated PMS main database.
* [[Exit (99)|Menu:-Exit]] - Exit with cleanup options.
* [[Expunge (22)|Menu:-Expunge]] - Remove view history of non-existent or expired accounts.
* [[History (12)|Menu:-History]] - Show command history of this session.
* [[Honor (42)|Menu:-Honor]] - Honor all database errors.
* [[Ignore (42)|Menu:-Ignore]] - Ignore duplicate/constraint errors.
* [[Import (8)|Menu:-Import]] - Import watch history from another DB (risk).
* [[Orphans (31)|Menu:-Orphans]] - Search for and report any orphaned media items.
* [[Prune (21)|Menu:-Prune]] - Remove old PhotoTranscoder cache & temp files.
* [[Quit (98)|Menu:-Quit]] - Quit immediately. Keep all temporary files.
* [[Reindex (6)|Menu:-Reindex]] - Rebuild database indexes.
* [[Repair (5)|Menu:-Repair]] - Repair/Optimize databases.
* [[Replace (9)|Menu:-Replace]] - Replace current DBs with backup DBs.
* [[Revert (13)|Menu:-Revert]] - Revert DBs to immediately before history index.
* [[Settings (91)|Menu:-Settings]] - Set, clear and save persistent settings.
* [[Show (10)|Menu:-Show]] - Show logfile.
* [[Start (7)|Menu:-Start]] - Start PMS.
* [[Status (11)|Menu:-Status]] - Report status of PMS (run-state and databases).
* [[Stop (1)|Menu:-Stop]] - Stop PMS.
* [[Update (88)|Menu:-Update]] - Check for and offer to download updates.
* [[Vacuum (4)|Menu:-Vacuum]] - Remove empty space from database without optimizing.






***
[[Back|Using]] | [[Next|Command-Line-Options]]