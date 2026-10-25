# Fogu

A terminal for people who live on remote servers. Click a host and you are in a shell; open the
SFTP panel and you browse the same machine on the same connection.

> **Beta:** used daily, but expect rough edges and config changes before 1.0.

## Features
- [Terminal](Terminal): tabs, splits, colours, keys
- [SSH](SSH): profiles, `~/.ssh/config`, authentication, forwarding
- [SFTP](SFTP): file browser on the shell's connection
- [History](History): tabs and scrollback that survive a restart
- [Updates](Updates): optional, signed updates

## Systems
- [Linux](Linux)
- [macOS](macOS)
- [Windows](Windows) (alpha)

Configuration lives in `~/.config/fogu/config.toml` (Windows: `%APPDATA%\fogu\config.toml`).
Fogu works without it; every page of Settings (`Ctrl+,`) writes there.
