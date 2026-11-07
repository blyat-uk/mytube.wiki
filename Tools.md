MyTube does its YouTube work through three programs it does not ship. It finds them on your system, or fetches them for you.

| Tool | What for |
|---|---|
| [**yt-dlp**](https://github.com/yt-dlp/yt-dlp) | Reads channel pages and downloads every video |
| [**ffmpeg**](https://ffmpeg.org/) (with ffprobe) | Merges the separate video and audio streams, converts audio, embeds thumbnails |
| [**deno**](https://deno.com/) | The JavaScript runtime yt-dlp needs to solve YouTube's challenges |

Settings → **Tools** shows which copy of each is in use, its version and where it came from.

## Which copy is used

**A copy already on your system always comes first**, and MyTube downloads its own only when it finds none it can use:

| Tool | A system copy counts if |
|---|---|
| yt-dlp | It runs, and is **2025.11.12 or newer** (older ones lack an option MyTube needs) |
| ffmpeg | It is there |
| deno | It is **2.3 or newer** |

"The system's" means anything on your `PATH`, plus the places a desktop launch tends to miss: Homebrew, `~/.deno/bin`, WinGet and scoop.

> [!IMPORTANT]
> **A yt-dlp you installed yourself is yours to keep current.** yt-dlp is the tool that breaks when YouTube changes, and MyTube does not update a copy it did not install. Update it the way you installed it: `brew upgrade yt-dlp`, `pip install -U yt-dlp`, or your package manager. If downloads start failing, that is the first thing to try; uninstalling it lets MyTube fetch and update its own instead.

## What gets downloaded

Only the tools MyTube cannot find, about **150 MB** in all, roughly **500 MB** unpacked (the static ffmpeg and ffprobe builds are about 350 MB of that).

| Tool | Source |
|---|---|
| yt-dlp | yt-dlp's own standalone releases on GitHub (on macOS the folder build, which starts in a fraction of a second where the single-file one took about 10 seconds every time) |
| deno | deno's own releases on GitHub |
| ffmpeg on Linux and Windows | [yt-dlp/FFmpeg-Builds](https://github.com/yt-dlp/FFmpeg-Builds) |
| ffmpeg on macOS | [martin-riedl.de](https://ffmpeg.martin-riedl.de/) |

> [!NOTE]
> **Every download is checked against its publisher's SHA-256 checksum before anything is installed**, and only a verified file replaces an existing one. A failed download or update never leaves you without a working tool.

They go into your local data folder, which is never synced or roamed:

| OS | Tools folder |
|---|---|
| Windows | `%LOCALAPPDATA%\mytube\bin` |
| macOS | `~/Library/Application Support/mytube/bin` |
| Linux | `~/.local/share/mytube/bin` |

## Updates

MyTube's own yt-dlp, while it is the one in use, is checked for updates **once a day**. An update never interrupts a download: MyTube waits until none is running before swapping it in. Settings → Tools has **Check for updates** and the update channel (with a yt-dlp of your own in use, the button is gone and these only apply to a copy MyTube may download later):

- **Nightly** (default, recommended by yt-dlp): YouTube breaks things often, and the fixes reach nightly first.
- **Stable**: the tagged releases.

ffmpeg and deno are not updated: neither goes stale against YouTube.

## Use your own

To force a specific binary, set its path in `settings.json` ([where it lives](Privacy#where-your-data-lives)) with MyTube closed:

```json
"ytdlp_path": "/opt/yt-dlp/yt-dlp",
"ffmpeg_path": "/usr/local/bin/ffmpeg",
"deno_path": "/home/me/.deno/bin/deno"
```

A path set here always wins. Leave it empty (`""`) to go back to automatic.
