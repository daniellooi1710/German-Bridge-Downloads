# Release template

Use one [GitHub Release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) per approved version. The example below illustrates the naming convention. It does not announce a release.

## Prepare the draft

1. Choose **Draft a new release**. Use a tag such as `v0.1.0` in this downloads repository and a title such as **German Bridge v0.1.0**.
2. Copy the notes below into the draft. Replace every placeholder and example version with the verified release details.
3. Attach the three files listed below under **Assets**. Keep binaries out of the Git tree. Save the draft for review.

| Example asset | Contents |
| --- | --- |
| `GermanBridge-0.1.0-Windows-x64.zip` | Windows executable and its complete runtime folder |
| `GermanBridge-0.1.0.apk` | Signed Android ARM64 app |
| `SHA256SUMS.txt` | One SHA-256 hash per final download, followed by two spaces and its exact filename |

Check both files against the checksum list. Verify installation and upgrades on both platforms. Review the ZIP for unintended files and confirm that both packages are the approved production builds. Publish only after approval. After publication, test both downloads while signed out and compare the hashes again.

## Notes to copy

```markdown
**Version** v0.1.0 · **Build** <number>

### What changed
- <Describe the change players will notice.>

### Multiplayer compatibility
<Which versions can play together? Is an update required?>

### Downloads
Under Assets, choose GermanBridge-0.1.0-Windows-x64.zip for Windows
or GermanBridge-0.1.0.apk for Android. SHA256SUMS.txt covers both files.

[Installation and updates](https://github.com/daniellooi1710/German-Bridge-Downloads/blob/main/INSTALL.md)

### Known issues
<List confirmed limitations and workarounds, or remove this section.>
```
