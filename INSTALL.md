# Install or update German Bridge

Choose the APK under **Assets** for [Android v0.5.1](https://github.com/daniellooi1710/German-Bridge-Downloads/releases/tag/v0.5.1) or the ZIP for [Windows v0.5.0](https://github.com/daniellooi1710/German-Bridge-Downloads/releases/tag/v0.5.0). New online games require v0.5.0 or later. Play nearby requires Android 10+ and the same build on each phone. Finish any active match before updating. You cannot resume an unfinished game across builds.

## Windows

1. Download the Windows x64 ZIP. [Check the download](#verify-a-download) before extracting it.
2. In File Explorer, right-click the ZIP and choose **Extract All**. Choose a new folder for this version.
3. Open the extracted folder and run **GermanBridge.exe**. Keep the executable, data folder and supporting files together.

**Updating?** Close the game and extract the new version into its own folder. Open the new copy and check your game history before removing the old folder.

**Missing files?** Extract the entire ZIP again. If Windows blocks the app, check the release and file hash before proceeding. Leave security protections enabled.

## Android

1. Download the APK on an ARM64 Android device. Keep Google Play Protect enabled.
2. Open the APK from **Downloads**. If prompted, review which browser or file manager is requesting permission. Only allow that app to install this download if you trust the source.
3. Select **Install** or **Update**. Open **German Bridge** after installation.
4. If you granted installation permission, turn it off again under **Settings → Apps → Special app access → Install unknown apps**. Select the app you used and switch off **Allow from this source**. Menu names vary by device. [Google’s installation guidance](https://support.google.com/pixelphone/answer/7391672?hl=en-uk)

**Updating?** Install over your existing game. If Android reports a conflicting package or signature, stop and keep the existing installation. Uninstalling or clearing data can erase your saved name and local scores. German Bridge Pilot has separate game history.

## Verify a download

Download **SHA256SUMS.txt** from the same release as your ZIP or APK. On Windows, open PowerShell in the download folder and run the command below, replacing the example filename with your actual file.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\GermanBridge-0.5.0-Windows-x64.zip"
```

You can also check an APK this way before transferring it to your phone. Compare all 64 characters of the hash with the entry for that exact filename. Uppercase and lowercase are equivalent. If they differ, discard the file and download it again from the release.

[Microsoft’s Get-FileHash reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

## Rejoin a match

Reopen German Bridge on the same device and build. Choose **Rejoin game** if prompted, or use the Resume button on the welcome screen. Return within 30 minutes. Recovery needs the original installation, protected storage and an available match.

For Nearby, reconnect the original phones to the same network. Tap **Resume**. If automatic detection fails, choose the connection you’re using and retry. If the first deal was interrupted, check with the host. If the host approved, guests who see **Check nearby start** should choose it and check again when prompted. A guest still waiting in the old lobby can tap **Cancel** to reach this option without losing the pending seat. Everyone must return before the first hand appears.

If the host never approved, restart setup together. Confirming **Start new game** discards a saved seat on that device. **Cancel** keeps it. Completed rounds remain in **Game history**.

**Game history**, **How to play** and supported Nearby games work offline.

[Back to German Bridge](README.md)
