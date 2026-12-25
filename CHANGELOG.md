# Changelog

## 1.2.2 (2026-12-25)

**New**

- **Import passwords** from a CSV file exported by another browser or a password manager: **Settings → General → Import passwords**. They are stored encrypted in Madify's own profile and filled in on the matching sites. (#39)
- **Ask where to save each file.** An optional setting to choose the folder and name before a download starts. (#46)
- **Hardware acceleration can be turned off**, for videos that blur or sites that look broken. (#48)
- **Zoom is remembered for each site.** (#38)
- **Darken websites.** An optional setting that turns sites without a dark mode dark while Madify is dark. (#38)
- **Interface size** from 90% to 150%, and **single-color menu icons**. (#30)
- **12 more languages for page translation**: Portuguese, Italian, Dutch, Polish, Russian, Ukrainian, Turkish, Persian, Hindi, Thai, Malay, and Filipino. (#50)

**Fixed**

- Menus now fit the screen. With 150% scaling or on a small screen, **Settings** and **Exit** could end up below the edge. (#53)
- Minimizing the window with `Win+D` while the menu is open no longer leaves an empty menu that takes every click. (#52)
- The extra toolbar buttons stay visible in a half-screen window, as long as they fit. (#41)
- Google sign-in is not available in the public builds. Madify now says so, instead of asking for a missing `google.json` file. (#49)

## 1.2.1 (2026-12-25)

**New**

- **Refined look.** Softer type, a volcano ribbon on every page, and grouped rows in Settings. Same Madify, a little cleaner.
- **Right-to-left layout.** In Arabic the whole window is now mirrored, not only the text. (#30)
- **Vietnamese** (Tiếng Việt), contributed by [@PhamTriHien](https://github.com/PhamTriHien).
- **Download media.** When a page has a direct video or audio file, or an HLS stream, a button in the address bar can save it. It is not available on YouTube, for DRM-protected media, or for live streams. Contributed by [@PhamTriHien](https://github.com/PhamTriHien).
- **Stop autoplay.** An optional setting that makes video and sound wait until you click the page. (#40)
- **Bookmarks**: rename them, show only icons on the bar, and drag bookmarks and folders into order. (#37, #38, #41)
- **Drag a whole tab group** to a new place. (#33)
- **Choose the download folder.** (#38, #46)
- **Search the web for selected text**, and **open a link in a background tab**, from the right-click menu. (#36, #38)
- **`Ctrl+Enter`** in the address bar completes a name with `www.` and `.com`. (#36)
- **Reading mode icon** in the address bar on pages that support it. (#36)
- **Import from Firefox**, LibreWolf, and Waterfox.
- **Copy link** button for the toolbar. Clicking the History, Bookmarks, or Downloads button again closes its page. (#30)

**Fixed**

- **Bookmark import** now finds the bookmarks Chrome keeps for a signed-in Google account. Before, they were skipped, so the import could come back empty.
- Extensions that replace the new tab page now work. (#34)
- `Ctrl+Backspace` deletes a word instead of typing a box character. (#35)
- Tabs reach the top edge of the screen, so you can move the mouse all the way up and click. (#43)

**Microsoft Defender**

- Microsoft reviewed the 1.2.1 installer and decided it is **not malware**. The false `Trojan:Win32/Wacatac.B!ml` detection has been removed. (#45)
- The release files are now built in public by GitHub Actions, with a build attestation that anyone can check. (#45)
- The uninstaller no longer starts a hidden command prompt, and `Madify.exe` is stored in the installer in a way scanners can inspect.
- `Madify-Portable.zip` now also contains the source code of this version.

## 1.2.0 (2026-12-23)

**New**

- **Madify Portable.** Unzip `Madify-Portable.zip` and run `Madify.exe`. Everything stays in the `data` folder next to it. (#11)
- **AMOLED color mode**: pure black for OLED screens, with any of the 12 themes. (#14)
- **Compact layout** with a shorter tab bar and toolbar. (#14)
- **Customize the toolbar.** Right-click it to choose which buttons it shows, including History, Bookmarks, and Downloads. (#14, #30)
- **Customize the start page.** Right-click it to show or hide the clock, greeting and date, bookmarks, and bottom buttons. There is also a 12-hour clock. (#30)
- **Sites that never sleep.** Right-click a tab, or manage the list in **Settings → Performance**. Useful for music, chat, and long-running pages. (#32)
- **Paste and go** in the address bar menu, or with `Ctrl+Shift+V`. (#29)
- **Load an extension from a folder**, and reload it after you change its code. (#14)

**Fixed**

- Downloads of `.exe` files no longer look unfinished at 100%, and closing Madify no longer loses the finished file. (#28)
- Extensions that ask for site access while running, such as Cookie-Editor, no longer hang. Madify asks for that access when you install them. If you already have such an extension, remove it and install it again. (#31)
- The right-click menu in text boxes now follows Madify's theme instead of always being white. (#30)
- Clearer labels for turning an extension on and off.

**Coming soon: Madify Engine**

We are exploring a move from Microsoft WebView2 to our own web engine, **Madify Engine**, in a future update. It is still early and there is no release date yet.

## 1.1.3 (2026-12-23)

**New**

- **Translate page.** Translate the page you are on, right in place, with the button in the address bar or `Alt+T`. Ten target languages. Quick translate for selected text is optional and off by default. The page text is sent to Google Translate only when you use it. Contributed by [@PhamTriHien](https://github.com/PhamTriHien). (#24)
- **Bookmark folders.** Create, rename, and delete folders, and move bookmarks between them. (#22)
- **Bookmark and history import.** Import bookmarks from an HTML file, or bookmarks and history from Chrome and other Chromium browsers on the same computer. Bookmarks can also be exported to HTML. (#12)
- **Profiles**, each with its own tabs, bookmarks, history, and website sign-ins. (#18)
- **Compact vertical tabs** that show only icons and expand when you hover over them. (#25)
- **Bookmarks bar only on new tab**, and an arrow for the bookmarks that do not fit. (#27)
- **Reduce SSD writes**: keep the web cache in memory instead of on disk. (#21)
- **Arabic** (العربية), written right to left. (#20)
- **Load an extension from a `.crx` file.** (#16)
- Cleaner frameless window, sharper website logos in bookmarks, and developer tools that match your theme.

**Faster and lighter**

- YouTube uses less memory: about 20% less in our test with a 720p video.
- Going back and forward shows recent pages instantly instead of loading them again.

**Fixed**

- Extensions that failed to download, or installed but did not work, now work. The Chrome Web Store's own "Add to Chrome" button opens Madify's install dialog, with help from [@PhamTriHien](https://github.com/PhamTriHien). (#16)
- Userscripts in extensions such as Tampermonkey now run. (#19)
- Downloads no longer stay at 100% after the file is complete. (#23)
- `Ctrl+A` selects the whole address in the address bar. (#15)
- The back button on the mouse goes to the start page when a tab has no earlier page. (#26)

## 1.1.2 (2026-12-22)

- New app icon: the Madify flame mark, now fully transparent with no background tile.
- Submitted to the Windows Package Manager (winget) so Madify can be installed with `winget install`.

## 1.1.1 (2026-12-22)

- **Much stronger ad blocking.** YouTube video ads (pre-roll and mid-roll) are now removed before the player reaches them, not just skipped. A long-standing bug stopped the ad script from running at all; it is fixed.
- Ad units are now hidden across every site, Brave-style, and the ad and tracker blocklist roughly doubled to cover many more networks.
- On Spotify, banner ads and trackers are blocked. (Free-tier audio ads are streamed by Spotify itself and can't be removed on the web without breaking playback.)

## 1.1.0 (2026-12-22)

- **Open source.** The full source code is now public at [madriztra/Madify-Source](https://github.com/madriztra/Madify-Source) under the MIT license.
- **Extensions** from the Chrome Web Store: install them, pin their icons to the toolbar, and manage each one from a right-click menu.
- **Tab groups** with names, colors, and collapse, plus **pinned tabs**, in both the top and vertical tab bars.
- **Reader mode** for a clean, distraction-free page.
- **Vertical tabs**, **picture-in-picture**, **set Madify as the default browser**, and **bookmark import** from Chrome, Edge, Brave, Vivaldi, or Opera.
- Ad and tracker blocking now also hides YouTube and Spotify ads; five search engines to choose from.
- Favicons are remembered, bookmarks can be added by hand, and the app icon is now transparent.

## 1.0.1 (2026-12-21)

- The installer can run without a window: `Madify-Setup.exe --silent`
- Silent uninstall for package managers; bookmarks and history are kept
- The installer never replaces a newer version when it runs silently

## 1.0.0 (2026-12-21)

First release.

- Living Crater home page, Ember tabs, fire meter, and memory limit
- 12 themes, 6 wallpapers, dark mode, and a soft light mode
- Downloads with real speed, time left, pause, and resume
- Encrypted DNS with 6 providers or your own server
- Ad and tracker blocking for common third-party networks
- English, Indonesia, Español, and 中文
- Installer that finds and updates an existing copy, and an uninstaller that keeps your data unless you choose otherwise
