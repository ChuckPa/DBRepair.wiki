# Linux / FreeBSD

Launch the compiled binary from a terminal (or SSH/console session) with sufficient privilege to read and write the Plex Media Server database files:

```
./DBRepair
```

# MacOS

Launch the compiled binary from Terminal (or an SSH session):

```
./DBRepair
```

# Windows

Right-click on DBRepair.exe and select `Run as Administrator`
-or-
Double-click and allow promotion to `Administrator` mode

# All
If your host supports starting/stopping Plex Media Server under program control and you are running with sufficient privilege, the **stop** and **start** options will be available from the menu; otherwise DBRepair will tell you when manual action is required.

On startup, DBRepair prints its own version, the detected host type, and — when it can determine one — the Plex Media Server version in use. A `+` next to the Plex Media Server version means DBRepair recognizes that version's database structure well enough to check it fully; if DBRepair doesn't recognize the version, it prints a warning that some checks will run in a reduced capacity and recommends contacting the author.

DBRepair can only safely operate on the databases while Plex Media Server is stopped. If Plex Media Server is running when a command needs it stopped, DBRepair will tell you.

# Sample interactive session

This is a typical manual session if you aren't sure what to do and want the tool to decide.

```text
$ ./DBRepair

            Database Repair Utility for Plex Media Server  (_host_configuration_name_)
                       Version 26.11.01

Select

  1 - 'stop'      - Stop PMS.
  2 - 'automatic' - Intelligent stop, check, repair/optimize, resume as needed.
  3 - 'check'     - Perform integrity check of database and FTS indexes.
  4 - 'vacuum'    - Remove empty space from database without optimizing.
  5 - 'repair'    - Repair/Optimize databases.
  6 - 'reindex'   - Rebuild database indexes.
  7 - 'start'     - Start PMS.

  8 - 'import'    - Import watch history from another DB (risk).
  9 - 'replace'   - Replace current DBs with backup DBs.
 10 - 'show'      - Show logfile.
 11 - 'status'    - Report status of PMS (run-state and databases).
 12 - 'history'   - Show command history of this session.
 13 - 'revert'    - Revert DBs to immediately before history index.

 21 - 'prune'     - Remove old PhotoTranscoder cache & temp files.
 22 - 'expunge'   - Remove view history of non-existent or expired accounts.
 23 - 'deflate'   - Deflate a bloated PMS main database.
 31 - 'orphans'   - Search for and report any orphaned media items.
 42 - 'ignore'    - Ignore duplicate/constraint errors.

 88 - 'update'    - Check for and offer to download updates.
 90 - 'config'    - Show current Host configuration (debugging/verification).
 91 - 'settings'  - Set, clear and save persistent settings.
 98 - 'quit'      - Quit immediately.  Keep all temporary files.
 99 - 'exit'      - Exit with cleanup options.

Enter command # -or- command name (4 char min) : auto

Stopping PMS. (60 second max delay)
Stopped PMS.
Checking the PMS databases...
  Main  DB is OK.
  Blobs DB is OK.

Main and Blobs databases are healthy - nothing to do.
Starting PMS.
Started PMS.

...[Menu Redisplayed]...

Enter command # -or- command name (4 char min) : exit
$
```

Note: `exit` only prompts about keeping/discarding temporary work files when a command actually modified the databases during the session. In the example above, nothing needed repair, so it exits immediately with no prompt.


***
[[Back|Install]] | [[Next|Menu]]