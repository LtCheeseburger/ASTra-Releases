# Make and install mods for the PS3 recomp

[All tutorials](README.md)

This page needs ASTra 0.5.2 or newer, and the recomp's ModTest-Alpha-2 or newer. A test program made, installed and removed mods on copies of the game. One mod from ASTra has been seen in the recomp so far, so check yours there.

## What you have at the end

Your changes are in one `.cfbrmod` file. You can install them again after a new setup, share them, and remove them again.

## Two kinds of mods

| File | What it holds | Installed with |
| --- | --- | --- |
| `.cfbrmod` | Single files, such as a jersey or a helmet. ASTra makes it | **Tools > Mods…** in ASTra. It changes the game files and can put them back |
| `cfbr-v21.cfbrmod` | College Football Revamped, a whole game mod | The recomp's launcher, from ModTest-Alpha-2 on: **FIND cfbr-v21.cfbrmod** after the setup, or **Add College Football Revamped…** later |

`.cfbrmod` is the recomp's own format. Since ModTest-Alpha, the launcher can install these files too. Use only one of the two programs for a mod.

Does the list in ASTra have **College Football Revamped** with a padlock at the bottom? Then the recomp's launcher put it into your game files. It is always on, and your other mods go on top of it.

You can use both kinds: first add College Football Revamped in the launcher, then open the game in ASTra and install the other `.cfbrmod` files. Neither the launcher nor ASTra can open `.pkg` files. [Play with College Football Revamped](https://github.com/LtCheeseburger/NCAAFootball14-PS3Recomp/blob/main/wiki/Play-with-College-Football-Revamped.md) has the steps for those.

The launcher may use other folders after you run the setup again. Look at **Disc folder** and **Update folder** again. If they changed, add the game in ASTra again, as in [Your first change in the PS3 recomp](Your-first-change-in-the-PS3-recomp.md#3-open-the-game-in-astra).

## Make a mod

1. Open the recomp's files in ASTra, as in [Your first change in the PS3 recomp](Your-first-change-in-the-PS3-recomp.md).
2. Choose **Tools > Mods…**, then **My mod project**.
3. Click **New project…**. Enter a name and your name, then click **Create**.
4. Close the window, change the game as usual and save. The line at the bottom says "Added 1 change to the mod project …".
5. Did you make new uniform parts? Open **Tools > Mods…** again, click **Add changes…**, check the list and click **Add**.
6. Fill in the version and a description, then click **Export mod…** and choose a place.

Share the `.cfbrmod` file, not the project folder. The file holds each game file that you changed as a whole, such as one jersey with all its textures.

Mods from ASTra 0.5.0 and 0.5.1 are `.astramod` files. ASTra still installs them. To get a `.cfbrmod`, open your project and export it again.

Did you save changes before you had a project? [Make, share and install a mod](Make-and-install-a-mod.md#make-a-mod) shows how to add them.

## Install a mod

1. Close the game.
2. In ASTra, choose **Tools > Mods…**, then **Installed mods**.
3. Click **Install mod…** and choose the `.cfbrmod` file. The list below shows what it replaces and adds.
4. Click **Apply…**. ASTra shows which files it will write. Click **Apply**.
5. Does the mod add uniform parts, and is your update folder outside the recomp's folder `game`? Then the recomp needs a new copy of it: [See it in the game](Add-a-uniform-part-to-the-PS3-recomp.md#2-see-it-in-the-game).
6. In the launcher, click **PLAY**.

## Remove a mod

1. Close the game.
2. In **Tools > Mods…**, **Installed mods**, clear the mod's check box, or select it and click **Remove**.
3. Click **Apply…**, then **Apply**. ASTra puts your old files back.

Remove your ASTra mods before you run the recomp's setup again. Install them again afterward.

Did you add College Football Revamped while ASTra mods were installed? ASTra 0.5.4 and newer notice it. Open **Tools > Mods…** and click **Install again**, or **Leave off** to play without them. In 0.5.3 and older, remove the mods before you add Revamped.

## If it doesn't work

| What happens | What to do |
| --- | --- |
| "Other version" | Your game has other files than the maker's, for example because one of you has College Football Revamped. You see this mostly with `.astramod` files. The mod may look wrong. You can allow it with the check box below the list. |
| Two mods change the same thing | The higher one in the list counts. Use **Move up** and **Move down**, then **Apply…**. |
| ASTra says it is installed, but the game looks the same | Check that ASTra and the launcher use the same **Disc folder** and **Update folder**. |
| The game looks the same, and the launcher lists mods | A mod that is switched on in the launcher comes before the game's own files. Switch it off and look again. |
| Only a menu or a common picture still looks old | The game keeps its own copies of some common files, such as the main menu, in the folder `hdcache`. ASTra doesn't change those yet. |
| "… was changed by something else since ASTra put a mod there" | Another program changed the file, for example the recomp's setup. Restore the file from a backup, or copy it again from your original folder. Did you add or remove College Football Revamped since then? Then don't restore a backup: it holds the other game's files. |

More messages are in [Make, share and install a mod](Make-and-install-a-mod.md#if-something-is-wrong).
