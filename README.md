# donetick for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for donetick v0.1.91,
packaged unmodified from the official upstream Docker image.
Official site: https://donetick.com/
Help / documentation: https://github.com/donetick/donetick
Source repository: https://github.com/fe2131-art/tos-donetick
Publisher: fe2131-art

## Package contents

The submitted package (`donetick-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `donetick-fe2131art.lang`, `donetick-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-donetick#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-donetick (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Donetick sends no telemetry or analytics and makes no update check as packaged. The Donetick Bridge push relay (bridge.donetick.com) is disabled and no FCM, mail, OIDC, Telegram, Discord or Pushover credentials are configured. It contacts outside systems only for things you configure or trigger yourself: notification targets and webhooks you set up (Telegram, Discord, Pushover, Home Assistant or another webhook URL), an SMTP server or OIDC provider you add to selfhosted.yaml, and S3-compatible storage if you switch photo storage away from the packaged local folder. Nothing is sent to the Donetick project or this package's publisher. The web UI at http://<NAS>:18996/ is plain HTTP and sign-up is open by upstream default: create your account, invite household members, then close sign-up in config/selfhosted.yaml. Keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Donetick sends no telemetry or analytics and makes no update check as packaged. The Donetick Bridge push relay (bridge.donetick.com) is disabled and no FCM, mail, OIDC, Telegram, Discord or Pushover credentials are configured. It contacts outside systems only for things you configure or trigger yourself: notification targets and webhooks you set up (Telegram, Discord, Pushover, Home Assistant or another webhook URL), an SMTP server or OIDC provider you add to selfhosted.yaml, and S3-compatible storage if you switch photo storage away from the packaged local folder. Nothing is sent to the Donetick project or this package's publisher. The web UI at http://<NAS>:18996/ is plain HTTP and sign-up is open by upstream default: create your account, invite household members, then close sign-up in config/selfhosted.yaml. Keep the port on a trusted LAN only and never expose it to the internet.
