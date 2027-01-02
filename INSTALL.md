# Install or update German Bridge

**Finish your match before updating.** You cannot resume an unfinished game across builds. New online games require v0.7.0 or later on both platforms. For **Play nearby**, use the same version and build on every device. Android phones need Android 10 or newer for Nearby.

Under **Assets** on the [v0.7.1 release page](https://github.com/daniellooi1710/German-Bridge-Downloads/releases/tag/v0.7.1), choose the Windows x64 ZIP or the Android ARM64 APK. Both are build 30.

## Windows

1. Download the [Windows x64 ZIP](https://github.com/daniellooi1710/German-Bridge-Downloads/releases/download/v0.7.1/GermanBridge-0.7.1-Windows-x64.zip). The Windows executable is unsigned. [Check the download](#verify-a-download) before extracting it.
2. Close the game if it is running. In File Explorer, right-click the ZIP and choose **Extract All**. Choose a new folder for this version.
3. Open the extracted folder and run **GermanBridge.exe**. Keep the executable, data folder and supporting files together.

**Updating?** Open the new copy and check your game history before removing the old folder. Windows runs only one copy at a time, even if you are playing online.

**Missing files?** Extract the entire ZIP again. If Windows blocks the app, check the release and file hash before proceeding. Leave security protections enabled.

## Android

1. Download the [Android ARM64 APK](https://github.com/daniellooi1710/German-Bridge-Downloads/releases/download/v0.7.1/GermanBridge-0.7.1.apk). Keep Google Play Protect enabled.
2. Open the APK from **Downloads**. If prompted, review which browser or file manager is requesting permission. Only allow that app to install this download if you trust the source.
3. Select **Install** or **Update**. Open **German Bridge** after installation.
4. If you granted installation permission, turn it off again under **Settings → Apps → Special app access → Install unknown apps**. Select the app you used and switch off **Allow from this source**. Menu names vary by device. [Google’s installation guidance](https://support.google.com/pixelphone/answer/7391672?hl=en-uk)

**Updating?** Install over your existing game. If Android reports a conflicting package or signature, stop and keep the existing installation. Uninstalling or clearing data can erase your saved name and local scores. German Bridge Pilot has separate game history.

## Verify a download

Download [SHA256SUMS.txt](https://github.com/daniellooi1710/German-Bridge-Downloads/releases/download/v0.7.1/SHA256SUMS.txt) from the same release as your ZIP or APK. On Windows, open PowerShell in the download folder and run the command for your file. You can check the APK before transferring it to your phone.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\GermanBridge-0.7.1-Windows-x64.zip"
Get-FileHash -Algorithm SHA256 -LiteralPath ".\GermanBridge-0.7.1.apk"
```

Compare all 64 characters of the hash with the entry for that exact filename. Uppercase and lowercase are equivalent. If they differ, discard the file and download it again from the release.

[Microsoft’s Get-FileHash reference](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)

## Rejoin a match

Return within 30 minutes of your last activity on the same device, installation and build. Choose **Rejoin game** if prompted, or use the Resume button on the welcome screen. Recovery needs protected storage and an available match.

For Nearby, reconnect the original devices to the same private network. Select **Resume nearby game** and then **Resume**. If automatic detection fails, choose the connection you’re using and retry. Play pauses until everyone returns.

### Return to a Nearby room

If you selected **Back**, choose **Return to room** on the main menu. If you selected **Leave room**, ask the host for the current code and join again as a new player. A disbanded room cannot be rejoined.

If your connection drops during the Match comparison, ask the host whether they started. On the original device, choose **Rejoin room or check nearby start** if it appears.

- **The host is still waiting.** Keep the host’s room open. Choose **Rejoin room**, enter the host’s current four-digit room code including any leading zeros, then select **Rejoin**. Check your seat and compare the fresh six-digit **Match** with everyone before starting.
- **The host selected All match — start, or you are unsure.** Choose **Check nearby start**. Ask the host and anyone with **Resume nearby game** to resume on the same network. The check waits up to one minute. A timeout cannot tell you whether the host started. Check with the host before trying again. Everyone must return before the first hand appears.

On the recovery screens, **Back** and **Cancel** keep your pending seat. Confirming **Start new game** discards it immediately on that device. Completed rounds remain in **Game history**.

### Change the Nearby host

After the first deal is confirmed, a paused table can change hosts. In recovery, the host can choose **Pass host**. Other players may see **Take over** or **Host instead**.

Check the proposed host’s name and seat together. If asked, choose **Rejoin** to connect. If the new host doesn’t appear, choose **Enter transfer code** and use the separate four digits from the proposed host. Every original player must choose **Confirm transfer** before play resumes.

## When Play online is disabled

On older versions, choose **Update now** when prompted or download v0.7.1 above. On v0.7.0 or later, reconnect and select **Retry online** to check again. **Game history**, **How to play** and supported Nearby games work offline.

[Back to German Bridge](README.md)
