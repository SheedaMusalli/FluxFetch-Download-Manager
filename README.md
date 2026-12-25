<div align="center">

<img src="src/renderer/src/assets/fluxfetch-mark.svg" width="88" alt="FluxFetch logo" />

# FluxFetch

**A Windows app for downloads, torrents, and browser integration.**

Concurrent downloads · Built-in torrents · Net Merge · OmniLink · Browser integration

[![Latest release](https://img.shields.io/github/v/release/SheedaMusalli/FluxFetch-Download-Manager?label=latest%20release)](https://github.com/SheedaMusalli/FluxFetch-Download-Manager/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-9e8cff)](#install-fluxfetch)
[![License](https://img.shields.io/badge/license-MIT-56d9c0)](LICENSE)

[Download FluxFetch 3.0.3](https://github.com/SheedaMusalli/FluxFetch-Download-Manager/releases/latest) · [Browser setup](docs/BROWSER-SETUP.md) · [What's new in v3.0.3](docs/release-notes-3.0.3.md) · [Report an issue](https://github.com/SheedaMusalli/FluxFetch-Download-Manager/issues)

</div>

FluxFetch is a Windows app for managing downloads and torrents. It can run several direct downloads at once, split supported files across connections, and resume transfers after a restart. It also includes Net Merge, OmniLink, archive tools, and browser extensions for Chrome, Edge, and Firefox.

## Main features

The Downloads Library shows every active transfer alongside completed history. Direct downloads run at the same time, with their own progress, speed, pause/resume controls, and recovery after restart. You can queue URL batches, schedule them, and avoid adding links that are already waiting. Library filters and sorting survive a restart; bulk selection can copy names, URLs, or paths, and visible results can be exported to CSV. On Windows, you can also start FluxFetch at sign-in minimized to the system tray. Press **Ctrl+F** to search, **Ctrl+N** to add a URL, or **Ctrl+Shift+Q** to open the queue. Press **Esc** to clear a search.

FluxFetch handles magnet links and `.torrent` files without a separate torrent client or Python installation. The torrent panel shows files, peers, trackers, and transfer limits; the library keeps each torrent visible while it downloads or seeds.

The browser extensions can capture supported downloads, send links from the context menu, find direct media, and open the YouTube format picker for supported public videos. Install Firefox from [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/fluxfetch-integration-module/); Chrome and Edge packages are in the GitHub release.

The archive manager uses [HatchZip](https://github.com/xevrion/hatchzip) to browse, test, and extract ZIP and RAR files, including encrypted archives. Full archive extractions run in place to free archive space as files unpack, avoiding double disk space usage on large games. Network tools include speed tests, bandwidth limits, proxies, and per-site authentication. Optional remote access is off until you enable it.

## OmniLink for Steam

Click **Run OmniLink** beside **Speed test**, approve the Windows administrator prompt, then choose adapters from OmniLink's tray menu.

**Independent Internet connections are the key.** A desktop could use:

| PC adapter            | Connection                                                                                                |
| --------------------- | --------------------------------------------------------------------------------------------------------- |
| Ethernet              | Router A's Internet line                                                                                  |
| Wi-Fi                 | Router B's separate Internet line                                                                         |
| Android USB tethering | Router C's separate Internet line through the phone's Wi-Fi, if the phone supports sharing Wi-Fi over USB |

Eligible Steam transfers can use capacity from all three lines. If the routers share one upstream connection, they still share its capacity.

The tray overlay shows whether Steam is running and whether it is transferring data. It reports zero speed when it sees no Steam download. Expand it to view connection counts, adapter traffic, IP addresses, gateways, and link rates. It detects newly connected adapters and address changes while running.

Speed depends on Steam's servers, connection behavior, routing, available bandwidth, and compatible drivers. OmniLink may improve throughput, but it cannot guarantee a faster download. Its reading may differ from Steam's because the two apps measure traffic over different intervals.

## Net Merge

Open **Net Merge** in the Downloads Library to check adapters and budgets, set speed limits, or start and stop the engine. It routes eligible traffic over available interfaces; it cannot guarantee a speed increase. To add Internet capacity, connect adapters to separate Internet lines. Adapters on the same router share one line. FluxFetch uses the user-mode engine and does not ship the experimental custom Windows driver.

## Install FluxFetch

1. Open [Latest release](https://github.com/SheedaMusalli/FluxFetch-Download-Manager/releases/latest) and expand **Assets**.
2. Download **`fluxfetch-3.0.2-setup.exe`**. GitHub's **Source code** ZIP is for developers, not installation.
3. Run setup on **Windows 10/11 x64**, review the license, choose the available installation options and destination, then review and install.
4. Existing users can choose **Update** to preserve settings/history, or **Fresh install** to reset this Windows account's settings, credentials and history while retaining downloaded files. Setup automatically closes the running app; finish important work first.
5. Open **Settings** in FluxFetch and select your default download folder.
6. Install the browser extension below if you want webpage capture. **Add URL**, clipboard prompts and **Torrents** also work without an extension.

The installer includes the local browser helper and lets you choose whether to install OmniLink and Net Merge. Install the browser extension separately in each browser. FluxFetch is not listed in the Chrome or Edge stores, and the Windows installer is not Authenticode-signed. Release checksums are in `SHA256SUMS.txt`.

### Chromium: Chrome, Edge, Brave, Vivaldi, Opera and Opera GX

Use FluxFetch-Chrome.zip for Chrome and other Chromium browsers. Microsoft Edge has a separately named FluxFetch-Edge.zip package with the same Chromium extension code.

1. Download the matching ZIP from the same release: FluxFetch-Edge.zip for Edge, or FluxFetch-Chrome.zip for Chrome and other Chromium browsers. Extract it to a permanent folder, such as Documents\FluxFetch Extension.
2. Open your browser's extension page:

   | Browser                 | Page                                          |
   | ----------------------- | --------------------------------------------- |
   | Chrome                  | `chrome://extensions`                         |
   | Edge                    | `edge://extensions`                           |
   | Brave                   | `brave://extensions`                          |
   | Vivaldi                 | `vivaldi://extensions`                        |
   | Opera / Opera GX        | `opera://extensions`                          |
   | Other Chromium browsers | Browser menu → Extensions → Manage extensions |

3. Enable **Developer mode**, click **Load unpacked**, and select the folder directly containing **`manifest.json`**. Do not select the ZIP or its parent folder.
4. Pin **FluxFetch Download Manager**, open its popup and confirm **Connected**. Restart the browser after desktop installation if necessary.
5. Refresh open webpages. Download a supported file normally or right-click a direct link and choose **Download with FluxFetch**. The app asks before accepting it.

Keep the extracted folder in place. Other Chromium browsers need compatible Manifest V3 and Native Messaging support; loading alone does not confirm desktop connectivity. Setup registers Chrome/Edge host locations, which compatible forks may also use. These steps do not imply every browser fork has been tested.

The optional `FluxFetch-Chrome.crx` is a CRX3 package, **not a Chrome Web Store listing**. Use the ZIP steps where off-store CRX installation is restricted. See the [full browser guide](docs/BROWSER-SETUP.md) for updates and connection troubleshooting.

### Firefox

Install [FluxFetch from Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/fluxfetch-integration-module/), then open its popup and check that it says **Connected**. The FluxFetch Windows app must be installed. Firefox handles extension updates. The release's Firefox source bundle is for reviewers and developers, not for installation.

## Using torrents

1. Click **Torrents**, paste a magnet/direct `.torrent` URL or choose **Open .torrent**, then confirm the destination.
2. FluxFetch creates the content folder when metadata arrives. **Saving to** shows the actual content path; **Open download folder** takes you there. Files are written as data arrives.
3. Expand **Torrent details** for Overview, Files, Trackers and Peers. **Recheck files** verifies existing data on disk so downloads can resume after a fresh install, and **Find peers** requests fresh tracker/DHT discovery.
4. Track each torrent in the Downloads Library and the torrent-only footer, or use the tray tooltip without keeping the torrent dialog open. Torrent state is checkpointed with backups so transfers stay intact across restarts.
5. Choose **Remove torrent (keep files)** to preserve data, or **Delete torrent and files** and confirm when you want disk data deleted too.

Right-click a `.torrent` file and select **Open with → FluxFetch**, setting it as default if desired. Select FluxFetch when Windows asks which app should open magnet links. Windows controls the default-app choice.

New and restored torrents use normal swarm piece selection, with DHT/PEX and supplied trackers for discovery. Sparse progress across files does not imply sequential mode. Speed depends on reachable peers, upload availability, your connection and rate limits. Older aria2 session records are not imported: re-add the original torrent with the **same destination** to verify and reuse files.

## YouTube and direct media

The extension adds controls for supported public YouTube videos and direct audio/video sources. Choose a format and confirm the job. The desktop downloader prefers audio tracks identified as original, then tracks matching the video's language, before falling back to the best available audio. Verified tools download on first use; FFmpeg is fetched when muxing is needed.

DRM, live broadcasts, interactive challenges and some sign-in/region restrictions remain unsupported. General HLS/DASH, `blob:` URLs and POST-generated files are not ordinary direct-file capture. YouTube jobs do not persist across an app restart. See [Windows integration details](docs/WINDOWS-SETUP.md).

## Screenshots

![FluxFetch v2 library, status filters and Run OmniLink](docs/screenshots/fluxfetch-v2-library.png)

<details>
<summary>Download setup, queues and speed tests</summary>

![FluxFetch v2 torrent manager](docs/screenshots/fluxfetch-v2-torrents.png)
![FluxFetch v2 queue and scheduling](docs/screenshots/fluxfetch-v2-queue.png)
![FluxFetch v2 speed test](docs/screenshots/fluxfetch-v2-speed-test.png)

</details>

## Troubleshooting

| Problem                         | What to check                                                                                                                                                                                              |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Extension disconnected          | Install the desktop app, reopen the browser and confirm the correct package/identity. Run setup in Update mode to repair the helper. See [browser troubleshooting](docs/BROWSER-SETUP.md#troubleshooting). |
| Nothing captured                | Check capture toggle and site exclusions. Images, known small files, private sessions and unsupported requests may stay in the browser. Try an explicit direct-link action.                                |
| Slow/waiting torrent            | Inspect Peers, Trackers, DHT count, rate limits and connectivity. A torrent needs reachable peers with the data.                                                                                           |
| Can't find torrent files        | Read **Saving to** in Overview and use **Open download folder**. Magnets need metadata before file names are known.                                                                                        |
| Files disappeared after removal | The trash action deletes disk data after confirmation. Use **Remove torrent (keep files)** to remove only the job.                                                                                         |
| Upgrading                       | Install in Update mode, then replace/reload the extension. Preserve its manifest key and Firefox ID.                                                                                                       |

## Build from source

Requirements: Windows 10/11 x64, Node.js 22.12+, npm, Windows PowerShell, Rust MSVC with C++ build tools for OmniLink, and the Windows .NET Framework C# compiler for the browser helper. The build fetches hash-pinned Python/libtorrent binaries; users do not need Python installed.

```powershell
git clone https://github.com/SheedaMusalli/FluxFetch-Download-Manager.git
cd FluxFetch
npm ci
npm run build:win
```

Installer and browser packages appear in `release/`. See [Windows build instructions](docs/WINDOWS-SETUP.md), [torrent architecture](integrations/torrent-engine/README.md) and [component notices](docs/THIRD-PARTY-MEDIA.md).

```powershell
npm run lint
npm run typecheck
npm run test:extension
npm run test:torrent-engine
npx playwright test --config config/playwright.config.ts e2e/torrent.spec.ts e2e/transferStatus.spec.ts --workers=1
```

Chromium identity depends on a private local extension signing key. Keep it private; a new key produces a new ID and matching native-host registration.

## Privacy and licenses

Downloads transfer directly between your PC and their sources. Browser integration uses a local Native Messaging helper. Authentication secrets use Windows encryption where supported. Speed tests contact Cloudflare measurement endpoints. Torrents contact trackers and peers; public torrents may use DHT/PEX. Optional remote access uses authenticated HTTPS and a local certificate; verify its fingerprint before trusting it.

FluxFetch application code uses the [MIT License](LICENSE). Bundled engines, drivers and media tools retain their own licenses: see [THIRD-PARTY-MEDIA.md](docs/THIRD-PARTY-MEDIA.md) and [third-party-licenses](third-party-licenses).
