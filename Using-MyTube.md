- [The feed](#the-feed)
- [New videos](#new-videos)
- [Filters and sorting](#filters-and-sorting)
- [Search](#search)
- [Series](#series)
- [Downloading](#downloading)
- [Your subscriptions](#your-subscriptions)
- [Auto-download](#auto-download)
- [Members-only videos](#members-only-videos)
- [Tray and window](#tray-and-window)
- [Keyboard and mouse](#keyboard-and-mouse)
- [Staying up to date](#staying-up-to-date)

## The feed

**Subscriptions** is every video from the channels you follow, newest first. Click a card to do what it is ready for: **Download**, then **Play** once the file is on disk.

Point at a card and four buttons take the place of its title, always in the same order. Point at one and it says what it does:

| Button | What it does |
|---|---|
| Download · Play · Retry · Cancel | Whatever a click on the card does right now |
| Watched | Marks it watched; **Unwatch** takes it back |
| YouTube | Opens the video on YouTube |
| Hide · Delete · Un-hide | **Hide** from the feed; **Delete** the downloaded file (or, for a video you added by hand, the video); **Un-hide** a hidden one. It turns red only when it can't be undone. |

Deleting a file asks on the card itself: **Keep** or **Delete file**. Moving the pointer away, <kbd>Esc</kbd>, or a few seconds without an answer keeps the file.

Right-click a card for everything. The menu starts with what you can do with the video, then where it can take you, then what removes it, with what can't be undone in red at the very bottom:

| Action | What it does |
|---|---|
| Download (custom)… | Pick the exact video and audio tracks for this one download |
| Mark as watched / unwatched | Watched videos can be filtered out of the feed. Marking a downloaded video watched asks whether to delete its file, or just deletes it if you [turned that on](#after-watching). |
| Open on YouTube | Opens the video in your browser |
| See all videos from *channel* | Show only that channel's videos. Clears the search and leaves an open series; your other filters stay as they are. |
| Find siblings | Show every part of the series this video belongs to. Not offered while **Group siblings** is on, since the series is already one card there. |
| Hide from feed | Gone from the feed, kept in the library. **Include hidden** brings it back. A video on a card of its own takes its series with it: any part that joins it later is hidden too. Hiding one part of a series asks first whether to hide just that video or the whole series. |
| Delete downloaded file | Frees the space. The video stays in your feed. |
| Delete | Only for videos you added by hand. A subscription's video would just come back on the next check, so those are hidden instead. |

**Downloads** lists everything you have downloaded, most recent first, with play, cancel, retry and delete. Every row also opens its video on YouTube.

## New videos

MyTube checks every channel **every 30 minutes** and when it starts. A toast says how many new videos arrived. Check right now with the refresh button or <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>R</kbd>.

Settings → **New videos**:

| Setting | Default | Notes |
|---|---|---|
| Check every | 30 minutes | 1 minute to 24 hours |
| Also check when MyTube starts | On | Off: the first check waits for the interval |
| How far back each channel is read | 30 videos | Up to 500. Raising it reads further back into every channel you already follow, once. Lowering it removes nothing. |

> [!NOTE]
> YouTube's feeds sometimes go down for hours at a time, for everyone. MyTube notices and switches to reading the channel pages instead, so new videos keep arriving.

## Filters and sorting

Every filter is in **All filters**, at the right of the top row. It opens a panel over the right of the feed; changes apply as you make them, and **Clear** turns off everything that narrows the list (grouping and the order stay as they are). Press <kbd>Esc</kbd>, the ✕, or anywhere in the feed to close it.

**Star** a filter (or a [saved view](#saved-views)) in that panel to keep it in the top row as well, so the ones you use are one click away. Unwatched, Group siblings and the sort start out starred. If the window is too narrow for all of them, the starred ones shrink to icons and then tuck back into All filters; a number on **All filters** counts any filter that is on but out of sight. Your stars are kept per computer.

| Filter | Shows |
|---|---|
| **Unwatched** | Only what you have not watched |
| **Downloaded** | Only what is on disk |
| **Include hidden** | Hidden videos too |
| **Group siblings** | Each series as one card (on by default) |
| **Continue watching** | Series you are partway through (while grouped) |
| **Auto-downloading** | Series whose new parts download on their own (while grouped) |
| **Length** | Shows at least this long (a slider from 30m, then every hour up to 10h) and, while grouped, with at least this many parts (2, 5, 10, 20). A series counts all its parts added up; a single video, its own length. **2+ parts** shows only series, which is what *Only groups* used to do. |

**Sort:** Newest first, Oldest first, By channel, Longest first, and Most parts first (while grouped). While grouped, a series is dated by its newest part, even when a filter hides that part, so a new part brings its series back up the list.

**Channels:** every channel starts ticked. Untick one or two to see everything except them; a channel you subscribe to later is shown. Hover one and click **Only** to see just that channel, and tick **All channels** to see them all again.

### Saved views

A view is a set of filters with a name: the Show and Series switches, Length, Sort and Channels. Set the filters up, then **Save these filters as a view** at the top of All filters. Picking a view sets all of them at once, and it stays lit while the filters on screen are still its own. Change one and it goes dark; its **⋯** menu offers **Update to these filters**, **Rename** and **Delete view**.

A view leaves the search box alone, unless you tick **Include the search** when saving it. To give a view a search later, type it in the search box and pick **Update to these filters and search** from the view's **⋯** menu; updating with the box empty keeps the search the view already has. Star a view to give it its own button in the top row. Views are kept per computer.

## Search

<kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>F</kbd>. Searches titles and channel names, and every word has to match, in any order.

| Type | Finds |
|---|---|
| `minecraft hardcore` | Both words, anywhere, in any order |
| `minecraft -hardcore` | `minecraft`, but not `hardcore` |
| `"[4K]"` | That exact text, brackets and all |
| `(part one\|finale)` | A regular expression (case-insensitive). Anything that is not a valid one is searched as plain text. |
| `dQw4w9WgXcQ` | The video with that YouTube id (the part after `v=` in its link). The whole id, exactly as written. |

## Series

MyTube spots multi-part uploads (`Part 2`, `Pt.3`, `Ep 4`, `Chapter IV`, `(5)`, `6/8`…) and, with **Group siblings** on, shows each series as **one card**, drawn as a small stack the way YouTube draws a playlist. The card tells you how many parts there are and their total runtime, on a panel over the right of its picture that slides away while you point at the picture. Prefer the picture whole? Settings → **Interface** → **Parts panel: Hidden** does the reverse: the panel stays out of the way and slides in while you point at the picture. Click a series card to open it. A series you are partway through is framed in **amber**.

A part **renamed after upload** stays in its series. MyTube remembers every title a video has had and matches on all of them, so a creator retitling a part to something catchier does not split the card, and a later part uploaded under the new name joins it too. MyTube can only remember a title it has seen, so a part it first met under its new name (renamed before you subscribed, say) can still end up on its own.

Many creators now give every part a brand-new title and thumbnail, but still **list the other parts in the description** (`Part 1 https://youtu.be/…`, or a `Parts:` heading over a list of links). MyTube reads those links, and the parts they name join one card **whatever their titles say**. Any layout works, and a part that only names the one before it still joins the whole series. MyTube only links what it is sure of:

- it links only videos of the same channel that are already in your library;
- a link labelled as a plug (“my latest video”, “other series”, “recommended”) does not count;
- a video that two different series both link to joins neither of them, and is left for you to place.

New videos come with their description. MyTube fetches the descriptions of the videos you already have slowly in the background, one every 15 seconds or so, newest first, and backs off whenever YouTube asks it to, so older series join up over the first day or so of running.

When a follow-up shares nothing with the rest, and its description does not link it either, link the parts yourself:

- <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+click cards to select them, then right-click → **Mark N videos as siblings**, or
- drag one card onto another.

The cards can be from **different channels**, for a series that starts on one channel and carries on on another. They become one card naming both channels, and later parts from either channel join it, as does everything you do to the whole series. MyTube never joins two channels by itself.

**Unlink from siblings** in the right-click menu takes a part off its card. A part you linked by hand goes back to wherever its title puts it. A part its description linked stays off for good: MyTube remembers, so no description or title puts it back (you can still mark it by hand), and if it was hidden along with its series it comes back.

Right-click a series card to act on the whole series:

| Action | What it does |
|---|---|
| Download N parts | Downloads every part not on disk yet, watched and hidden ones included, oldest part first |
| Auto-download new parts | Downloads each part that joins the series from now on, as soon as MyTube finds it. Parts already there are left alone (that is **Download N parts**). The card wears a green **Auto** tag; **Stop auto-downloading new parts** turns it off. |
| Hide from feed | Hides every part, and any part that joins the series later. If some parts are downloaded, MyTube asks whether to keep the files. |
| Un-hide series | Brings the series back. A part you bring back, with the whole series or on its own, is never hidden again by it. |

An open series gets a bar of its own under the top row, with its name, how many parts it has and how long they run, and the same **Hide series** (or **Un-hide series**), **Auto-download** (or **Stop auto-download**) and **Download N parts**. Click ✕, press <kbd>Esc</kbd>, or click **Subscriptions** to go back to the feed. Only the sort applies inside a series.

## Downloading

Click **Download** on a card. Five downloads run side by side (Settings → Downloads, 1 to 16), starting in the order you queued them. Cancelling also deletes the partial files. A failed download keeps them, so **Retry** carries on where it stopped. If YouTube has changed the video since and they no longer fit it, MyTube deletes them and starts that download again from the beginning.

Settings → **Downloads → Quality** sets the default for every download:

| Option | Choices |
|---|---|
| Mode | Video, or **Audio only** |
| Resolution | 360p up to 2160p, or **Best** (the default) |
| Codec | Any, AV1 (smallest), VP9, H.264 (plays everywhere) |
| Frame rate | Any, Prefer 60, At most 30 |
| Container | MKV, MP4 |
| Audio format | Original (no conversion), M4A, MP3, Opus |

These are preferences, never requirements: a video that does not have what you asked for downloads at the nearest match instead of failing. For full control there is a raw yt-dlp format field.

Settings → **Downloads → Also in the file**, just below Quality:

| Setting | Default | Notes |
|---|---|---|
| Include subtitles | Off | Every language the uploader provided, built into the file. YouTube's automatic captions are never added, so most videos have none to add. Needs the **MKV** or **MP4** container: in audio-only mode, or when a raw format picks a single stream, the switch is greyed out. |
| Include chapters | On | The chapter markers from the video's description, so your player can skip between them. Works with every container and audio format. |

A subtitle that YouTube will not hand over never stops the download: the video arrives without subtitles instead.

**Download (custom)…** on a card's right-click menu shows the tracks that one video actually has and downloads exactly the one you pick, with subtitles and chapters as set in Settings. Retry repeats that pick.

The **Downloads** tab has a search box of its own (<kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>F</kbd> there). It looks through titles, channels, series names and video ids, with the same rules as the [search](#search) on Subscriptions. A download that is part of a series says so: which series, which part, and how many new parts have come out since that you have not downloaded. Click it to open that series, where **Download N parts** and **Auto-download** are right there.

### After watching

Marking a downloaded video as watched asks whether to delete its file: on Subscriptions the card itself asks (**Keep** or **Delete file**), on Downloads a dialog does. With **Unwatched** on, the card waits for your answer before it leaves the feed. To stop being asked, turn on Settings → **Interface** → **Delete the file when marked watched** (off by default): the file is then deleted straight away and a message says so. The video stays in your feed.

Marking a video unwatched never deletes anything, and **Delete downloaded file** on the right-click menu still asks.

## Your subscriptions

The **Add** dialog lists every channel you follow, each with its picture. Click a channel to open it:

- **Its numbers:** videos, downloaded, watched and hidden, then total runtime, the latest upload, when you subscribed and when MyTube last checked it. Its @handle and subscriber count sit under its name.
- **What you can do:** **Open on YouTube**, **Join members** ([members-only videos](#members-only-videos)), **Auto-download** ([below](#auto-download)) and **Remove**.

**Filter channels** narrows a long list. Click the **Subscriptions** heading to fold the list away; MyTube remembers how you left it. Channel pictures arrive with MyTube's next check after you subscribe (or after updating to this version); until then a channel shows its initials.

## Auto-download

Have MyTube download a channel's new videos as they arrive. In the **Add** dialog, under **Subscriptions**, click the channel to open it, click **Auto-download** and choose:

- **From now on:** each new upload, from this moment.
- **Everything so far as well:** also the videos of that channel already in your feed. **Include watched** and **Include hidden** widen it, and a live count shows how many that is.

Each video is auto-downloaded **once**: delete the file and it does not come back. Turning auto-download off is immediate and deletes nothing.

To follow just one series instead of a whole channel, right-click its card → **Auto-download new parts** ([Series](#series)). It is offered for channels you subscribe to, since those are the ones MyTube checks for new videos. It follows the series the way hiding one does, so a part with a new-style title still counts once it lands on the card; **Unlink from siblings** takes a part out of it. A part that arrives while the series is hidden is never downloaded, not even after you un-hide the series, and a video you add yourself from the **Add** box is left to you. Like channel auto-download it is per computer: it is not synced or exported. The **Auto-downloading** filter shows the series it is on for (with **Unwatched** on, only those with something left to watch).

## Members-only videos

YouTube's feeds never list members-only uploads. MyTube reads them from the channel page instead, for channels where you say you are a member.

1. In the **Add** dialog, under **Subscriptions**, click the channel to open it and click **Join members**. MyTube immediately reads in the channel's members-only videos. A ★ beside the channel's name shows you are a member.
2. Make sure you are [signed in](YouTube-Sign-In) with the account that has the membership. Listing them needs no sign-in, but downloading does.

Ending a membership? Open the channel and click **Member** again. Nothing is removed.

## Tray and window

- **Closing the window keeps MyTube running in the tray**, still checking for new videos. **Quit** is in the tray menu.
- **Left-click** the tray icon to show or hide the window, **right-click** for the menu.
- While the window is hidden, the icon counts the new videos that arrived.

On Linux the tray needs a StatusNotifierItem host: built into KDE, an extension away on GNOME (AppIndicator). Without one, closing the window quits.

## Keyboard and mouse

| Keys | Does |
|---|---|
| <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>F</kbd> | Search (on the Downloads tab, its own search) |
| <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>R</kbd> | Check for new videos now |
| <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+<kbd>N</kbd> | Add a channel or video |
| <kbd>Ctrl</kbd>+scroll | Make the cards bigger or smaller (remembered) |
| <kbd>Ctrl</kbd>/<kbd>⌘</kbd>+click | Select cards to link as a series |
| <kbd>Esc</kbd> | Leave an open series |

## Text size

Settings → **Interface** → **Text size** makes the text bigger or smaller, from 80% to 200%. Only the text changes: icons, thumbnails and spacing stay as they are, so the window keeps its layout while the words get easier to read. Card titles also follow the card size (<kbd>Ctrl</kbd>+scroll), so the two combine. The size is kept per computer, since a laptop and a big monitor rarely want the same one.

## Stats

Settings → **Interface** → **Show stats** adds a summary above your videos. It is off until you turn it on.

- **Above the feed**, your uploads drawn as a wave, oldest on the left. Each bar is a day, a week or longer, whatever lets your whole library fit, and a quiet stretch of half a year or more is cut out and marked with a break. Each bar is red for what you watched, green for what is downloaded and waiting, grey for what is left and hatched for what you hid. Point at a bar to see its numbers. Beside the wave are how many videos and series you have and their total runtime. Under it are the totals for each colour, and a pink badge counts the videos uploaded in the last week. The numbers follow the channels you picked and the search, not the **Show** filters, so hidden videos are always counted.
- **Inside a series**, one band per part in upload order, as wide as the part is long and coloured from its thumbnail. A red line marks the parts you watched and a green line the downloaded ones. The next part to watch is ringed in amber. Underneath, how long you have watched and how much is left.

Like the text size, it is kept per computer and is not part of an export.

## Staying up to date

MyTube checks GitHub for a new release once a day. When there is one, a green **↑** appears beside **Settings** (hover it to read *Update available!*), Settings → **About** is marked with the new version, and the tray menu says so. Each of them, and the one-off notice, opens Settings → **About**, which shows the version you have next to the new one and an **Open release page…** button. MyTube never installs anything itself: download the new release and install it the way you installed this one. Turn the check off in Settings → About.
