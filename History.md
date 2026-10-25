# History

## Tab recovery
On restart Fogu brings back your tabs, splits and their profiles (Settings → Tab recovery →
*Restore the tabs on restart*, `[recovery] enabled`, on by default; a change takes effect at the
next start). Turning it off also deletes the saved files. *Clear saved sessions* deletes them on
demand.

The layout is saved every second, scrollback every 30 seconds and when Fogu closes normally. A
second window opened while Fogu runs starts clean and leaves the saved tabs alone. To start once
without recovery: `fogu --no-recovery`.

## Scrollback
- **Local tabs:** the last 1,000 lines come back (`restore_scrollback`, which a profile can
  override; `scrollback_lines`). They are saved unencrypted, in files only your user can read.
- **SSH tabs:** off by default (`restore_ssh_scrollback`). When on, the history is saved only
  encrypted, with a key kept in your system's keyring; without a keyring, SSH tabs come back empty.

## After a reconnect
A pane that restarts or reconnects keeps its screen and scrollback below a dim "restarted" /
"reconnected" line (`[terminal] keep_history_on_restart`, on by default).

## Recent profiles
- The start page lists the last 6 profiles you opened.
- The sidebar's *Recent* section shows 3 (Settings → Profile sidebar → *Recent profiles*,
  `[appearance] recent_profiles`, 0 to 50; 0 hides it).

On macOS, `Cmd+Q` skips the final save: tabs come back, the last ~30 s of scrollback may not.
