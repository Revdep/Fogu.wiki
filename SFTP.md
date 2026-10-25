# SFTP

## The panel
- Opens beside the shell (`Ctrl+Shift+O`, macOS `Cmd+Shift+O`) on the same SSH connection: no
  second login.
- Follows the shell's directory as you `cd` (needs OSC 7 from the shell; `follow_cwd`). Browsing
  by hand turns following off; *cd terminal here* moves the shell to the panel's folder.
- Upload, download, drag and drop, rename, delete, new folder, permissions.
- Transfers with progress and cancel. When the target already exists, a dialog offers to
  overwrite or resume: a download continues from `<name>.part`, an upload appends to the shorter
  remote file.
- Downloads go to `~/Downloads` unless `download_dir` says otherwise.

## Drag and drop from the file manager
macOS and Windows accept drops directly. On Linux they need X11: under Wayland turn on Settings →
SFTP → *Enable drag & drop on Wayland* (`wayland_drag_and_drop`) and restart, and Fogu opens on
XWayland (if XWayland isn't running, it stays on Wayland without drops). On HiDPI screens it may
look small or blurry, KDE's window blur is off and input methods need `XMODIFIERS`. Shells and the
apps Fogu opens stay on Wayland. By Nicola ([@Oginexe](https://github.com/Oginexe)),
[#11](https://github.com/Revdep/Fogu/pull/11).

## Safety against hostile servers
- Dangerous names are refused: empty, `.`/`..`, slashes, control and bidi characters, overlong
  names; on Windows also reserved device names (`CON`, `NUL`, `COM1`…) and `\:<>"|?*`.
- Downloads leave 1 GiB free on your disk (`free_space_reserve_bytes`) and stop at the size the
  server announced (`allow_growing_files`, `max_download_bytes` change that).
- Downloaded files are not executable unless you turn on *Keep the executable bit*
  (`keep_executable_bit`).
- Nothing opens by itself. *Open* and *Download and open* never launch executables or installers
  (scripts, AppImage, `.desktop`, `.exe`, `.deb`, `.pkg`…): those are only shown in the file
  manager.

## Settings
Settings → SFTP (Panel, Downloads, Limits), or `[sftp]` in `config.toml`:

| Key | Default |
|---|---|
| `download_dir` | `~/Downloads` |
| `show_hidden` | off |
| `follow_cwd` | on |
| `max_parallel_files` | 4 per connection |
| `request_timeout_secs` | 60 |
| `keep_partial` | off: a cancelled or failed download deletes its `.part` |
| `transfer_linger_secs` | 10 |
| `max_listing_entries` | 100000 |
| `max_walk_entries` / `max_walk_depth` | 200000 / 64 |
| `free_space_reserve_bytes` | 1 GiB |
| `keep_executable_bit` | off |
| `wayland_drag_and_drop` | off |
