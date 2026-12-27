# Install or update German Bridge

Choose your file under **Assets** on the [Releases page](https://github.com/daniellooi1710/German-Bridge-Downloads/releases). Check the release notes for compatibility before updating. Finish any active match first.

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
Get-FileHash -Algorithm SHA256 -LiteralPath ".\GermanBridge-0.3.1-Windows-x64.zip"
```

You can also check an APK this way before transferring it to your phone. Compare all 64 characters of the hash with the entry for that exact filename. Uppercase and lowercase are equivalent. If they differ, discard the file and download it again from the release.

[Microsoft’s Get-FileHash reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

## Rejoin a match

Host room, Join room and Resume previous game now show the current connection step. During longer waits, you can cancel and retry.

Start game begins Epic sign-in when the room choices appear, even with a saved name. Hosting a room or joining one still takes a separate tap.

If you lose your connection, open German Bridge on the same device and select **Rejoin game**. The game remembers your seat for up to 30 minutes. You no longer need to save a room code or seat key to return.

If you choose **Not now** or **Leave room**, select **Resume previous game** on Welcome. When prompted, choose **Cancel** to keep your place. Confirming **Start new game** gives up recovery immediately.

Finish your match before updating. Recovery requires the same installation and build, and the original match must still be available. If protected storage is unavailable, recovery can stop working when the app closes.

If online play is under maintenance, try again later. **Game history** and **How to play** remain available offline.

[Back to German Bridge](README.md)
