# zym-desktop

Release feed for the Zym desktop client.

Assets in each release are read by `electron-updater`:
`latest.yml`, the installer and its `.blockmap`.

Do not delete or rename assets: the app polls
`releases/latest/download/latest.yml`.
