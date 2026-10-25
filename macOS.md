# macOS

## Install
Apple Silicon (M1 and later):

```bash
curl -fsSLo Fogu.zip https://github.com/Revdep/Fogu/releases/latest/download/Fogu-macos-aarch64.zip
mkdir -p ~/Applications && tar -xf Fogu.zip -C ~/Applications && rm Fogu.zip
```

Intel:

```bash
curl -fsSLo Fogu.zip https://github.com/Revdep/Fogu/releases/latest/download/Fogu-macos-x86_64.zip
mkdir -p ~/Applications && tar -xf Fogu.zip -C ~/Applications && rm Fogu.zip
```

## Downloaded with a browser
Double-clicking the zip fails (Archive Utility rejects the update signature at its start). Extract
it in Terminal and unblock Fogu, which is not notarized by Apple. Apple Silicon:

```bash
mkdir -p ~/Applications && tar -xf ~/Downloads/Fogu-macos-aarch64.zip -C ~/Applications
xattr -dr com.apple.quarantine ~/Applications/Fogu.app
```

Intel:

```bash
mkdir -p ~/Applications && tar -xf ~/Downloads/Fogu-macos-x86_64.zip -C ~/Applications
xattr -dr com.apple.quarantine ~/Applications/Fogu.app
```

## `fogu` from a terminal
```bash
mkdir -p ~/.local/bin && printf '#!/bin/sh\nexec ~/Applications/Fogu.app/Contents/MacOS/fogu "$@"\n' > ~/.local/bin/fogu
chmod 755 ~/.local/bin/fogu
```

## Good to know
- **Option key:** Option + a letter is Meta; Option + other character keys types the character
  (`@`, `#`, `[`). Option + arrows, Backspace or Enter send Alt as usual. If your layout puts
  characters on Option + a letter, set `alt_is_meta = false` under `[terminal]`.
- **Cmd key:** Cmd + a letter that is not a Fogu shortcut does nothing, as in Terminal.app.
- **Locale:** shells started from Finder or the Dock get `LANG` from the system language.
- **Config** lives in `~/.config/fogu`.
- **Passwords** are in the login Keychain (service `fogu`); after an update macOS may ask once.
- **Cmd+Q** skips the final save: tabs come back, the last ~30 s of scrollback may not.
- **Updates:** the Updates page links to the download for now.

## Uninstall
Delete `~/Applications/Fogu.app` and `~/.local/bin/fogu`. Settings stay in `~/.config/fogu` and
`~/.local/state/fogu`, passwords in the Keychain.
