* SETTINGS - (Option 91): Program Settings and Menu Settings
  * **Overview:** Keeps settings between runs, so they don't need repeating on the command line or in the environment. `settings` opens a selector: `1` or `prog` for [[Program Settings|Settings:-Program]] (program control variables and flags), `2` or `menu` for [[Menu Settings|Settings:-Menu]] (which commands appear on the main menu), `99` or `retu` to return. Names need 4 letters, any case. An empty command returns.
    * A hidden command is always accessible, by number, by name and on the command line.

  * **Availability:** Interactive mode only. Can be used while PMS is running. With commands on the command line (batch mode), or input or output not a terminal, it prints `ERROR: Settings not available in scripted mode.`

  * **Pages:** Program Settings and Menu Settings each take over the terminal window until you press Return. Both use the same layout and keys. Space is the action key. Messages show above the help line.
    * Needs a terminal of at least 78 x 16. A smaller one shows `Terminal too small: <columns> x <rows>`.
    * If the page cannot open, it prints `ERROR: Cannot open the Settings page.  TERM=<term>`.

  * **Which value wins:** Command line, then saved setting, then environment variable, then default.

  * **Saving:** S in either page writes both Program Settings and Menu Settings, and shows `Settings saved to '<path>'.` A failed save shows the reason and `Changes not saved.` Return with unsaved changes asks `Settings not saved.  Save now? (y/N):`. Unsaved changes are lost at exit.

  * **File location:** The file first appears on the first Save, or you can create it by hand.
    * macOS: `~/Library/Preferences/com.chuckpa.dbrepair.plist`
    * Linux, FreeBSD: `$HOME/.dbrepair` (root: `/root/.dbrepair`)
    * Windows: `%LOCALAPPDATA%\DBRepair\DBRepair.ini`

  * **File format:** Names and Yes/No are case-insensitive. Bad values, unknown names and bad lines print a message and are ignored at startup.
    * Linux, FreeBSD, Windows: `Name=Value` lines. Paths need double quotes (`DownloadDir="/share/My Downloads"`). Numbers and Yes/No are bare. `#` starts a comment only at the start of a line.
    * macOS: one `<key>Name</key><string>Value</string>` per line. Tags are lowercase. Lines without `<key>` are skipped with no message.
    * Save rewrites the whole file. Program Settings come first, in alphabetical order, with unset settings as `#Name=Default` (`<!-- Name=Default -->` on macOS). Menu Settings follow in main menu order, as `Menu-Stop=Yes` or `No` (`<key>Menu-Stop</key><string>Yes</string>` on macOS). Your comments and any unknown lines are dropped.

  * **Technical quirks & behavior:** `Menu-Settings`, `Menu-Quit` and `Menu-Exit` added by hand are unknown names.

  * **Safety status:** Safe. Does not touch the databases.

  * **Sample Output:**

    ```text
    Enter command # -or- command name (4 char min) : settings


    Select

      1 - Program Settings
      2 - Menu Settings
     99 - Return

    Enter command # -or- command name : prog
    ```


***
[[Back|Menu]]
