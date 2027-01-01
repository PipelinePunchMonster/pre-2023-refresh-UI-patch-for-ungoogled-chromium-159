# ungoogled-chromium with the classic (pre-2023) UI

[ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium) for Windows, with the look Chrome had before the 2023 "Chrome Refresh" redesign.

**Based on:** Chromium 159.0.8154.112 · **Platform:** Windows x64 · [**Download**](../../releases)

## What's restored

- **Tabs and toolbar:** classic tab shape, sizes, colors and toolbar icons
- **Address bar:** classic spacing, icons, hover highlights and placeholder text
- **Suggestions dropdown:** restyled to match the pre-refresh layout
- **Menus:** compact square menus without icons, and classic toggle switches
- **Popups:** downloads, site information and extensions
- **Pages:** History and Downloads

The reference is Chrome 124 with the refresh flags turned off. It is a close match, not a pixel-perfect copy, and some screens still have the newer design.

## Other changes

- Skia Graphite is off by default. You can turn it on at `chrome://flags/#skia-graphite`.
- A new flag, `chrome://flags/#hide-pwa-install-icon`, hides the "install app" icon in the address bar.

## Before you install

- **Unofficial build.** This project is not affiliated with Google or the ungoogled-chromium team. Please report problems here, not to them.
- **No automatic updates.** Security fixes arrive only when a new release is published here, which may be well after Chromium's own. Check for new releases often.
- **Unsigned.** Windows SmartScreen may warn you when you run it.
- **Shared profile.** It uses the same profile as a regular ungoogled-chromium or Chromium install, and the installer may replace that install. Back up your profile first.

To try it without touching your existing profile, use the `.zip` version and start it from its folder with:

```
chrome.exe --user-data-dir="%LOCALAPPDATA%\ClassicUI-Profile"
```

## Building from source

The changes are in [`patches/classic-ui`](patches/classic-ui), applied in the order listed in [`patches/series`](patches/series) on top of ungoogled-chromium. Set up the build tools as described in [ungoogled-chromium-windows](https://github.com/ungoogled-software/ungoogled-chromium-windows#building), then run:

```
git clone --recurse-submodules https://github.com/PipelinePunchMonster/pre-2023-refresh-UI-patch-for-ungoogled-chromium-159.git
cd pre-2023-refresh-UI-patch-for-ungoogled-chromium-159
python3 build.py
python3 package.py
```

## Credits and license

Built on [ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium) and [ungoogled-chromium-windows](https://github.com/ungoogled-software/ungoogled-chromium-windows). See [LICENSE](LICENSE).
