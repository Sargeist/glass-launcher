# Glass Launcher

A clean, ad-free home screen for Android TV and Google TV, in a soft "liquid glass" style inspired by tvOS. No Google ads, no sponsored rows, no recommendations — just your apps, your inputs and the settings you actually use. Anything you don't need can be hidden.

Built for and tested on the **TCL 43P7L** (Google TV). Works on Android 8.0 and newer.

![Home screen](screenshots/home.jpg)

## Download

Latest version: **[GlassLauncher.apk](https://github.com/Sargeist/glass-launcher/raw/main/GlassLauncher.apk)**

> The interface is currently in Russian.

## Screenshots

| | |
|:---:|:---:|
| ![Home with inputs row](screenshots/home-inputs.jpg) | ![All apps](screenshots/apps.jpg) |
| **Home** — last app or input, apps and HDMI sources | **Apps** — every installed app, hidden ones included |
| ![Control center](screenshots/control-center.jpg) | ![Settings](screenshots/settings.jpg) |
| **Control center** — picture, sound, game mode, sleep timer, Wi-Fi | **Settings** — TV settings in one place, update check |
| ![Wallpapers](screenshots/wallpapers.jpg) | |
| **Wallpapers & screensaver** — six built-in themes | |

## Features

- **Everything the stock launcher does**, with its own look: apps with their official banners, HDMI and tuner inputs with HDMI-CEC device names, "continue watching", voice search, screen casting, TV settings.
- **No ads or recommendations.** The home screen shows only what you put there.
- **Hide or reorder anything** — apps, inputs, whole rows, control-center tiles. Press the pencil button (edit mode) or hold OK on a tile.
- **Control center** with quick toggles: picture and sound modes, game mode, audio output, sleep timer, Wi-Fi, screensaver, restart.
- **"Going to sleep" mode** — dims the screen in three steps, darker than the TV's own minimum brightness.
- **Glass Cast** — fast phone-to-TV screen mirroring (see below).
- **Wallpapers and screensaver** — six hand-drawn themes, each with its own colour palette, rendered smoothly with no banding.
- **Fast.** Fully native Android UI, smooth on a budget TV; glow and shadows only on the focused item.
- **Automatic updates** straight from this repository.

## Install (no USB stick needed)

1. On the TV, install **Downloader** (by AFTVnews) from Google Play.
2. Open *Settings → System → About* and click *Android TV OS build* 7 times to enable developer mode.
3. In *Settings → Apps → Security & restrictions → Unknown sources*, allow Downloader to install apps.
4. In Downloader, enter `github.com/Sargeist/glass-launcher/raw/main/GlassLauncher.apk` and install it.

You can also send the APK from your phone with the **Send Files to TV** app.

## Make it your home screen

On first launch Glass offers to become the home screen and walks you through it step by step: it opens the right settings pages, tells you what to press and comes back on its own. To run the wizard again: *Settings → Home screen → "Make Glass the home screen"*.

Glass disables the stock Google TV launcher and its fallback setup screen. Nothing is uninstalled — *"Restore the stock Google TV screen"* in the same menu turns everything back on.

## Glass Cast — phone screen mirroring

A custom low-latency alternative to standard casting: about 0.1 s delay, 60 fps, sound through the TV.

1. On the TV, open *Screen casting* and scan the QR code with your phone camera — the TV serves the app itself. Or download **[GlassCast.apk](https://github.com/Sargeist/glass-launcher/raw/main/GlassCast.apk)**.
2. In Glass Cast, pick your TV and tap *Cast*.
3. The first time, approve the phone on the TV with the remote. *Back* on the remote stops casting.

Requires Android 8.0+ on the phone (audio from Android 10+), with the phone and TV on the same network.

## Updates

The launcher checks this repository for new versions on its own and installs them automatically. Your settings are kept. You can also check manually in *Settings → About*.

## For the maintainer: publishing an update

1. Bump `versionCode`/`versionName` in `build.gradle` and `Launcher.VERSION`, build and sign with the same release key.
2. Replace `GlassLauncher.apk` and bump `version` in `version.json`.
