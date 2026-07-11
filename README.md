# Pixel Downloader — Releases

Release artifacts and auto-update feed for **Pixel Downloader**, a fast, resumable download
manager for macOS.

## Download

Grab the latest `.dmg` from the [Releases page](https://github.com/pixellabs-dev/pixel-downloader-releases/releases/latest),
open it, and drag Pixel Downloader to Applications.

## First launch on macOS

Pixel Downloader is not notarized with Apple, so macOS will block the first launch. To open it:

1. Launch the app once (macOS shows a warning and refuses).
2. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.

Or, from a terminal:

```sh
xattr -cr "/Applications/Pixel Downloader.app"
```

This is only needed once — the app keeps itself up to date automatically after that.
