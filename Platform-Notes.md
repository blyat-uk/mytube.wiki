What is different on each system, mostly on the first open.

## Windows

- **SmartScreen:** the installer is not code-signed, so SmartScreen may ask you to confirm: **More info → Run anyway**.
- **Installs for you only.** The setup needs no admin rights.
- **Sign-in:** yt-dlp cannot read Chrome, Edge or other Chromium browsers on Windows. Use Firefox, or a cookies file. See [YouTube sign-in](YouTube-Sign-In#browser-limits).
- **No terminal export/import.** Use Settings → Backup & transfer.

## macOS

- **First open:** the app is not notarized. After copying it to Applications, open it with right-click → **Open**, or allow it under System Settings → Privacy & Security, or run:

  ```sh
  xattr -dr com.apple.quarantine /Applications/mytube.app
  ```

- **Keychain:** Chrome and other Chromium browsers ask for Keychain access when MyTube uses their sign-in.

### macOS 27 and browser cookies

macOS 27 keeps every other app out of the data of Firefox, Chrome, Brave and Edge, so Settings lists them as "no access" (Safari's cookies have always needed the same). MyTube can read them with Full Disk Access, but macOS does not put MyTube in that list on its own:

1. Open System Settings → **Privacy & Security → Full Disk Access**. Settings → YouTube sign-in has a button that opens it.
2. Click **+** and choose **MyTube** in Applications.
3. Restart MyTube.

> [!IMPORTANT]
> MyTube is ad-hoc signed, so macOS ties Full Disk Access to one exact build. **After every update, remove MyTube from the list and add it again.**

The per-browser switches macOS shows for MyTube under **Files & Folders** are a different permission that lasts only until MyTube quits. A cookies file needs none of this.

## Linux

- **Packages:** the `.deb` and `.rpm` pull in WebKitGTK 4.1 themselves.
- **AppImage:** if it does not start, install your distribution's FUSE 2 package (`libfuse2` / `fuse2`) or run it with `--appimage-extract-and-run`.
- **Tray icon:** needs a StatusNotifierItem host. KDE has one built in; GNOME needs the **AppIndicator** extension. Without one, closing the window quits MyTube.
