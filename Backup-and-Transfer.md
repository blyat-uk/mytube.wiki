Write your whole library to one `.zip`, and read it back on this computer or another. Use it for a backup, to set up a new computer, or to move to one that does not use [Cloud sync](Cloud-Sync).

| | Cloud sync | Backup & transfer |
|---|---|---|
| Keeps computers in step on its own | ✅ | ❌ one-off |
| Subscriptions, watched, hidden, hand-linked series | ✅ | ✅ |
| Earlier titles of renamed videos, which keep a series together | ❌ each computer records its own | ✅ |
| Settings (download folder, quality, player…) | ❌ | ✅ |
| Cached thumbnails | ❌ | ✅ optional |
| Downloaded video files | ❌ | ❌ |
| Works with no network | ❌ | ✅ |

## Export

Settings → **Backup & transfer → Export…** writes `mytube-export-YYYY-MM-DD.zip`. **Include thumbnails** shows how much space they add; leave it off for a much smaller file.

Downloaded videos never go in the archive. If the other computer can see the same files under its own download folder (a shared drive, or a copied folder), MyTube finds them there and they play straight away.

## Import

Settings → **Backup & transfer → Import…**, pick the archive, and choose:

| Choice | What happens |
|---|---|
| **Merge** (default) | Adds what the archive holds to what is here. Nothing here is lost, and importing the same archive twice changes nothing. |
| **Replace** | Makes the ticked channels match the archive exactly, and removes channels the archive does not mention, with their videos. |
| Channel checklist | Untick a channel to skip it. Unticking never deletes anything. |
| Apply settings | Takes the archive's settings. Its download folder is used only if it exists on this computer. |

> [!NOTE]
> Replace only ever removes entries from MyTube's library. **It never deletes a file from your disk.**

## From a terminal

On Linux and macOS, export and import also work with no window at all, for example on a computer you reach over SSH. To carry the library at home over to a laptop:

```sh
ssh -t home mytube export                    # writes ~/mytube-export-YYYY-MM-DD.zip on home
scp 'home:mytube-export-*.zip' .
mytube import mytube-export-2026-10-02.zip   # or Settings → Backup & transfer → Import…
```

`mytube import` shows what the archive holds, then asks: Merge or Replace, which channels, whether to apply its settings, and finally to confirm. <kbd>Esc</kbd> at any question cancels before anything is written.

| Command | Flags |
|---|---|
| `mytube export [PATH]` | `--thumbs` / `--no-thumbs`, `-y` to overwrite without asking |
| `mytube import FILE` | `--merge` / `--replace`, `--settings` / `--no-settings`, `-y` to skip the confirmation |

With no terminal attached (a cron job, or `ssh home mytube export` without `-t`) nothing is asked: thumbnails are included, every channel is merged and the settings are applied. `--replace` then needs `--yes` as well. `mytube export --help` and `mytube import --help` have the details.

**Where the command is:**

| Installed from | Run |
|---|---|
| `.deb` / `.rpm` | `mytube` |
| AppImage | the file itself: `./mytube-v5.1.0-linux-x86_64.AppImage export` |
| macOS `.dmg` | `/Applications/mytube.app/Contents/MacOS/mytube` |
| Windows | Not available. Use Settings → Backup & transfer. |

Both are safe to run while MyTube is open on the same computer. Its window shows a terminal import after its next check for new videos.
