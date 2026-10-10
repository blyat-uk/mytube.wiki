# Privacy

MyTube has **no telemetry, no analytics and no crash reporting**. It never writes anything back to YouTube: no watch history, no likes, no subscriptions. Your library lives on your computer.

## Who MyTube talks to

| Server | When | Why |
|---|---|---|
| `www.youtube.com` | Each check for new videos | Channel feeds and channel pages, to find new uploads and renamed titles. **Signed out.** |
| `www.youtube.com` | When a video is new to your library | Its watch page, for the real upload date. **Signed out.** |
| `www.youtube.com` and YouTube's video servers | When you download | The download itself, through yt-dlp. **The only request that carries your [YouTube sign-in](YouTube-Sign-In).** |
| `i.ytimg.com` | When a video is new to your library | Its thumbnail, saved locally |
| `github.com` | First launch, then once a day | Missing tools and yt-dlp updates. See [Tools](Tools). |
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
| `thumbs/` | Cached thumbnails |
| `cookies/` | MyTube's copy of a cookies file you picked, readable only by you |
| `sync.json` | Your sync code, only while sync is on. Readable only by you. |

Downloaded videos go wherever you chose in Settings → Downloads.
