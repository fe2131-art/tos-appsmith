# appsmith for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for appsmith 2.8.4,
packaged unmodified from the official upstream Docker image.
Official site: https://www.appsmith.com/
Help / documentation: https://github.com/appsmithorg/appsmith
Source repository: https://github.com/fe2131-art/tos-appsmith
Publisher: fe2131-art

## Package contents

The submitted package (`appsmith-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `appsmith-fe2131art.lang`, `appsmith-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-appsmith#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-appsmith (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: telemetry is disabled in this package (APPSMITH_DISABLE_TELEMETRY=true), so the entrypoint does not contact api.segment.io at startup and no analytics events are sent; the in-app Pylon support chat is also disabled (APPSMITH_DISABLE_PYLON=true). On first startup the server makes a one-time instance-registration attempt to cs.appsmith.com (Appsmith Cloud Services); if unreachable it logs a debug message and runs normally. No other automatic outbound connection is made. The app contacts outside services only when you connect a datasource or enable the AI assistant with your own key. It runs as a non-root user (1000:1000) via the stock entrypoint; embedded PostgreSQL is disabled in this package (APPSMITH_ENABLE_EMBEDDED_DB=0) and the server uses the embedded MongoDB by default. Only HTTP port 80 is published; the image also exposes 443 for a custom domain, which is not published. Plain HTTP by design; trusted LAN only. This package is not affiliated with or endorsed by Appsmith.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: telemetry is disabled in this package (APPSMITH_DISABLE_TELEMETRY=true), so the entrypoint does not contact api.segment.io at startup and no analytics events are sent; the in-app Pylon support chat is also disabled (APPSMITH_DISABLE_PYLON=true). On first startup the server makes a one-time instance-registration attempt to cs.appsmith.com (Appsmith Cloud Services); if unreachable it logs a debug message and runs normally. No other automatic outbound connection is made. The app contacts outside services only when you connect a datasource or enable the AI assistant with your own key. It runs as a non-root user (1000:1000) via the stock entrypoint; embedded PostgreSQL is disabled in this package (APPSMITH_ENABLE_EMBEDDED_DB=0) and the server uses the embedded MongoDB by default. Only HTTP port 80 is published; the image also exposes 443 for a custom domain, which is not published. Plain HTTP by design; trusted LAN only. This package is not affiliated with or endorsed by Appsmith.
