DBRepair starts and stays up while Plex Media Server is running, so an interactive repair/test session is possible. Commands that use the databases will not execute until Plex Media Server is stopped.

Manual configuration bypasses automatic host detection, so DBRepair cannot start or stop Plex Media Server. Stop Plex Media Server yourself first.

Use it with the `--databases <path>` option when your host or container image isn't recognized automatically (see [[Supported hosts|Supported-Hosts]] and [[Command line options|Command-Line-Options]]). A saved `Databases` [[setting|Menu:-Settings]] does the same at every start, until you clear it.

Scripted example:

`./DBRepair --databases "/real/host/directory/...../Databases" auto prune`

Interactive example:

`./DBRepair --databases /real/host/directory/...../Databases`

# Warnings you may see

DBRepair looks for the Plex cache and log folders two levels above the databases folder. If either is missing it prints a warning and continues:

```text
WARNING: Manual config provided. Cache directory (<databases>/../../Cache/PhotoTranscoder) not found.
         Default Cache directory location ignored.
WARNING: Manual config provided. Plex log directory (<databases>/../../Logs) not found.
```

On macOS, Manual configuration also prints this warning before each prompt unless DBRepair is run with `sudo` privileges:

```text
WARNING: Attempting to run without 'root' privilege.  Operations may fail.
```


***
[[Back|Environment-Variables]] | [[Next|Synology-DSM7]]
