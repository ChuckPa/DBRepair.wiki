* VACUum - (Option 4): Remove Empty Space from Databases Without Optimizing
  * **Overview:** Instructs SQLite to remove empty/deleted records and gaps from the main and blobs databases. Most beneficial after deleting whole library sections. For most users, `Automatic` (see [[Automatic|Menu:-Automatic]]) is the better choice.

  * **Availability:** Runs only when Plex Media Server is stopped. Requires enough free disk space for the new copies. Refuses if either database fails its check and tells you to run `Repair` instead, unless the `--force` option is given (see [[Command line options|Command-Line-Options]]).

  * **Technical quirks & behavior:** Each database is vacuumed into a new working copy and verified. Both must succeed before either is promoted; if either fails, nothing is promoted and your active databases are untouched. A successful promotion is recorded in `History` and can be undone with `Revert`.

  * **Safety status:** Safe — The active databases are replaced only after both new copies pass an integrity check.

  * **Sample Output:**
    ```text
    Enter command # -or- command name (4 char min) : vacuum

    --- Vacuuming Main DB ---
    Vacuuming 'Main' database...
    Vacuuming 'Main' successful (Size: 190MB -> 187MB).
    Verifying Main DB integrity after vacuum...
    --- Vacuuming Blobs DB ---
    Vacuuming 'Blobs' database...
    Vacuuming 'Blobs' successful (Size: 51MB -> 51MB).
    Verifying Blobs DB integrity after vacuum...
    Making DB(s) active
    Swap complete. Live databases updated.
    ```


***
[[Back|Menu]]
