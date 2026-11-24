* PROGRAM SETTINGS - (Settings 1): Program variables
  * **Overview:** One row per setting with its current value. Unset settings show their default. Changes take effect immediately, except `Databases`, which takes effect at the next start. Changing it shows `Settings take effect at the next start.`

  * **Keys:** ↑/↓ move. Space is the action key: it edits a number or path, and toggles Yes/No. D sets the highlighted setting to its default. R resets all settings to their defaults. S saves. Return exits.

  * **Editing:** Space opens an edit box holding the current value. A `(host default)` setting starts empty.
    * Return accepts, Esc aborts. ←/→, Home, End, Del and Backspace work as usual.
    * An empty entry makes no change. An invalid value shows `ERROR: <Name> must be <rule>.` and the box stays open.

  * **Dimmed settings:** A dimmed setting can't be changed on this host, and the cursor skips it. For example, `Databases` on macOS shows the host's path, dimmed and marked `(locked)`.

  * **Settings:** What each one does. The page shows only the name and value.

    Name          | Default        | Valid values
    ---           | ---            | ---
    `CacheAge`    | 30             | Prune age limit, 1-999 days
    `Databases`   | (host default) | Directory of the Main and Blobs databases
    `DbCacheSize` | (host default) | SQLite cache MB, 1-128. `0` = host default
    `DownloadDir` | (host default) | Writable directory for update downloads
    `ExpungeAge`  | 180            | Expunge age limit, 1-3000 days
    `PageSize`    | 4096           | DB page size. Power of 2, 512-65536
    `Prompt`      | No             | Yes or No. Yes pauses after each command
    `UpdateCheck` | No             | Yes or No. Yes checks for an update once at startup

    In paths, `~` and `~/path` expand to your home directory (`$HOME`, or `%USERPROFILE%` on Windows). The expanded path is what's shown and saved. `~otheruser` is not supported. Paths cannot contain `"` or `<`.

  * **Saved in:** The DBRepair settings file with Menu Settings. [[File location and format|Menu:-Settings]].

  * **Technical quirks & behavior:** `--databases` overrides the `Databases` setting.

  * **Safety status:** Safe. Does not touch the databases.

  * **Sample Output:** macOS, cursor on `CacheAge`

    ```text
    Program Settings

      CacheAge      30
      Databases     /Users/user/Library/Application Support/Plex Media Ser (locked)
      DbCacheSize   (host default)
      DownloadDir   (host default)
      ExpungeAge    180
      PageSize      4096
      Prompt        No
      UpdateCheck   No

    ↑/↓: Move | Space: Edit | D: Default | R: Reset All | S: Save | Return: Exit
    ```

  * **Sample Output:** Invalid value. The underlined edit box stays open on `CacheAge`

    ```text
    Program Settings

      CacheAge      5000
      Databases     /Users/user/Library/Application Support/Plex Media Ser (locked)
      DbCacheSize   (host default)
      DownloadDir   (host default)
      ExpungeAge    180
      PageSize      4096
      Prompt        No
      UpdateCheck   No

    ERROR: CacheAge must be a number from 1 to 999.

    Return: Done | Esc: Abort Edit
    ```


***
[[Back|Menu:-Settings]]
