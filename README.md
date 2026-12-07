# DevDeck

DevDeck is a desktop workspace for AI coding agents. It runs agent CLIs in persistent
terminals across your projects and puts the tools you need next to them: git, a database
client, an HTTP client and a task board.

This repository holds the DevDeck releases and their changelog.

## Download

**[Download the latest release](https://github.com/roid-software/devdeck-releases/releases/latest)**
and pick the file for your computer:

| Computer | File |
| --- | --- |
| Mac with Apple Silicon (M1 or newer) | `DevDeck-<version>-macos-arm64.dmg` |
| Mac with an Intel processor | `DevDeck-<version>-macos-x64.dmg` |
| Windows, 64-bit | `DevDeck-<version>-windows-x64-setup.exe` |
| Windows, 32-bit | `DevDeck-<version>-windows-x86-setup.exe` |
| Linux, Debian or Ubuntu | `DevDeck-<version>-linux-x64.deb` |
| Linux, other distributions | `DevDeck-<version>-linux-x64.tar.gz` |

What changed in each version is in the [changelog](CHANGELOG.md).

## Install

The builds are not code-signed yet, so macOS and Windows warn before the first launch.

### macOS

Requires macOS 13 or newer.

1. Open the `.dmg` and drag DevDeck to Applications.
2. Open DevDeck. macOS says it cannot verify the app. Open **System Settings > Privacy &
   Security**, scroll to the message about DevDeck and choose **Open Anyway**.

   Or remove the download flag in Terminal, then open the app as usual:

   ```sh
   xattr -dr com.apple.quarantine /Applications/DevDeck.app
   ```

### Windows

Requires Windows 10 version 1903 or newer.

Run the installer. If Microsoft Defender SmartScreen stops it, choose **More info**, then
**Run anyway**. DevDeck installs for your user account and needs no administrator rights.

### Linux

Requires glibc 2.39 or newer (Ubuntu 24.04, Debian 13, Fedora 40) and a GPU driver with
Vulkan support.

Debian and Ubuntu:

```sh
sudo apt install ./DevDeck-<version>-linux-x64.deb
```

Other distributions:

```sh
tar -xzf DevDeck-<version>-linux-x64.tar.gz
cd devdeck-<version>
./install.sh                # for your user, under ~/.local
sudo ./install.sh --system  # or for all users, under /opt/devdeck
```

`./install.sh --uninstall` removes it again.

## Verify a download

Each release has a `SHA256SUMS.txt` with the checksum of every file, and `SHA256SUMS.txt.asc`,
its signature by the DevDeck release key:

```
DevDeck Release Signing Key
5520 6A9C 8D41 2AD8 ED49  B65B DBAE A47C 7798 771C
```

Put both next to the downloaded file. Import the key once
([devdeck-release-key.asc](devdeck-release-key.asc) in this repository) and check that
`gpg` prints the fingerprint above:

```sh
curl -fsSLO https://raw.githubusercontent.com/roid-software/devdeck-releases/main/devdeck-release-key.asc
gpg --import --import-options show-only devdeck-release-key.asc   # shows the fingerprint
gpg --import devdeck-release-key.asc
```

Then check the signature and the file:

```sh
gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt                # must say "Good signature"
shasum -a 256 --ignore-missing -c SHA256SUMS.txt               # macOS
sha256sum --ignore-missing -c SHA256SUMS.txt                   # Linux
```

`gpg` also warns that the key is not certified with a trusted signature; that is expected
unless you sign the key yourself. What matters is "Good signature" and the fingerprint.

On Windows, compare the output of this command with the line for your file:

```powershell
Get-FileHash .\DevDeck-<version>-windows-x64-setup.exe -Algorithm SHA256
```

## Feedback

Report problems and ask for features in the
[issues](https://github.com/roid-software/devdeck-releases/issues).
