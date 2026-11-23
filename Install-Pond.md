Pond runs on macOS, Windows, and Linux. Download it from [GitHub Releases](https://github.com/raphaelsalaja/pond/releases), open it, and it walks you through making your first library. Pond updates itself from GitHub Releases after that.

## macOS

Download the latest `.dmg` and drag Pond to Applications. Or install it with Homebrew:

```bash
brew tap raphaelsalaja/pond https://github.com/raphaelsalaja/pond
brew install --cask raphaelsalaja/pond/pond
```

Pond needs macOS 13 or later, on Apple Silicon or Intel. It's signed and notarized.

## Windows

Download `Pond-X.Y.Z-x64.exe` and run it. The installer sets Pond up for your user account and doesn't need administrator rights. Pond needs 64-bit Windows 10 or 11 on x64. Windows on Arm isn't built yet.

The installer isn't code-signed yet, so SmartScreen may say "Windows protected your PC" the first time. Choose **More info**, then **Run anyway**.

## Linux

Download the `.deb` for your machine, `Pond-X.Y.Z-x64.deb` or `Pond-X.Y.Z-arm64.deb`, and install it with your package manager:

```bash
sudo apt install ./Pond-X.Y.Z-x64.deb
```

The deb adds Pond to your application menu and registers `pond://` links and the browser extension's connection. Pond needs a 64-bit desktop (x86_64 or ARM64) with GLIBC 2.31 or later, such as Ubuntu 22.04 or Debian 12. ARM64 covers machines like Asahi Linux on Apple Silicon.

There's also a portable AppImage for each architecture. Make it executable and run it:

```bash
chmod +x Pond-X.Y.Z-x64.AppImage
./Pond-X.Y.Z-x64.AppImage
```

On Ubuntu 23.10 and later, the AppImage needs `--no-sandbox` or an AppArmor profile, so prefer the deb there. The AppImage doesn't add itself to your application menu.

## First open

Pond asks a few questions before it opens your library. You can change every answer later in Settings.

1. **Make It Yours**: turn on what you want, such as [Semantic Search](Semantic-Search), Text in Images, Transcription, Sounds, Launch at Login, and the menu bar icon.
2. **Pick a Look**: choose a theme. See [Appearance](Appearance).
3. **Fish**: connect a model for your [fish](Fish) with an API key, a subscription, or a local host, or choose **Not Now**.
4. **Create Your Library**: choose where your [library](Libraries) lives. It starts in `~/Pond` on macOS and Linux, and `C:\Users\you\Pond` on Windows.
5. **Bring Your Saves**: import an Eagle library, a mymind export, browser bookmarks, or files. See [Import from Other Apps](Import-from-Other-Apps).

Then install the [Browser Extension](Browser-Extension) so you can save from your browser and connect [Sources](Sources).

## FAQ

<details>
<summary><strong>Do I need an account?</strong></summary>

No. Pond has no accounts and no cloud. Your library is a folder on your computer.

</details>

<details>
<summary><strong>How do updates work?</strong></summary>

Pond downloads updates in the background and installs them when it quits. To check right away, click the Pond logo in the sidebar and choose **Check for Updates**. See [Preferences](Preferences#updates).

</details>

<details>
<summary><strong>Can I build it from source?</strong></summary>

Yes. See the [README](https://github.com/raphaelsalaja/pond#development) and [CONTRIBUTING.md](https://github.com/raphaelsalaja/pond/blob/main/.github/CONTRIBUTING.md).

</details>
