* EXIT - (Option 99): Exit with Cleanup Options
  * **Overview:** Exits DBRepair and removes the temporary database files created during processing. To keep all intermediate databases, use `Quit` instead (see [[Quit|Menu:-Quit]]).

  * **Availability:** May be run at any time.

  * **When it prompts:** If any of these commands modifies the databases during the session:
    * `Automatic` (if it invokes `Repair`)
    * `Deflate` (if the database is bloated)
    * `Expunge` (if items are found)
    * `Import`
    * `Reindex`
    * `Repair`
    * `Replace` (copies backup databases into place)
    * `Revert` (if any active `History` items remain)
    * `Vacuum`

    You're asked whether to remove the temporary databases and work files. If unsure, keep them and ask in DBRepair's GitHub Issues or Discussions (have the log file ready). Removing them discards the session's `History`, so `Revert` is no longer possible.

  * **When it doesn't prompt:**
    * If only non database-modifying commands (`Check`, `Config`, `Count`, `Orphans`, `Prune`, `Settings`, `Show`, `Start`, `Status`, `Stop`) are used then `Exit` terminates immediately as there is nothing to clean up.
    * Command line (batch mode): temporary files are removed without asking.

  * **Safety status:** Safe.


***
[[Back|Menu]]
