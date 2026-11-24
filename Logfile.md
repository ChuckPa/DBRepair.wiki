The logfile (`DBRepair.log`) keeps track of all commands issued and their status (PASS/FAIL) with timestamp. This can be useful when recovering from an interrupted session because temporary files are timestamped.

Display it from the menu with [[Show (10)|Menu:-Show]]. When asking for help, be prepared to present it (see [[Support|Support]]).

```text
[2026-11-24 12.45.35] - ============================================================
[2026-11-24 12.45.35] - Session start. Tue Nov 24 12:45:35 2026 (ver 26.11.01)
[2026-11-24 12.45.35] - PMS Version = 1.43.5.11079
[2026-11-24 12.45.35] - ============================================================
[2026-11-24 12.45.35] - CheckDB - Checking basic integrity - .../com.plexapp.plugins.library.db
[2026-11-24 12.45.36] - CheckDB - Checking Indexes and FTS tables - .../com.plexapp.plugins.library.db
[2026-11-24 12.45.36] - Bloat   - Main DB is not bloated
[2026-11-24 12.45.36] - Fragment- Main DB is 0% fragmented
[2026-11-24 12.45.36] - CheckDB - Full check complete - .../com.plexapp.plugins.library.db
[2026-11-24 12.45.36] - Check   - Check Main  DB - PASS
[2026-11-24 12.45.36] - CheckDB - Checking basic integrity - .../com.plexapp.plugins.library.blobs.db
[2026-11-24 12.45.36] - CheckDB - Checking Indexes and FTS tables - .../com.plexapp.plugins.library.blobs.db
[2026-11-24 12.45.36] - Bloat   - Blobs DB is not bloated
[2026-11-24 12.45.36] - Fragment- Blobs DB is 0% fragmented
[2026-11-24 12.45.36] - CheckDB - Full check complete - .../com.plexapp.plugins.library.blobs.db
[2026-11-24 12.45.36] - Check   - Check Blobs DB - PASS
[2026-11-24 12.45.36] - Check   - PASS
[2026-11-24 12.45.36] - Quit    - Retain temp files.
[2026-11-24 12.45.36] - ============================================================
[2026-11-24 12.45.36] - Session end. Tue Nov 24 12:45:36 2026
[2026-11-24 12.45.36] - ============================================================
```


***
[[Back|Synology-DSM7]] | [[Next|Support]]
