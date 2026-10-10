# YouTube sign-in

Members-only and age-restricted videos only download for someone signed in, and YouTube's bot checks go easier on a signed-in download. MyTube has no login of its own: it **borrows the YouTube sign-in from a browser on your computer**, or from a cookies file you export.

> [!NOTE]
> The sign-in is used **only for downloads**, and only YouTube ever receives it. Checking for new videos, reading channel pages and fetching thumbnails all happen signed out. See [Privacy](Privacy).

## Pick a source

Settings → **YouTube sign-in**:

| Option | Use it when |
|---|---|
| **Automatic** (default) | You are signed in to YouTube in any browser. MyTube picks the signed-in one; between several, the one you used last. |
| **A specific browser** | You want one browser's account, say the one with the membership. The list marks which are signed in. |
| **Cookies file…** | Your browser can't be read (see below), or you'd rather not share a browser at all. |
| **None** | Download signed out. Members-only and age-restricted videos will fail. |

## Cookies files

Export the cookies of a browser signed in to YouTube, with any cookie extension or tool, and pick the file. All of these work:

| Format | Comes from |
|---|---|
| Netscape `cookies.txt` | "cookies.txt" exporter extensions, yt-dlp, curl |
| JSON | Cookie-Editor, EditThisCookie, Cookie Quick Manager, Playwright, Selenium |
| `name=value; …` | A copied `Cookie:` request header |

MyTube reads the file, tells you whether it is signed in to YouTube, and gives yt-dlp **its own copy**: your file is never modified.

> [!WARNING]
> A cookies file is a live login to your Google account. Keep it somewhere private.

## Browser limits

| System | Limit | Fix |
|---|---|---|
| **Windows** | yt-dlp cannot read Chrome, Edge, Brave or any other Chromium browser (their cookies are locked to the browser). They show as unsupported. | Use Firefox, or a cookies file. |
| **macOS** | Chromium browsers ask for Keychain access. | Allow it, or use Firefox, Safari or a cookies file. |
| **macOS 27** | Other apps are walled off from browser data. Firefox, Chrome, Brave and Edge show as **no access**. Safari always needed this. | Full Disk Access, below. |

### macOS: Full Disk Access

macOS 27 keeps every other app out of the data of Firefox, Chrome, Brave and Edge, so Settings lists them as "no access" (Safari's cookies have always needed the same). MyTube can read them with Full Disk Access, but macOS does not put MyTube in that list on its own:

1. Open System Settings → **Privacy & Security → Full Disk Access**. Settings → YouTube sign-in has a button that opens it.
2. Click **+**, choose **MyTube** in Applications.
3. Restart MyTube.

> [!IMPORTANT]
> MyTube is ad-hoc signed, so macOS ties Full Disk Access to one exact build. **After every update, remove MyTube from the list and add it again.**
>
> The per-browser switches macOS shows for MyTube under **Files & Folders** are a different permission that lasts only until MyTube quits. A cookies file needs none of this.
