* REVErt - (Option 13): Revert Databases to Immediately Before a History Index
  * **Overview:** Returns the databases to their state immediately before a point you choose from the `History` listing. DBRepair prompts for the index number; everything after that point is discarded, as if it never happened.

  * **Availability:** Runs only when Plex Media Server is stopped. Refuses if there is nothing in History to revert. An invalid index number is rejected.

  * **Technical quirks & behavior:** Example: `Replace` left you worse off than before. `History` shows the index where `Replace` occurred. `Revert` to that index and it is as if the `Replace` never happened. Only the databases that were changed at that point are restored.  Temp files deleted by `Prune` cannot be restored. Reverting to index `[0]` empties the history, as at the start of a new session.

  * **Safety status:** Safe — restores databases DBRepair itself saved earlier in this session.

  * **Sample Output:**
    * Revert to index 0:
      ```text
      Enter command # -or- command name (4 char min) : revert

      Enter the stack index to revert to: 0
      Reverting to database state at index [0]...
      Revert successful. Databases restored to index [0].
      ```

    * History afterward (empty, like a new session):
      ```text
      Enter command # -or- command name (4 char min) : history


      --- Database Repair History Stack ---
        (The history is currently empty)
      ```


***
[[Back|Menu]]
