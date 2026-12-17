# homelists for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for homelists 1.0.8,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/aceberg/HomeLists
Help / documentation: https://github.com/aceberg/HomeLists
Source repository: https://github.com/fe2131-art/tos-homelists
Publisher: fe2131-art

## Package contents

The submitted package (`homelists-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `homelists-fe2131art.lang`, `homelists-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-homelists#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-homelists (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the HomeLists server makes no telemetry or update-check calls and contacts no external service; when a page renders, the visitor's browser loads the Bootstrap theme, icons and script from cdn.jsdelivr.net (unless local node modules are configured via NODEPATH), sending no list data. There is no login: anyone who can reach port 19457 can view and change the lists, so keep port 19457 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. This package is not affiliated with or endorsed by the HomeLists project (aceberg). Healthcheck exemption: the scratch image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the HomeLists server makes no telemetry or update-check calls and contacts no external service; when a page renders, the visitor's browser loads the Bootstrap theme, icons and script from cdn.jsdelivr.net (unless local node modules are configured via NODEPATH), sending no list data. There is no login: anyone who can reach port 19457 can view and change the lists, so keep port 19457 on a trusted LAN only and never expose it directly to the internet. The connection is plain HTTP. This package is not affiliated with or endorsed by the HomeLists project (aceberg).
