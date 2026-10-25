# Updates

Release builds look for a new version when you press *Check now* in Settings → Updates (no
automatic checks yet). Nothing is installed on its own: you read what changed, choose
Install, then *Restart Fogu*, and your tabs come back.

## Where
- **Linux x86_64:** the installed binary and the AppImage update themselves.
- **macOS, Windows, other Linux architectures:** the page links to the download for now.

## Safe
Before anything is replaced, Fogu checks:
- the Ed25519 signature of the archive;
- its size and SHA-256 against the release and against `SHA256SUMS`;
- every file in the archive, and the version of the new binary;
- that the release wasn't changed or withdrawn in the meantime.

If a check fails, your current Fogu stays as it is. Install is also refused when the release
notes are missing or when your version needs an intermediate upgrade.

## Turn it off
Set `FOGU_DISABLE_UPDATER=1`, or put a `.fogu-managed` file next to the executable (package
managers should do this). Builds from source and distribution packages have no updater: the page
says "Updates are managed by your installation method".

Needs the system's `curl`.
