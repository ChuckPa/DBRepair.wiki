Run DBRepair without any command line arguments to enter the interactive menu.
Run it with one or more command names as arguments to use scripted (batch) mode — each argument is processed in order exactly as if it had been typed at the menu prompt, with no menu redisplayed between steps.

Form:  `DBRepair <options> <commands>`

Example:  `./DBRepair --expungeage 30 auto expunge exit`


* Automatic (This runs Stop, Automatic (Check/Repair/Reindex as needed), Start, and Exit in sequence — useful for unattended maintenance via `cron` or a scheduled task. If command-line EOF is reached before an `exit` or `quit` command is processed, DBRepair exits and keeps all temporary files rather than guessing your intent.)
  * `./DBRepair automatic exit`

Certain platforms don't provide for easy command line access. To support those products, DBRepair can be operated by adding command line arguments. If you want simple automatic maintenance, `automatic exit` is all that's needed.

To keep the menu simple, a few settings are command line options. Options go before any command words.

Example: `./DBRepair --nocommit automatic exit`

* `--databases <path>`
  * Directory which contains the Plex Media Server databases. Use it when the container / host cannot be identified. Give the path as seen from the context (namespace) DBRepair is running in. Main and blobs must both be present. DBRepair indicates it's in Manual configuration mode (see [[Manual configuration|Manual-Configuration]]). Interactive and batch use both still work. DBRepair has its own statically-linked SQLite, so no separate "Plex SQLite" path is needed.
  * If DBRepair can perfectly identify the version of your databases, you have full capabilities. If not, it looks for your Plex-generated databases and uses them as additional identification.
* `-c, --cache <MB>`
  * SQLite cache size in MB. Must be less than free memory. No effect in this release; the cache size is set internally.
* `--cacheage <N>`
  * Age limit in days for [[Prune (21)|Menu:-Prune]] (PhotoTranscoder cache). Range 1-999. Default 30. Environment: `DBREPAIR_CACHEAGE`
* `--downloaddir <path>`
  * Directory for update downloads ([[Update (88)|Menu:-Update]]). Must already exist and be writable, otherwise an error. If not specified, DBRepair uses the `DownloadDir` setting or the `DBREPAIR_DOWNLOADDIR` directory, then the first writable of your `HOME`/Downloads, `HOME`/Download, `HOME`/Desktop, then your `HOME` directory itself. If none of them are writable, DBRepair will not be able to download updates for you.
* `--expungeage <N>` (alias `--expunge`)
  * Age limit in days for [[Expunge (22)|Menu:-Expunge]]. Range 1-3000. Default 180. Environment: `DBREPAIR_EXPUNGEAGE`
* `-f, --force`
  * Continue on a damaged database where the command would refuse. Applies to `vacuum`, `reindex`, `expunge` and `deflate`.
* `-i, --ignore`
  * Ignore duplicate/constraint errors. Same as the [[Ignore (42)|Menu:-Ignore]] menu command.
* `-n, --nocommit`
  * Do not make changes live. Changed databases are left in `dbtmp`.  Only one command can be invoked when --nocommit is specified.
* `--notrunning`
  * Treat Plex Media Server as not running. For isolated runs on a host with a live Plex Media Server in another context (namespace).
* `--pms=<version>`
  * Plex Media Server version the databases came from, e.g. `--pms=1.43.0.10162`. Overrides version detection. A trailing build hash is ignored.
* `--prompt`
  * Pause after each command with `Press any key to continue ...` before the menu is shown again. Interactive mode only. No pause after an empty command. Environment: `DBREPAIR_PROMPT`
* `-v`
  * Verbose output.
* `-V, --version`
  * Show version and exit.
* `-h, --help`
  * Show usage and exit.

Several of these can also be set with environment variables (see [[Environment variables|Environment-Variables]]) or saved [[settings|Menu:-Settings]]. Which value wins: command line, then saved setting, then environment variable, then default.





***
[[Back|Menu]] | [[Next|Typical-Usage]]