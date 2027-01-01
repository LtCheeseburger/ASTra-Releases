# Make and install mods for the PS3 recomp

[All tutorials](README.md)

This needs ASTra 0.5.0 or newer. A test program made, installed and removed mods on copies of the game. Nobody has started the recomp with one yet, so check yours there.

## What you have at the end

Your changes are in one `.astramod` file. You can install them again after a new setup, share them, and remove them again.

## Two kinds of mods

| | Made for | Installed with |
| --- | --- | --- |
| `.astramod` | ASTra | **Tools > Mods…** in ASTra. It changes the game files and can put them back. |
| A mod package for the recomp, such as College Football Revamped | The recomp | **Install mod** in the launcher |

ASTra can't open or make the launcher's packages, and the launcher can't open `.astramod` files. You can use both: first install the package in the launcher, then open the game in ASTra and install the `.astramod`.

The launcher may use other folders after you install a package. Look at **Disc folder** and **Update folder** again. If they changed, add the game in ASTra again with the new folders, as in [Your first change in the PS3 recomp](Your-first-change-in-the-PS3-recomp.md#3-open-the-game-in-astra).

## Make a mod

1. Open the recomp's files in ASTra, as in [Your first change in the PS3 recomp](Your-first-change-in-the-PS3-recomp.md).
2. Choose **Tools > Mods…**, then **My mod project**.
3. Click **New project…**. Enter a name and your name, then click **Create**.
4. Close the window, change the game as usual and save. The line at the bottom says "Added 1 change to the mod project …".
5. Did you make new uniform parts? Open **Tools > Mods…** again, click **Add changes…**, check the list and click **Add**.
6. Fill in the version and a description, then click **Export mod…** and choose a place.

Share the `.astramod` file, not the project folder. The project folder also holds files of the game.

Did you save changes before you had a project? [Make, share and install a mod](Make-and-install-a-mod.md#make-a-mod) shows how to add them.

## Install a mod

1. Close the game. ASTra 0.5.0 only notices when RPCS3 is running, not the recomp.
2. In ASTra, choose **Tools > Mods…**, then **Installed mods**.
3. Click **Install mod…** and choose the `.astramod` file. The list below shows what it replaces and adds.
4. Click **Apply…**. ASTra shows which files it will write. Click **Apply**.
5. Does the mod add uniform parts, and is your update folder outside the recomp's folder `game`? Then the recomp needs a new copy of it: [See it in the game](Add-a-uniform-part-to-the-PS3-recomp.md#2-see-it-in-the-game).
6. In the launcher, click **PLAY**.

## Remove a mod

1. Close the game.
2. In **Tools > Mods…**, **Installed mods**, clear the mod's check box, or select it and click **Remove**.
3. Click **Apply…**, then **Apply**. ASTra puts your old files back.

Remove your ASTra mods before you run the recomp's setup again or install a package in the launcher. Install them again afterward.

## If it doesn't work

| What happens | What to do |
| --- | --- |
| "Other version" | Your game has other files than the maker's, for example because one of you has College Football Revamped. The mod may look wrong. You can allow it with the check box below the list. |
| ASTra says it is installed, but the game looks the same | Check that ASTra and the launcher use the same **Disc folder** and **Update folder**. |
| The game looks the same, and the launcher lists mods | A mod that is switched on in the launcher comes before the game's own files. Switch it off and look again. |
| Only a menu or a common picture still looks old | The game keeps its own copies of some common files, such as the main menu, in the folder `hdcache`. ASTra doesn't change those yet. |
| "… was changed by something else since ASTra put a mod there" | Another program changed the file, for example the recomp's setup. Restore the file from a backup, or copy it again from your original folder. |

More messages are in [Make, share and install a mod](Make-and-install-a-mod.md#if-something-is-wrong).
