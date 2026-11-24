* ORPHans - (Option 31): Search for and Report Any Orphaned Media Items
  * **Overview:** Searches for and reports media items (tracks, albums, episodes) which are orphaned in the main database: present, but not connected to their parent item. Playback is unaffected, but a normal `Scan Files` won't fix this. Orphans reports the library and the item(s) affected so you can decide whether to use Plex's 'Plex Dance' procedure or reload the missing media files to resolve it.

  * **Availability:** Does not require Plex Media Server to be stopped; the main database is opened read-only.

  * **Technical quirks & behavior:** `Orphans` is automatically invoked during `Check` and shows its results there as well.

  * **Safety status:** Safe — read-only. It only reports; nothing is changed or repaired.

  * **Sample Output:**
    ```text
    Enter command # -or- command name (4 char min) : orphans

    Checking Main DB for orphaned media items
    Orphans found:
      NOTICE: 21 track/album/episode record(s) aren't connected to their parent.
            Playback is unaffected, but 'Scan Files' can't fix this.
            Recommend 'Plex Dance' or manual file restoration.

      Library 'Music': 21 item(s) affected
        - Track: "Isn’t She Lovely" (id 25658)
        ...
        - Track: "Ordinary Pain" (id 25679)
    ```


***
[[Back|Menu]]
