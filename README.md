# myastroboard for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for myastroboard 1.9.4,
packaged unmodified from the official upstream Docker image.
Official site: https://myastroboard.org/
Help / documentation: https://docs.myastroboard.org/
Source repository: https://github.com/fe2131-art/tos-myastroboard
Publisher: fe2131-art

## Package contents

The submitted package (`myastroboard-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `myastroboard-fe2131art.lang`, `myastroboard-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-myastroboard#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-myastroboard (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: MyAstroBoard sends no telemetry or analytics to the project. The server sends your observing-site coordinates to Open-Meteo (Switzerland/EU) and 7Timer (China) for weather and seeing forecasts, loads OpenStreetMap map tiles (United Kingdom) through the server, and contacts astronomy and spaceflight data services (CelesTrak, NOAA, JPL, Minor Planet Center, CDS Strasbourg, The Space Devs and similar) plus GitHub for release checks; the browser may contact OpenStreetMap Nominatim when you click Use my location. Optional Web Push, MQTT/Home Assistant, AllSky and other connectors stay off until you configure them. Nothing is sent to this package's publisher. The web UI at http://<NAS>:18993/ is plain HTTP: sign in as admin with the random password generated on first start into initial-admin-password.txt in the app data folder, change it, then delete that file. Keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: MyAstroBoard sends no telemetry or analytics to the project. The server sends your observing-site coordinates to Open-Meteo (Switzerland/EU) and 7Timer (China) for weather and seeing forecasts, loads OpenStreetMap map tiles (United Kingdom) through the server, and contacts astronomy and spaceflight data services (CelesTrak, NOAA, JPL, Minor Planet Center, CDS Strasbourg, The Space Devs and similar) plus GitHub for release checks; the browser may contact OpenStreetMap Nominatim when you click Use my location. Optional Web Push, MQTT/Home Assistant, AllSky and other connectors stay off until you configure them. Nothing is sent to this package's publisher. The web UI at http://<NAS>:18993/ is plain HTTP: sign in as admin with the random password generated on first start into initial-admin-password.txt in the app data folder, change it, then delete that file. Keep the port on a trusted LAN only and never expose it to the internet.
