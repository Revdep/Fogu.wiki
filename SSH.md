# SSH

## Profiles
- Sidebar with groups and search; quick connect with `user@host:port` (no IPv6 addresses yet).
- Quick picker (`Ctrl+Shift+E`, macOS `Cmd+E`): type a few letters and press Enter;
  Shift+Enter opens it next to the focused pane. Enter with no match connects to what you typed.
- Profile page, in sections: General, Appearance, Connection, Authentication, Network,
  Algorithms, Login scripts, Terminal. It writes only the values you change and keeps your
  comments in `config.toml`.
- Right-click a stored or built-in profile → *Use for new tabs*: every new tab opens it, and it is
  marked "default" in the sidebar, the picker and the start page.
- Right-click → *Copy ssh command*.
- Defaults shared by every SSH profile go under `[profile_defaults.ssh]`.

```toml
[[profiles]]
id = "home-server"
name = "Home server"
type = "ssh"
host = "server.lan"
user = "me"
```

## Hosts from `~/.ssh/config`
Every plain `Host` shows up by itself, in the *SSH config* group (`[ssh] read_ssh_config`). The
file is read at start-up and again when the sidebar or picker opens, if it changed. `Include` is
followed; `Match` blocks are skipped.

Fogu uses HostName, User, Port, IdentityFile, IdentitiesOnly, ProxyJump, ProxyCommand,
HostKeyAlias, ForwardAgent, ConnectTimeout, ServerAliveInterval, ServerAliveCountMax and
Local/Remote/DynamicForward. Other directives are listed in a "not supported yet" note when you
connect.

These hosts are read-only in Fogu: *Copy to my profiles* makes an editable copy.

## Authentication
- Tried in order: none, agent, key files, password, keyboard-interactive. `auth` limits a profile
  to one method.
- Keys in OpenSSH, PEM, PKCS#8 and PuTTY `.ppk` format.
- Passwords and passphrases are kept in the system keyring (Secret Service, Keychain,
  Credential Manager), never in a file. If the keyring is missing or locked, Fogu asks for the
  password. `stored_secrets` turns this off per profile.

## Host keys
- An unknown host asks first: *accept once* or *accept and save*.
- A changed key is never accepted silently; replacing it takes an explicit dialog.
- Fogu reads `~/.ssh/known_hosts` and saves to its own `known_hosts` in its config folder.
- `verify_host_keys = false` turns checking off for a profile, with a warning badge.

## Network
- One route per profile: jump host, proxy command, SOCKS5 or HTTP (`CONNECT`) proxy. A proxied
  profile never falls back to a direct connection.
- Tabs, splits and the SFTP panel of the same profile share one connection (`reuse_session`, on),
  which stays open 10 s after its last tab closes.
- Keepalive every 5 s, up to 10 missed replies (`keepalive_interval`, `keepalive_count_max`).
- Algorithm allow-lists per profile (`algorithms`: kex, cipher, hmac, host key, compression).

## When the session ends
`behavior_on_session_end` decides: by default the tab closes if the session ended cleanly.
With `reconnect` (always) or `auto` (only when the connection drops) Fogu reconnects after a
2-second countdown: any key reconnects at once, Esc cancels. The old screen stays above a
"reconnected" line.

## Forwarding
- *Port forwarding* dialog (tab menu or the *Ports* button): local, remote and dynamic (SOCKS5)
  routes, managed live; *Save to profile* stores them in `forwarded_ports`.
- Agent and X11 forwarding: off by default, flagged when on. X11 uses a fake cookie, as OpenSSH
  does; forwarded X programs can still read your local input.

## Directories and scripts
- Login scripts and a starting directory per profile.
- `remember_cwd` (off by default): a pane that reconnects, splits or is duplicated goes back to
  its last remote directory.
