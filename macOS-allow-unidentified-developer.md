The macOS builds for older systems (alternative) as can be downlowded from [here](https://github.com/CESNET/UltraGrid/wiki/Install-UltraGrid#macos-binaries) or [GitHub continuous releases](https://github.com/CESNET/UltraGrid/releases/tag/continuous) are not signed. Therefore you can get this error when trying to open it for the first time:

![macOS unidentified developer warning](Media/macos-unidentified-warn.png)

If this is the case, open **System Settings**, navigate to **Security** where you'll see this dialog:

![allow the application](Media/macos-allow-unidentified.png)

Click **Open Anyways** and the application should open. It should open also in all subsequent cases.