# Uninstalling

Uninstall MyTube the usual way for your system (Settings → Apps on Windows, drag to the Bin on macOS, your package manager on Linux).

That removes the app but **not your data or the tools it downloaded**. To remove everything, delete these folders as well:

| OS | Settings, library and thumbnails | Downloaded tools |
|---|---|---|
| Windows | `%APPDATA%\mytube` | `%LOCALAPPDATA%\mytube\bin` (the uninstaller leaves it) |
| macOS | `~/Library/Application Support/mytube` | `~/Library/Application Support/mytube/bin` |
| Linux | `~/.config/mytube` | `~/.local/share/mytube/bin` |

Downloaded videos stay wherever you saved them.

> [!TIP]
> Using [Cloud sync](Cloud-Sync)? Choose **Turn off sync…** first. Your encrypted copy on the server is deleted on its own once nothing has synced with the code for 90 days.
