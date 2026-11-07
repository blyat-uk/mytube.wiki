MyTube has **no telemetry, no analytics and no crash reporting**. It never writes anything back to YouTube: no watch history, no likes, no subscriptions. Your library lives on your computer.

## Who MyTube talks to

| Server | When | Why |
|---|---|---|
| `www.youtube.com` | Each check for new videos | Channel feeds and channel pages, to find new uploads and renamed titles. **Signed out.** |
| `www.youtube.com` | When a video is new to your library, and when you paste a video into **Add** | Its watch page, for the real upload date and the preview. Also whether it is a Short. **Signed out.** |
| `www.youtube.com` | When you paste a playlist into **Add** | The playlist's list of videos, through yt-dlp, **with your [YouTube sign-in](YouTube-Sign-In)**, so your own private playlists work too. |
| `www.youtube.com` and YouTube's video servers | When you download | The download itself, through yt-dlp, **with your [YouTube sign-in](YouTube-Sign-In)**. Only this and reading a pasted playlist carry it. |
| `i.ytimg.com` | When a video is new to your library, or shown in an **Add** preview | Its thumbnail, saved locally once it is in your library |
| `yt3.googleusercontent.com` | When a channel you follow is checked and its picture is new or changed | The channel's picture, saved locally |
| `github.com` | First launch, then once a day | Missing tools, and updates to the yt-dlp MyTube downloaded (never to one you installed). See [Tools](Tools). |
| `registry.npmjs.org` or `github.com` | Only if your yt-dlp lacks it | yt-dlp fetches its YouTube challenge solver |
| `ffmpeg.martin-riedl.de` | First launch, macOS only, if ffmpeg is missing | ffmpeg for macOS |
| `api.github.com` | Once a day | Is there a newer MyTube? Turn it off in Settings → About. |
| `mytube-sync.blyat.uk` | **Only with sync turned on** | Your encrypted library. See [Cloud sync](Cloud-Sync). |
| `challenges.cloudflare.com` | **Only when you turn sync on** | The "are you a person" check |

Nothing else: no analytics endpoint, no ads, no tracking.

## Where your data lives

| OS | Settings, library and thumbnails | Downloaded tools |
|---|---|---|
| Windows | `%APPDATA%\mytube` | `%LOCALAPPDATA%\mytube\bin` |
| macOS | `~/Library/Application Support/mytube` | `~/Library/Application Support/mytube/bin` |
| Linux | `~/.config/mytube` | `~/.local/share/mytube/bin` |

Inside the first folder:

| File | Holds |
|---|---|
| `mytube.db` | Your channels and videos, and what you watched, hid and linked |
| `settings.json` | Your settings |
| `thumbs/` | Cached thumbnails, and channel pictures in `thumbs/channels/` |
| `cookies/` | MyTube's copy of a cookies file you picked, readable only by you |
| `sync.json` | Your sync code, only while sync is on. Readable only by you. |

Downloaded videos go wherever you chose in Settings → Downloads.
