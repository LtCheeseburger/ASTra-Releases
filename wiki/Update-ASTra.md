# Update ASTra

[All tutorials](README.md)

This needs ASTra 0.5.0-beta.1 or newer. Version 0.4.2 and older can't update themselves, so get a newer one by hand once: see [Update by hand](#update-by-hand).

## What you have at the end

The newest ASTra in the same folder. Your shortcuts, settings, game library, drafts and backups stay.

## Is there a new version?

Look at the top right of the window. ASTra shows its version number there, in the Game Library and in the main window.

| Color | Words, for example | What it means |
| --- | --- | --- |
| Green | 0.5.0 - Up to date | You have the newest version |
| Red | 0.5.0 - Version 0.5.1 is out | A newer version is out |
| Yellow | 0.6.0-beta.1 - Pre-release | You have a test version. Or a development build, which never updates itself |
| Gray | 0.5.0 - Couldn't check for updates | No internet, or GitHub didn't answer. ASTra tries again later |

ASTra looks for a new version when it starts, at most every six hours. To look now, choose **Help > Check for Updates…**.

## Steps

1. Save your work.
2. Click the version number. The window shows what is new.
3. Click **Update**. You can keep working while ASTra downloads the new version. **Cancel** stops the download.
4. If you have unsaved edits, ASTra asks about them. If another ASTra window or `astra-cli.exe` is open, close it and click **Update Now**.
5. ASTra closes and comes back as the new version. That can take a minute. The version number is green now.

Not now? **Later** asks again the next day. **Skip This Version** asks again when the version after it is out.

## If it doesn't work

- **ASTra says why, and the old version still works.** If the new version doesn't start, ASTra puts the old one back by itself.
- **The computer went off during the update.** Start ASTra as usual. It first repairs its folder.
- **"ASTra can't change its own folder".** ASTra is in a protected folder, such as `C:\Program Files`. Close ASTra and move its folder somewhere else, for example to your Documents.
- **Your virus scanner stops `astra-update.exe`.** This small program replaces the files while ASTra is closed. Allow it, or update by hand.

## Update by hand

1. Click **Open Download Page** in the update window, or open the [newest full version](https://github.com/LtCheeseburger/ASTra-Releases/releases/latest). Test versions such as 0.5.0-beta.1 are in the [list of all versions](https://github.com/LtCheeseburger/ASTra-Releases/releases), marked **Pre-release**.
2. Download **ASTra-release.zip**.
3. Right-click it, choose **Extract All…** and pick a new folder. Don't unpack it over the old one.
4. Start **ASTra.exe** in the new folder. Your settings, games and drafts are there, because Windows keeps them outside the folder.
5. When everything works, delete the old folder. First move out anything that you put there yourself.

## Good to know

- **Your own files in ASTra's folder stay.** If you changed one of ASTra's files, your version goes to a folder named `Your files from ASTra` and the old version number.
- **ASTra sends nothing about you or your games.** It only asks GitHub for the list of ASTra's versions. To turn that off, clear **Check for updates when ASTra starts** in the update window.
- **Checked:** a test program updated one real package to another, ended it in the middle, and compared every file. Nobody has updated ASTra on a fresh Windows PC yet.
