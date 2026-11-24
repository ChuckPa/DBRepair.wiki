* CONFIG - (Option 90): Show Current Host Configuration (Debugging/Verification)
  * **Overview:** Shows the current host configuration: host type and versions, the database paths and their state, runtime settings such as cache size, page size, cache age and expunge age, any saved [[settings|Menu:-Settings]], the Plex Media Server start/stop capability, and this session's history. This is useful to verify DBRepair detected your host and runtime environment correctly.  When asking for help, the `config` output, with the logfile, provides a great deal of info.

  * **Availability:** May be run at any time. Unlike other commands, `config` cannot be abbreviated; the full word (6 characters) is required.

  * **Safety status:** Safe — read-only.

  * **Sample Output:**

    ```text
    Enter command # -or- command name (4 char min) : config


    --- [ DBRepair: Host Configuration Dump ] ---

      Version:            [26.11.00]
      Os                  [1]
      Uid / Gid           [501:20]
      Username            [chuck:staff]
      Home Directory:     [/Users/chuck]
      Host Type:          [macOS 26.7.1 (Tahoe)]
      Distro Name:        [macOS 26.7.1 (Tahoe)]
      Time Stamp:         [2026-10-26_16-55-29-507]

      Manual Config:      No
      Root Required:      No
      Scripted Mode:      No
      Ignore Errors:      No
      Fail Status:        No
      Global Damaged:     No
      Suppr SQLite Drift: Yes
      Commit Changes:     Yes

      --- Main Database ---
      Path:               [/Users/chuck/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db]
      Checked:            No
      Damaged:            No
      Checked FTS:        No
      FTS Damaged:        No
      Bloated:            No
      Fragmented:         No

      --- Blobs Database ---
      Path:               [/Users/chuck/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.blobs.db]
      Checked:            No
      Damaged:            No
      Checked FTS:        No
      FTS Damaged:        No
      Bloated:            No
      Fragmented:         No

      Owner UID/GID:      501:20
      Default Perms:      0644
      Stat Format:        [-f]
      Stat Bytes:         [%z]
      Stat Perms:         [%Lp]

      Package Dir:        [/Applications/Plex Media Server.app]
      SQLite Version:     [3.53.3]
      Plex Version:       [1.43.5.11029]
      Plex Log Dir:       [/Users/chuck/Library/Logs/Plex Media Server]
      App Support Dir:    [/Users/chuck/Library/Application Support]
      Database Dir:       [/Users/chuck/Library/Application Support/Plex Media Server/Plug-in Support/Databases]
      Database Temp Dir:  [/Users/chuck/Library/Application Support/Plex Media Server/Plug-in Support/Databases/dbtmp]
      Main DB Path:       [/Users/chuck/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db]
      Blobs DB Path:      [/Users/chuck/Library/Application Support/Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.blobs.db]
      Cache Dir:          [/Users/chuck/Library/Caches/PlexMediaServer/PhotoTranscoder]
      Log File:           [/Users/chuck/Library/Application Support/Plex Media Server/Plug-in Support/Databases/DBRepair.log]
      Pid File:           []
      Temp Dir (Local):   [/tmp]
      System Temp:        [/tmp]
      Main Schema Key:    [202609141200]
      Main Schema Path:   [<memory>:1430511029:202609141200]
      Blobs Schema Key:   [202609141200]
      Blobs Schema Path:  [<memory>:1430511029:202609141200]

      Sqlite3 Cache Size  [0]
      Sqlite3 Page Size   [4096]
      Cache Age           [30]
      Download Dir        [/Users/chuck/Downloads]
      Expunge Age         [180]
      DBRepair Notify Cmd []

      Settings:
        DownloadDir       [/Users/chuck/Downloads]

      Pidof Utility:      [pgrep]
      Have Start/Stop:    (Yes)
      Start Command:      [TMPDIR=/tmp osascript -e 'tell app "Plex Media Server" to launch']
      Stop Command:       [TMPDIR=/tmp osascript -e 'tell app "Plex Media Server" to quit']

      --- Stack State ---
      Stack Top:          [0]
      Stack Count:        [0]
                          (No History to show.)
    ------------------------------------------------------

    ```


***
[[Back|Menu]]
