# Windows (alpha)

By Federico ([@Federicokalik](https://github.com/Federicokalik)), [#3](https://github.com/Revdep/Fogu/pull/3).

## Install
Windows 10 (1803 or later) or 11, x86_64. In PowerShell:

```powershell
curl.exe -fsSLo Fogu.zip https://github.com/Revdep/Fogu/releases/latest/download/Fogu-windows-x86_64.zip
Expand-Archive Fogu.zip -DestinationPath $env:LOCALAPPDATA\Programs
& "$env:LOCALAPPDATA\Programs\Fogu-windows-x86_64\fogu.exe"
```

## SSH agent
Fogu uses a `\\.\pipe\` agent: `SSH_AUTH_SOCK` if it names one, otherwise the Windows OpenSSH
agent (a Git Bash socket path is ignored). Start the OpenSSH agent once, in an admin PowerShell:

```powershell
Set-Service ssh-agent -StartupType Automatic; Start-Service ssh-agent
```

## Good to know
- **SmartScreen:** Fogu is not code-signed; choose *More info* → *Run anyway* the first time.
- **Shell:** new tabs open `pwsh`, then Windows PowerShell, then `cmd`.
- **Config:** `%APPDATA%\fogu\config.toml`; hosts from `%USERPROFILE%\.ssh\config`.
- **Passwords** are in the Windows Credential Manager.
- **Closing a tab** ends the shell and the programs running in its console; detached programs
  (`start`, windowed apps like Notepad) keep running.
- **Safety:** Fogu never follows a network (UNC) path from terminal output (links, reported
  folders); its files are readable only by you and SYSTEM; an agent pipe is used only if owned by
  you, SYSTEM or Administrators.
- **Updates:** the Updates page links to the download for now.
- **Alpha limits:** a new tab opens in the current folder only when the shell reports it (OSC 7);
  no "command finished" notification yet.

## Uninstall
Delete `%LOCALAPPDATA%\Programs\Fogu-windows-x86_64`. Settings stay in `%APPDATA%\fogu` and
`%LOCALAPPDATA%\fogu`, passwords in the Credential Manager.
