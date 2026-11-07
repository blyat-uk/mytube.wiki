<details>
<summary><b>Downloads fail with "Sign in to confirm you're not a bot"</b></summary>

YouTube wants a signed-in download. Open Settings → **YouTube sign-in** and make sure the source it shows is **signed in**. See [YouTube sign-in](YouTube-Sign-In).
</details>

<details>
<summary><b>Downloads stopped working, and I installed yt-dlp myself</b></summary>

MyTube uses a yt-dlp you installed (Homebrew, pip, a package manager) as it is and never updates it, and an out-of-date yt-dlp is the usual reason YouTube downloads stop working. Update it the way you installed it: `brew upgrade yt-dlp`, `pip install -U yt-dlp`, or your package manager. Settings → **Tools** shows which yt-dlp is in use. See [Tools](Tools#which-copy-is-used).
</details>

<details>
<summary><b>Members-only videos don't show up, or won't download</b></summary>

- **Not showing:** in the **Add** dialog's **Subscriptions** list, click the channel and then **Join members**. YouTube's feeds never list members-only uploads, so MyTube only looks for them on channels you have marked.
- **Won't download:** the sign-in MyTube uses has to be the account that holds the membership. Pick that browser by name in Settings → YouTube sign-in, or use a cookies file from it.
</details>

<details>
<summary><b>Windows: my Chrome or Edge isn't usable for sign-in</b></summary>

yt-dlp cannot read the cookies of Chromium browsers on Windows, and there is no fix planned upstream. Use Firefox, or export a cookies file. See [YouTube sign-in](YouTube-Sign-In#cookies-files).
</details>

<details>
<summary><b>macOS: my browsers say "no access"</b></summary>

macOS 27 walls off browser data from other apps. Give MyTube **Full Disk Access**, and add it again after every update. Steps: [Platform notes → macOS 27](Platform-Notes#macos-27-and-browser-cookies).
</details>

<details>
<summary><b>Where are the Shorts?</b></summary>

Not in MyTube, by design. They are left out of every feed, and the Add box refuses them, whether pasted as a Shorts link, as an ordinary video link, or inside a playlist.
</details>

<details>
<summary><b>A video's title changed, but its file still has the old name</b></summary>

MyTube picks up renames among each channel's 30 most recent videos. A file you already downloaded keeps the name it was saved under.
</details>

<details>
<summary><b>Include subtitles is on, but a download has no subtitles</b></summary>

- **The uploader added none.** MyTube only includes subtitles the uploader provided, never YouTube's automatic captions, and most videos have only those.
- **Audio only:** subtitles need the MKV or MP4 container, so audio files never carry them.
- **YouTube refused one:** rather than fail, MyTube downloaded the video without subtitles. Delete the file and download it again to try once more.
</details>

<details>
<summary><b>A channel is struck through in the Subscriptions list</b></summary>

YouTube terminated that account. MyTube stops checking it but keeps its videos. To remove it, click it and then **Remove**, or leave it.
</details>

<details>
<summary><b>New videos are slow to arrive, or a check took long</b></summary>

YouTube's channel feeds sometimes go down for hours, for everyone. MyTube falls back to reading the channel pages, which is slower but keeps new videos coming. Nothing to fix on your side.
</details>

<details>
<summary><b>Linux: no tray icon (GNOME)</b></summary>

The tray needs a StatusNotifierItem host. KDE has one built in; on GNOME install the **AppIndicator** extension. Without a tray, closing the window quits MyTube.
</details>

<details>
<summary><b>Linux: the AppImage won't start</b></summary>

Install your distribution's FUSE 2 package (`libfuse2` / `fuse2`), or run it with `--appimage-extract-and-run`.
</details>

<details>
<summary><b>Windows: SmartScreen blocks the installer</b></summary>

The installer is not code-signed. Choose **More info → Run anyway**.
</details>

<details>
<summary><b>How do I update MyTube?</b></summary>

MyTube tells you when a new release is out (a green ↑ beside Settings, the tray menu, Settings → About) but never installs itself. Download the new release and install it over the old one. Your library and settings carry over. On macOS, re-add MyTube to Full Disk Access afterwards if you use it.
</details>

## Still stuck?

[Open an issue](https://github.com/blyat-uk/mytube/issues/new) with your MyTube version (Settings → About), your OS, and what you saw.
