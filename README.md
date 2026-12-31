![RillTV](docs/images/RillTV-Splash.png)

Watch Twitch, Kick and YouTube all in one client on Windows 11 x64.

Dock Moltorino chat beside a stream.

combine up to four players in a tab.

PiP a player above another window.


![RillTV with Moltorino docked on the left](docs/images/chat.png) 


## Layouts

These examples use fictional chat tabs and illustrated streams. Controls may differ.

![Two equal players](docs/images/split.png)
![One main player and two stacked players](docs/images/triple.png)
![Layout picker](docs/images/layouts.png)

[Download RillTV for Windows](https://github.com/RillTV/RillTV-Downloads/releases)

## Install on Windows 11 x64

1. Download **RillTV-Setup-x64.exe** from the newest release. Windows may warn that the publisher is unknown because these builds are unsigned.
2. Choose where to install the app and where to keep your data. The defaults are `%LOCALAPPDATA%\Programs\RillTV` and `%LOCALAPPDATA%\RillTV`. Desktop and Start menu shortcuts are optional.
3. On the last screen, choose which download pages to open. RillTV requires [Microsoft Edge WebView2 Evergreen](https://developer.microsoft.com/microsoft-edge/webview2/). [Moltorino](https://moltorino.com/) is optional for chat. Setup opens the selected pages in your browser and provides a guide with your folder paths. For chat, keep Moltorino7.exe and its companion files together in the Moltorino subfolder of your RillTV installation.

## Manual Install Guide
For manual installation, extract the entire **Windows-x64.zip** into its own folder. Keep **RillTV.exe** and **RillTV.Update.exe** together. You can replace startup.wav with your own sound.

After installing Moltorino, Create a new folder in the same folder you extracted **RillTV.exe** Named **Moltorino** move the all files from **C:\Users\YourUser\AppData\Local\MoltoBenne.Moltorino7\current** (or wherever you installed it to) to the newly created **Moltorino** folder in your RillTV install folder .

## Required downloads

| Component | Download |
| --- | --- |
| RillTV on Windows 11 x64 | [Newest Version](https://github.com/RillTV/RillTV-Downloads/releases) |
| WebView2 Evergreen Runtime | [Microsoft download](https://developer.microsoft.com/microsoft-edge/webview2/#download) if missing |
| Moltorino for Integrated Chat (Without this you will not be able to chat or see chat. Moltorino is currently the only supported client for chat as it had the features required.) | [Moltorino Official Download](https://moltorino.com/download) |

## Updates

Setup checks GitHub for the newest compatible Windows package. RillTV checks this public release feed on startup, including pre-releases. You can also check in Settings. When an update is available, choose **Install and restart** to update the application in place. The updater verifies the ZIP against the SHA-256 digest from GitHub and preserves your data folder and startup sound.

## Verify a download

Run `Get-FileHash .\RillTV-Setup-x64.exe -Algorithm SHA256` in PowerShell in your download folder. Compare the result with the corresponding line in **SHA256SUMS.txt** on the release page. For a ZIP, substitute its filename.

## Credits

Thanks to the people behind the projects that make RillTV possible.

- **Stream playback** — [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) provides the browser engine for Twitch, Kick and YouTube. RillTV includes Microsoft’s loader and uses the separately installed Evergreen Runtime.
- **Integrated chat** — [Moltorino](https://github.com/EEVA-inc/Moltorino) by EEVA and contributors builds on [Chatterino](https://github.com/Chatterino/chatterino2). RillTV docks the separately installed chat client. Thanks also to the [Chatterino browser integration](https://github.com/Chatterino/chatterino-browser-ext) contributors and the Rill contributors behind Rill Tab Sync.
- **Windows installer** — [Inno Setup](https://jrsoftware.org/isinfo.php) by Jordan Russell and Martijn Laan powers the setup wizard and uninstaller.
- **Rust libraries** — Thanks to the maintainers of [windows-rs](https://github.com/microsoft/windows-rs), [webview2-rs](https://github.com/wravery/webview2-rs), [Serde JSON](https://github.com/serde-rs/json) and [RustCrypto](https://github.com/RustCrypto/hashes).
- **Optional extensions** — [AdGuard Browser Extension](https://github.com/AdguardTeam/AdguardBrowserExtension) and [AdGuard Extra](https://github.com/AdguardTeam/AdGuardExtra) are projects of Adguard Software Limited and contributors. Both are available separately.

For individual copyright and license notices, see `THIRD-PARTY.txt`, `NOTICES.txt` and the `licenses` folder in the [Windows ZIP](https://github.com/RillTV/RillTV-Downloads/releases/latest).

This repository hosts downloads and documentation. GitHub's automatic source archives contain the download repository documentation only. RillTV is an independent project. Third-party names and assets belong to their respective owners.
