![RillTV](docs/images/RillTV-Splash.png)

Watch Twitch, Kick and YouTube all in one client on Windows 10 or 11 x64.

Dock Moltorino chat beside a stream.

Combine up to four players in a tab.

Keep a player above other windows with Picture-in-Picture.


![RillTV with Moltorino docked on the left](docs/images/chat.png) 


## New tab shortcuts

Drag Twitch, YouTube and Kick to reorder the platform row. Drag saved pages within their own section. RillTV remembers both orders. Press Escape to cancel a drag.

## Layouts

These examples use fictional chat tabs and illustrated streams. Controls may differ.

![Two equal players](docs/images/split.png)
![One main player and two stacked players](docs/images/triple.png)
![Layout picker](docs/images/layouts.png)

[Download RillTV for Windows](https://github.com/RillTV/RillTV-Downloads/releases/latest) · [Beta archive](https://github.com/RillTV/RillTV-Downloads/blob/main/docs/Beta-archive.md)

## Install on Windows 10 or 11 x64

RillTV 1.0 supports Windows 11 and Windows 10 version 1703 (build 15063) or later on x64. Run `winver` to check your build.

1. Download **RillTV-Setup-x64.exe** from the newest release. Windows may warn that the publisher is unknown because these builds are unsigned.
2. Choose where to install the app and where to keep your data. The defaults are `%LOCALAPPDATA%\Programs\RillTV` and `%LOCALAPPDATA%\RillTV`. Desktop and Start menu shortcuts are optional.
3. On the last screen, choose which download pages to open. RillTV requires [Microsoft Edge WebView2 Evergreen](https://developer.microsoft.com/microsoft-edge/webview2/). [Moltorino](https://moltorino.com/) is optional for chat. Setup opens the selected pages in your browser and provides a guide with your folder paths.

## Manual Install Guide
For manual installation, extract the entire **Windows-x64.zip** into its own folder. Keep **RillTV.exe** and **RillTV.Update.exe** together. You can replace startup.wav with your own sound.

## Set up Moltorino chat

1. Install [Moltorino](https://moltorino.com/download), then close Moltorino and RillTV.
2. Paste `%LOCALAPPDATA%\MoltoBenne.Moltorino7\current` into File Explorer. The default folder is `C:\Users\YOURUSER\AppData\Local\MoltoBenne.Moltorino7\current`, where `YOURUSER` stands for your Windows profile folder name.
3. Open the folder containing `RillTV.exe` in a second window. Setup creates a **Moltorino** folder there. For a ZIP install or an older build, create it if missing.
4. Copy everything **inside** `current` into **Moltorino**. Leave the originals in place. Check that `Moltorino\Moltorino7.exe` exists directly under your RillTV installation, then launch RillTV.

## Required downloads

| Component | Download |
| --- | --- |
| RillTV on Windows 10 or 11 x64 | [Newest Version](https://github.com/RillTV/RillTV-Downloads/releases/latest) |
| WebView2 Evergreen Runtime | [Microsoft download](https://developer.microsoft.com/microsoft-edge/webview2/#download) if missing |
| Moltorino for Integrated Chat (Without this you will not be able to chat or see chat. Moltorino is currently the only supported client for chat as it had the features required.) | [Moltorino Official Download](https://moltorino.com/download) |

## Windows and playback

Press **Ctrl+N** for a new window. Drag a tab away from the strip to open it in a separate window. Drop it onto another window’s tab strip to move it back. Right-click a tab to choose a destination. Split groups move together.

Moltorino stays in its current window. Click **Dock** in a different window to move chat there. If you close the window holding chat, Moltorino detaches while other windows remain open.

Open YouTube from a new tab or paste a video link. Videos and replays use the video title in the tab. Live streams use the channel name.

When session restore is enabled, RillTV restores the tabs from the last window closed. Close other RillTV windows before installing an update.

## Updates

Setup checks GitHub for the newest compatible Windows package. RillTV checks this public release feed on startup. The 1.0 updater prioritizes stable releases. You can also check in Settings. When an update is available, choose **Install and restart** to update the application in place. The updater verifies the ZIP against the SHA-256 digest from GitHub and preserves your data folder and startup sound.

## Verify a download

Run `Get-FileHash .\RillTV-Setup-x64.exe -Algorithm SHA256` in PowerShell in your download folder. Compare the result with the corresponding line in **SHA256SUMS.txt** on the release page. For a ZIP, substitute its filename.

## Credits

- **Stream playback** — [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) by Microsoft provides the browser engine for Twitch, Kick and YouTube.
- **Integrated chat** — RillTV docks [Moltorino](https://github.com/EEVA-inc/Moltorino), a separately installed chat client by EEVA based on [Chatterino](https://github.com/Chatterino/chatterino2).
- **Windows installer** — [Inno Setup](https://jrsoftware.org/isinfo.php) by Jordan Russell and Martijn Laan powers the installer and uninstaller.
- **Rust libraries** — RillTV uses [windows-rs](https://github.com/microsoft/windows-rs), [webview2-rs](https://github.com/wravery/webview2-rs), [Serde JSON](https://github.com/serde-rs/json) and [RustCrypto’s SHA-2 library](https://github.com/RustCrypto/hashes/tree/master/sha2).

For individual copyright and license notices, see `THIRD-PARTY.txt`, `NOTICES.txt` and the `licenses` folder in the [Windows ZIP](https://github.com/RillTV/RillTV-Downloads/releases/latest).

This repository hosts downloads and documentation. GitHub's automatic source archives contain the download repository documentation only. RillTV is an independent project. Third-party names and assets belong to their respective owners.
