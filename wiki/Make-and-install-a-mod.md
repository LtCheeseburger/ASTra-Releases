# Make and install a mod

[All tutorials](README.md)

This needs ASTra 0.5.2 or newer. A test program did these steps on copies of the game. Nobody has started the game with a mod from this window yet, so check yours there.

Do you play in the PS3 recomp? Then read [Make and install mods for the PS3 recomp](Make-and-install-mods-for-the-PS3-recomp.md) first.

## What you have at the end

Your changes are in one `.cfbrmod` file. Other people install it with a few clicks and can remove it again.

## Before you start

- Do [Getting started](Getting-started.md) first, and work in a copy of the game.
- Open the game in ASTra.

## Make a mod

1. Choose **Tools > Mods…**, then **My mod project**.
2. Click **New project…**. Enter a name and your name, then click **Create**.
3. Close the window and change the game as usual: a texture, a new uniform part, a team's list.
4. Save. The line at the bottom says "Added 1 change to the mod project …".
5. Open **Tools > Mods…** again. The list shows what your mod replaces and adds.
6. For uniform parts of their own that you made as in [Duplicate a uniform](Duplicate-a-uniform.md), click **Add changes…**. Check the list and click **Add**.

Did you save changes before you had a project? Click **Compare files…**. Choose the changed file first and then its original. ASTra suggests its oldest backup.

To leave something out, select it and click **Remove from project**. Your game stays as it is.

## Share it

1. Fill in the version and a description.
2. Keep the game open in ASTra, the same one that you made the mod with.
3. Click **Export mod…** and choose a place. If ASTra lists something under "Please check:", read it.
4. Share the `.cfbrmod` file, not the project folder.

The file holds each game file that you changed as a whole. If you changed one texture of a jersey, the whole jersey is in it, because that is what the game loads.

Did you make a mod with ASTra 0.5.0 or 0.5.1? Those versions wrote `.astramod` files. Open your project and export it again. ASTra still installs the old files.

## Install a mod

1. Choose **Tools > Mods…**, then **Installed mods**.
2. Click **Install mod…** and choose the `.cfbrmod` file. The list below shows what it changes.
3. Click **Apply…**. ASTra shows what happens to each asset and which files it will write.
4. Close the game, and RPCS3 if you use it. Then click **Apply**.
5. Start the game.

To switch a mod off, clear its check box. To remove it, select it and click **Remove**. Then click **Apply…** again. ASTra puts your old files back.

Do two mods change the same thing? The higher one in the list counts. Use **Move up** and **Move down**.

## If something is wrong

| You see | It means |
|---|---|
| "Other version" | Your game has other files than the maker's. You see this mostly with `.astramod` files. The mod may look wrong. You can allow it with the check box below the list |
| "Overruled" | A mod higher in the list changes the same asset. Move this one above it if you want its version |
| "Open NCAA Football 14 in the Game Library first" | ASTra needs your game to export a mod, because the mod file holds whole files |
| "… brings whole archives of the game" | The mod is made like College Football Revamped. ASTra can only install mods with single files |
| "The team would have 33 helmet parts" | The game has a limit for each team. Remove a part or another mod |
| "… was changed by something else since ASTra put a mod there" | You or another program edited this asset after the mod. Restore the file from a backup, or put your change into a mod of your own |
| Everything is installed, but the game still shows the old menu or picture | The game keeps its own copies of some common files, such as the main menu, in the folder `hdcache`. ASTra doesn't change those yet |
| "qkl_patch.ast has its own copy of this" | The game most likely shows the version from the patch. The maker has to change that one too |
| "ASTra was interrupted while it changed your mods" | Click **Finish** or **Go back** before you play |
