* STATus - (Option 11): Report Status of PMS (Run-State and Databases)
  * **Overview:** Reports whether Plex Media Server is running or stopped, and the state of the databases for this session: damaged or OK, bloated or not bloated, and percent fragmented for each of main and blobs, plus the search index (FTS) state.

  * **Availability:** May be run at any time, including while Plex Media Server is running.

  * **Technical quirks & behavior:** The database and search index state comes from the most recent `Check` in this session. If the databases have not been checked yet, Status says the state is unknown rather than checking them.

  * **Safety status:** Safe — read-only.

  * **Sample Output:**
    * Not yet checked (session start):
      ```text
      Enter command # -or- command name (4 char min) : status


      Status report: Mon Oct 26 17:10:07 2026
        PMS is running.        <-- or "PMS is stopped."
        Databases are not checked, Status unknown.
        FTS indexes are not checked, Status unknown.
      ```

    * After Check, healthy:
      ```text
      Enter command # -or- command name (4 char min) : status


      Status report: Mon Oct 26 17:16:04 2026
        PMS is stopped.
        Main  DB is OK, Not bloated, 0% fragmented.
        Blobs DB is OK, Not bloated, 0% fragmented.
        FTS indexes are OK.
      ```

    * After Check, damage found:
      ```text
      Enter command # -or- command name (4 char min) : status


      Status report: Mon Oct 26 17:26:07 2026
        PMS is stopped.
        Main  DB is damaged, Not bloated, 0% fragmented.
        Blobs DB is OK, Not bloated, 0% fragmented.
        FTS indexes are OK.
      ```


***
[[Back|Menu]]
