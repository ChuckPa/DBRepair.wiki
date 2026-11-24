* HISTory - (Option 12): Show Command History of This Session
  * **Overview:** Lists the steps (up to 32) in this session which replaced the databases (what was run, when, and its status), so you can decide what point to `Revert` back to if needed. Index `[0]` is always your original databases, allowing a full revert.

  * **Availability:** May be run at any time.

  * **Technical quirks & behavior:** History covers the current session only. The history is kept in DBRepair's temporary work files, so exiting with cleanup (`Exit`) discards it; `Quit` keeps all temporary files, allowing the databases to be reverted manually (not recommended for casual users). `Revert` asks for an index number and restores the databases to just before that step (see [[Revert|Menu:-Revert]]).

  * **Safety status:** Safe — read-only.

  * **Sample Output:** (two database-modifying commands this session)
    ```text
    Enter command # -or- command name (4 char min) : history


    --- Database Repair History Stack ---
      [ 0] 2026-10-26_19-52-38-769 : Vacuum  <-- (Original)
      [ 1] 2026-10-26_19-52-53-791 : Repair  <-- (Latest)
    ```


***
[[Back|Menu]]
