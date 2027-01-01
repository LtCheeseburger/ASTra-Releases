# ASTra Releases

Prebuilt Windows x64 downloads of ASTra, a modding toolsuite for NCAA Football 14.

**ASTra is in alpha.** Work on copies of your game files and keep separate backups.

## Install

1. Download `ASTra-release.zip` from the [latest release](https://github.com/LtCheeseburger/ASTra-Releases/releases/latest). The other ZIP labeled "Source code" does not contain the app. Test versions are in the [list of all versions](https://github.com/LtCheeseburger/ASTra-Releases/releases), marked **Pre-release**.
2. Extract the entire archive to a new writable folder. Keep the DLLs and subfolders together.
3. Open the extracted folder and run `ASTra.exe`. For command-line tools, run `.\astra-cli.exe --help` in PowerShell.

Qt, the C++ runtime and the animation bridge's .NET runtime are bundled. No separate installation is required.

## Update

ASTra updates itself: click the version number at the top right. v0.4.2 and older can't do that, so install v0.5.0 or newer by hand once, as above. Your settings, game library and drafts stay. [More about updates](wiki/Update-ASTra.md)

## Tutorials

Never used ASTra before? Start with the page for the way you play:

- **PS3 recomp**, the [Windows version of the PS3 game](https://github.com/LtCheeseburger/NCAAFootball14-PS3Recomp): [Your first change in the PS3 recomp](wiki/Your-first-change-in-the-PS3-recomp.md), then [add a uniform part](wiki/Add-a-uniform-part-to-the-PS3-recomp.md) and [make and install mods](wiki/Make-and-install-mods-for-the-PS3-recomp.md).
- **RPCS3 or a PS3:** [Getting started](wiki/Getting-started.md).

The [ASTra wiki](wiki/README.md) has all pages: uniforms, textures, heads, shapes, animations, mods and updates. The same pages are in the ZIP under `tutorials`.

## Verify the download

For v0.2.0 and later, compare the result of this PowerShell command with the contents of `ASTra-release.zip.sha256` on the release page.

```powershell
(Get-FileHash .\ASTra-release.zip -Algorithm SHA256).Hash
```

Source lives in a private repository.
