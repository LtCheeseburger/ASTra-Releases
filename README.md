# ASTra Releases

Prebuilt Windows x64 downloads of ASTra, a modding toolsuite for NCAA Football 14.

**ASTra is in alpha.** Work on copies of your game files and keep separate backups.

## Install

1. Download `ASTra-release.zip` from the [latest release](https://github.com/LtCheeseburger/ASTra-Releases/releases/latest). The other ZIP labeled "Source code" does not contain the app.
2. Extract the entire archive to a new writable folder. Keep the DLLs and subfolders together.
3. Open the extracted folder and run `ASTra.exe`. For command-line tools, run `.\astra-cli.exe --help` in PowerShell.

Qt, the C++ runtime and the animation bridge's .NET runtime are bundled. No separate installation is required.

## Tutorials

Never used ASTra before? The [ASTra wiki](wiki/README.md) shows you step by step how to change a jersey, duplicate a uniform, replace a texture, make a new uniform and make a new AST. The same pages are in the ZIP under `tutorials`.

## Verify the download

For v0.2.0 and later, compare the result of this PowerShell command with the contents of `ASTra-release.zip.sha256` on the release page.

```powershell
(Get-FileHash .\ASTra-release.zip -Algorithm SHA256).Hash
```

Source lives in a private repository.
