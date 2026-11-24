* MENU SETTINGS - (Settings 2): Main menu entries
  * **Overview:** Chooses which commands the main menu lists. All are ON by default. OFF only hides a command. A hidden command is always accessible, by number, by name and on the command line. Changes show on the main menu at once.

  * **Keys:** ↑/↓ move, through both columns. Space is the action key: it toggles ON/OFF. R resets all to ON. S saves. Return exits.

  * **Saved as:** One line per entry, in main menu order: `Menu-Stop=Yes` or `No` (`<key>Menu-Stop</key><string>Yes</string>` on macOS), in the DBRepair settings file with Program Settings. [[File location and format|Menu:-Settings]].

  * **Safety status:** Safe. Does not touch the databases.

  * **Sample Output:** Import, Deflate and Ignore switched OFF (all are ON by default)

    ```text
    Menu Settings

    [  ON ] - Stop                         [  ON ] - Status
    [  ON ] - Automatic                    [  ON ] - History
    [  ON ] - Check                        [  ON ] - Revert
    [  ON ] - Vacuum                       [  ON ] - Prune
    [  ON ] - Repair                       [  ON ] - Expunge
    [  ON ] - Reindex                      [ OFF ] - Deflate
    [  ON ] - Start                        [  ON ] - Orphans
    [ OFF ] - Import                       [ OFF ] - Ignore
    [  ON ] - Replace                      [  ON ] - Update
    [  ON ] - Show                         [  ON ] - Config

    ↑/↓: Move | Space: Toggle | R: Reset Default | S: Save | Return: Exit
    ```


***
[[Back|Menu:-Settings]]
