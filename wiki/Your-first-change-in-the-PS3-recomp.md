# Your first change in the PS3 recomp

[All tutorials](README.md)

This page is for the [PS3 recomp of NCAA Football 14](https://github.com/LtCheeseburger/NCAAFootball14-PS3Recomp), the Windows version that you make from your own copy of the PS3 game. Do you play in RPCS3 or on a PS3? Then start with [Getting started](Getting-started.md).

This page needs ASTra 0.5.1 or newer, which finds the recomp by itself. A test program did parts 3 to 6 and the undo in ASTra, on real game files in the recomp's folders. Nobody has looked at the result in the recomp yet.

## What you have at the end

Air Force's home jersey is white instead of blue. You know how to open the recomp's game files, find something, change it, save it, play with it and undo it. You need no image program.

## Before you start

- The recomp is set up, and you have started the game once.
- College Football Revamped is in the recomp's game files. ASTra 0.5.4 and newer don't open a recomp without it. Did you choose **Play without it** in the launcher? Then click **Add College Football Revamped…** there and choose `cfbr-v21.cfbrmod`. This needs ModTest-Alpha-2 or a newer version of the recomp.
- The drive with the game files has 12 GB of free space. The file you change is 3.6 GB, and ASTra keeps a full copy of it every time you save.

## 1. Find the game files

Start `NCAA14-Launcher.exe`. Two lines show the folders that your game reads:

- **Disc folder** has the main game files. You change this folder on this page.
- **Update folder** has the update. Inside it, `USRDIR\DLC` is the DLC folder. New uniform parts go there.

Where is the disc folder?

| The disc folder is | What to do |
| --- | --- |
| inside the recomp's own folder, for example in `game` or `installed` | Nothing. This is a copy that belongs to the recomp, and ASTra may change it. Keep the folders you gave to the setup, because they are your originals. |
| anywhere else | This is your original, or the folder that RPCS3 uses. Copy the whole folder to a new place, such as `D:\NCAA work\disc`. In the launcher, click **Choose…** next to **Disc folder** and choose the copy. |

Did you choose another folder? Then start the game once from the launcher, so that the launcher remembers it.

## 2. Get ASTra

1. Open the [ASTra downloads](https://github.com/LtCheeseburger/ASTra-Releases/releases/latest) and download `ASTra-release.zip`.
2. Right-click the file and extract all of it to a folder of your own, such as `D:\ASTra`. Don't use `C:\Program Files`, because Windows protects that folder.
3. Double-click `ASTra.exe` in that folder.

You see a window called "ASTra - Game Library".

## 3. Open the game in ASTra

1. Close the game if it is running.
2. Wait a moment. When no game is in the list yet, ASTra looks for the recomp by itself and shows the folder it found. If it says "keep a copy", look at the table in part 1 again. Then click **Add This Game**.
3. If nothing appears, or ASTra found several, click **Add Game**. Choose the right one in the list at the top, or click **Browse...** and choose the folder that contains `ncaa14.exe`. Then click **OK**.
4. Click the game in the list, then click **Open Game Files**.

ASTra takes the disc folder and the update folder from the launcher. You don't have to choose them.

You see the main window. The list on the left shows the game's archives. An archive is one large file with many smaller files in it, and its name ends in `.ast`. Each file inside is called an entry and has a number.

## 4. Save the white jersey as a file

1. Click **Tools > Teams…**. The first time, ASTra may read the archives for a while.
2. Click **Browse linked assets**.
3. Open the list that says **Selected school** and choose **All assets**.
4. Click the box that says "Filter name, source or entry" and type `AIRFOR_JERSEY_2009_WHITE_JERSEYBAKED_COL`.

   You see one row. Its entry is `975/5`, which means entry 5 in the small archive that is entry 975.
5. Click the row, then click **Open in Archive**. You see the white jersey, laid out flat.
6. On the left, right-click the selected row and choose **Export DDS...**. Choose a folder that you will find again, such as `D:\NCAA work`.

## 5. Put it on the blue jersey

1. Do steps 1 to 5 of part 4 again, but type `AIRFOR_JERSEY_2009_BLUE_JERSEYBAKED_COL`. This time the entry is `974/5`, and you see the blue jersey.
2. Right-click the selected row and choose **Replace Texture…**.
3. Choose the file you just saved.
4. ASTra asks "Replace this entry in memory? Save to write the archive." Click **Yes**.

The picture is white now. Hold down **Hold for original** to see the blue one again.

## 6. Save

1. Click **File > Save**.
2. ASTra says "Review what this save affects." Click **Save**.
3. Wait until the progress bar is gone. On a USB hard disk this can take minutes.

At the bottom you see "Saved." and "AST backup created next to qkl_fe2ig.ast." The backup is the file from before you saved. It is in the same folder, and its name ends in `.bak_` with the date and time.

## 7. Play

You don't copy anything. The recomp reads the file that ASTra just saved.

1. In the launcher, click **PLAY**.
2. Open Team Management, then Edit Rosters, then Air Force.
3. Choose a player and open Bio. Don't save the roster.

You should see a white jersey with blue on the sleeves.

## Undo it

**Before you saved:** click **Edit > Undo Archive Edit**.

**After you saved:**

1. Close the game.
2. In ASTra, click `qkl_fe2ig.ast` in the list on the left.
3. Click **File > Restore Latest Backup…**, then **Yes**.

Do this only once. ASTra also backs up the changed file, so the next time you would get the white jersey back.

Backups are never deleted for you. When everything works, you can delete the `.bak_` files in File Explorer.

## If it doesn't work

| What happens | What to do |
| --- | --- |
| "This folder does not look like a recognized game root." | You chose the wrong folder. Click **Cancel** and choose the one that contains `ncaa14.exe`. |
| "This is the PS3 recomp of NCAA Football 14, but it has no game files yet." | Start `NCAA14-Launcher.exe`, choose your game folders and start the game once. Then add the game again. |
| "ASTra works with the PS3 recomp only when College Football Revamped is in its game files" | Close ASTra. In the launcher, click **Add College Football Revamped…** and choose `cfbr-v21.cfbrmod`. If the button isn't there, [update the recomp](https://github.com/LtCheeseburger/NCAAFootball14-PS3Recomp/blob/main/wiki/Update-the-recomp.md) first. |
| "The recomp was stopped while it put College Football Revamped over the game files." | Start the launcher and click **CONTINUE**. |
| No row appears in part 4 | Your game has other uniforms. Clear the box, choose **Selected school** again, click Air Force on the left and type `JERSEYBAKED_COL`. Take any two jerseys from that list. |
| "[File name] needs a key that ASTra does not have." | Some files in the DLC folder are locked. Click **Cancel** to go on without them. |
| The jersey is still blue in the game | Look at the line **Disc folder** again. Did it change after you added the game in ASTra? Then add the game again. Also check that `PS3_GAME\USRDIR\qkl_fe2ig.ast` in it has today's date. |
| The jersey is still blue, and the launcher lists mods | A mod that is switched on comes before the game's own files. Switch it off in the launcher and look again. |
| ASTra can't save because the file is in use | The game is still running. Close it and save again. |
| Your changes are gone | You ran the setup again or installed a mod in the launcher, and the disc folder is a new one now. So keep bigger changes [as a mod](Make-and-install-mods-for-the-PS3-recomp.md). |

Other messages are explained in [Getting started](Getting-started.md#if-it-doesnt-work).

## What has been tried

- Tried in ASTra: every step in ASTra, with real game files in the folders `game\disc` and `game\dev_hdd0` of a recomp.
- Seen in RPCS3: a changed picture in this same entry, with the College Football Revamped mod.
- Not seen yet: a file from ASTra in the PS3 recomp. If you try it, please [tell us](https://github.com/LtCheeseburger/ASTra-Releases/issues) what you saw.

Next: [Add a uniform part to the PS3 recomp](Add-a-uniform-part-to-the-PS3-recomp.md), or [change a texture](Change-a-texture.md) with your own artwork.
