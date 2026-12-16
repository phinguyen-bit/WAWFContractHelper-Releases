# WAWF Contract Helper for Windows x64

[Download the latest installer](https://github.com/phinguyen-bit/WAWFContractHelper-Releases/releases/latest)

Choose the **Setup** file ending in `-x64.exe`. The automatically generated source archives contain this distribution page only. Windows x64 and .NET Framework 4.8 are required.

- For a first install or an upgrade from 0.1.0, close the app and run Setup once. Keep your existing installation folder when upgrading.
- Starting with 0.2.0, the app checks this channel at startup and every six hours by default. It downloads updates in the background and installs them on normal exit. Change these preferences in **Settings → About / Updates**.
- The updater checks the RSA signature on `update.json` and the SHA-256 of Setup. This signature is separate from Windows Authenticode. No GitHub account is needed.
- Configure your own integrations locally. Never post credentials, contracts or business records here.
