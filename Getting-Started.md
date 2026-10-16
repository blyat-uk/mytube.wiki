Five minutes from download to a full feed.

## 1. Install

Grab the file for your system from the [latest release](https://github.com/blyat-uk/mytube/releases/latest):

| OS | File |
|---|---|
| Windows 10/11 (x64) | `-windows-x64-setup.exe` (per-user installer, no admin rights needed) |
| macOS 11+ (Apple Silicon) | `-macos-arm64.dmg` |
| Linux x86_64, Debian / Ubuntu 22.04+ | `-linux-x86_64.deb` |
| Linux x86_64, Fedora / openSUSE | `-linux-x86_64.rpm` |
| Linux x86_64, anything else | `-linux-x86_64.AppImage` |

Every release ships a `SHA256SUMS.txt` to check the files against.

> [!IMPORTANT]
> MyTube is not code-signed, so the first open needs one extra click:
> - **Windows:** SmartScreen may ask you to confirm: **More info → Run anyway**.
> - **macOS:** after copying it to Applications, right-click → **Open**.
>
> Everything else that differs per system, including macOS 27's browser access and the Linux AppImage and tray: **[Platform notes](Platform-Notes)**.

## 2. First launch

MyTube needs three programs: **yt-dlp**, **ffmpeg** and **deno**. Any it cannot find on your system it downloads on first launch, about 150 MB, straight from each publisher and SHA-256-checked. Settings → **Tools** shows the progress. There is nothing to install by hand. Details: [Tools](Tools).

## 3. Add your channels

Click **Add** (<kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>N</kbd>) and paste any of these:

| You paste | You get |
|---|---|
| A channel URL, an `@handle`, or a `UC…` channel id | **Subscribe**: a subscription. Its 30 most recent videos are read in straight away. |
| A video URL or id | A preview of the video, then a choice: **Add** puts it in your feed without subscribing to its channel, **Download** adds it and downloads it, **Download (custom)…** lets you pick the quality first. |
| A playlist URL | A preview of the playlist, with what is new and what you already have. **Add** puts its new videos in your feed as separate videos, **Download** also downloads every one not yet on disk, and **Show the parts** lets you untick some first. |
| A Shorts URL, or a mix | Refused. MyTube does not do Shorts, and a mix is made up fresh for each viewer. |

**Bring all your YouTube subscriptions at once:**

1. At [Google Takeout](https://takeout.google.com/), choose **Deselect all**, tick **YouTube and YouTube Music**, and under its data options keep only **subscriptions**.
2. Export, unzip, and find `subscriptions.csv`.
3. In MyTube: **Add → Import Takeout CSV**, pick the file, untick anything you don't want, **Import**.

## 4. Sign in to YouTube (recommended)

Downloads go out with the YouTube sign-in of a browser on your computer. That is what gets past YouTube's bot checks and what unlocks members-only videos. The default, **Automatic**, picks a browser that is signed in, so most people never touch it. Check Settings → **YouTube sign-in** once, and see [YouTube sign-in](YouTube-Sign-In) if anything there is marked.

## 5. Choose where videos go

Settings → **Downloads**:

- **Folder:** `~/Videos/mytube` on Linux and Windows, `~/Movies/mytube` on macOS, unless you pick another.
- **File names:** one folder per channel, `Channel/Title [id].mkv`. Presets add the upload date, or write your own yt-dlp template.
- **Quality:** best available by default. Cap the resolution, prefer a codec or frame rate, or switch to audio only. See [Using MyTube → Downloading](Using-MyTube#downloading).

Settings → **Player** lists the video players it found (mpv, VLC, SMPlayer, Celluloid, Haruna…). Leave it on **System default** to use whatever your desktop opens videos with.

## Next

- 📺 [Using MyTube](Using-MyTube): filters, search, series, auto-download.
- 🔒 [Cloud sync](Cloud-Sync): use MyTube on more than one computer.
