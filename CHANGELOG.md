# Changelog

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
