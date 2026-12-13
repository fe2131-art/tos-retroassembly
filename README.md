# retroassembly for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for retroassembly v7.261011.1345,
packaged unmodified from the official upstream Docker image.
Official site: https://retroassembly.com
Help / documentation: https://github.com/arianrhodsandlot/retroassembly
Source repository: https://github.com/fe2131-art/tos-retroassembly
Publisher: fe2131-art

## Package contents

The submitted package (`retroassembly-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `retroassembly-fe2131art.lang`, `retroassembly-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-retroassembly#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-retroassembly (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: RetroAssembly sends no telemetry or analytics and has no update check. When you upload a ROM, the server sends the file name, its MD5 hash and the platform to the upstream author's metadata service msleuth.arianrhodsandlot.workers.dev (fallback msleuth.fly.dev) to identify the game and fetch cover metadata; the ROM file itself is not sent. Your browser loads emulator cores, platform artwork and cover thumbnails from the jsDelivr CDN (cdn.jsdelivr.net) and thumbnails.libretro.com, and demo homebrew games from jsDelivr, so playing needs the browser to have internet access. No OIDC or Supabase provider is configured; local username and password accounts work on their own, registration stays open, and the first account created is the super user. This package contains no commercial ROMs and has no ROM download function: upload only ROM and BIOS files you own or are legally entitled to use. The web UI at http://<NAS>:18992/ is plain HTTP; keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: RetroAssembly sends no telemetry or analytics and has no update check. When you upload a ROM, the server sends the file name, its MD5 hash and the platform to the upstream author's metadata service msleuth.arianrhodsandlot.workers.dev (fallback msleuth.fly.dev) to identify the game and fetch cover metadata; the ROM file itself is not sent. Your browser loads emulator cores, platform artwork and cover thumbnails from the jsDelivr CDN (cdn.jsdelivr.net) and thumbnails.libretro.com, and demo homebrew games from jsDelivr, so playing needs the browser to have internet access. No OIDC or Supabase provider is configured; local username and password accounts work on their own, registration stays open, and the first account created is the super user. This package contains no commercial ROMs and has no ROM download function: upload only ROM and BIOS files you own or are legally entitled to use. The web UI at http://<NAS>:18992/ is plain HTTP; keep the port on a trusted LAN only and never expose it to the internet.
