# Getting started

[All tutorials](README.md)

Checked with ASTra 0.4.1: a test program did the steps in ASTra on a copy of the game. Copying the file into RPCS3 and downloading ASTra weren't part of that.

**Do you play in the PS3 recomp?** Then start with [Your first change in the PS3 recomp](Your-first-change-in-the-PS3-recomp.md) instead. It shows the same change with fewer steps.

On this page you put Air Force's white jersey picture on its blue home jersey. You need no image program, and afterward you have done everything once: open the game, find something, change it, save it, see it in the game and undo it.

## Before you start

You need:

- A Windows PC and your own copy of NCAA Football 14 for PS3, as a folder on your hard disk. The folder contains another folder called `PS3_GAME`.
- Free space for a second copy of the game, plus 12 GB. The file you change here is 3.6 GB, and ASTra keeps a full copy of it every time you save.
- RPCS3, if you want to see the result. RPCS3 is a program that runs PS3 games on a PC.

### Install ASTra

1. Open the [ASTra downloads](https://github.com/LtCheeseburger/ASTra-Releases/releases) and download `ASTra-release.zip` from the newest version.
2. Right-click the file and extract all of it to a folder of your own, such as `D:\ASTra`. Don't use `C:\Program Files`, because Windows protects that folder.
3. Open the folder and double-click `ASTra.exe`.

You see a window called "ASTra - Game Library". It says "No games added. Click Add Game to add a game."

### Make a working copy

A working copy is a second copy of the game that you change instead of the real one. If something goes wrong, the game you play is still fine.

1. Close RPCS3.
2. Make a new folder for your work, such as `D:\NCAA work`.
3. Copy the whole game folder into it, the one that contains `PS3_GAME`.
4. Only if you also want to make new uniform parts later: find the folder `dev_hdd0\game\BLUS31159\USRDIR\DLC` of your RPCS3 and copy it into `D:\NCAA work` too. This is the DLC folder. It holds files that were added to the game after its release, and new uniform parts go there.

## 1. Open the game in ASTra

1. Click **Add Game**.
2. Click **Browse...** and choose the game folder in your working copy. Choose the folder that contains `PS3_GAME`, not `PS3_GAME` itself.
3. Click **OK**.
4. ASTra asks "Optional: Select an update/patch directory for this game." This means the DLC folder. If you copied it, click **Yes** and choose the copy. If not, click **No**.
5. Click the game in the list, then click **Open Game Files**. A double-click on the game does the same.

You see the main window. On the left, under "Asset Browser", is a list of the game's archives. An archive is one large file with many smaller files in it, and its name ends in `.ast`. Each file inside an archive is called an entry and has a number.

## 2. Find the white jersey

1. Click **Tools > Teams…**. The first time, ASTra reads all archives. Wait until the list of teams appears.
2. Click **Browse linked assets**.
3. Open the list that says **Selected school** and choose **All assets**.
4. Click the box that says "Filter name, source or entry" and type `AIRFOR_JERSEY_2009_WHITE_JERSEYBAKED_COL`.

   You see one row. Under "Archive" it says `qkl_fe2ig.ast`, and under "Entry" it says `975/5`. This means entry 5 in the small archive that is entry 975.
5. Click the row, then click **Open in Archive**.

You see the white jersey, laid out flat, and its row is selected in the list on the left.

## 3. Save the white jersey as a file

1. Right-click the selected row and choose **Export DDS...**. DDS is the kind of picture file the game uses.
2. Choose a folder that you will find again, such as `D:\NCAA work`.

At the bottom of the window you see "Extracted 1 item to" and your folder. The folder now has the file `AIRFOR_JERSEY_2009_WHITE_JERSEYBAKED_COL.dds`.

## 4. Put it on the blue jersey

1. Do part 2 again, but type `AIRFOR_JERSEY_2009_BLUE_JERSEYBAKED_COL`. This time the entry is `974/5`, and you see the blue jersey.
2. Right-click the selected row and choose **Replace Texture…**.
3. Choose the file you just saved.
4. ASTra asks "Replace this entry in memory? Save to write the archive." Check that the text names entry 974/5, then click **Yes**.

The picture is white now. Hold down **Hold for original** to see the blue one again. The name in the list has turned orange, and under **Changes** at the bottom it says "1 pending". A pending change is one that ASTra remembers but has not written to the file yet.

## 5. Save

1. Click **File > Save**.
2. If ASTra says "Review what this save affects.", click **Save**. It only tells you which teams use what you changed.
3. Wait until the progress bar is gone. The file is large, so this can take minutes on a USB hard disk. Don't turn off the PC.

For a moment you see "Saved." and "AST backup created next to qkl_fe2ig.ast." at the bottom. Then the list on the left is read again.

The backup is a full copy of the file from before you saved. It is in the same folder, `PS3_GAME\USRDIR` in your working copy, and its name ends in `.bak_` with the date and time.

**File > Save All…** is for changes in several open windows. You don't need it here.

## 6. Put the file into the game

*A changed Air Force jersey has only been seen in RPCS3, with the College Football Revamped mod. Nobody has tried a file from ASTra on a PS3.*

### RPCS3

1. Close RPCS3.
2. Find the game folder that RPCS3 uses. Open the folder where `rpcs3.exe` is, and open the file `games.yml` in Notepad. In some versions this file is in the folder `config`. The line that starts with `BLUS31159:` shows the game folder.
3. In File Explorer, open that folder, then `PS3_GAME`, then `USRDIR`.
4. Rename `qkl_fe2ig.ast` to `qkl_fe2ig.ast.original`. This is your way back.
5. Copy `qkl_fe2ig.ast` from `PS3_GAME\USRDIR` in your working copy to this folder.
6. Start the game. Open Team Management, then Edit Rosters, then Air Force. Choose a player and open Bio. Don't save the roster.

You should see a white jersey with blue on the sleeves. Before, it was blue with white.

### PS3

The file goes to the same place: `PS3_GAME\USRDIR` in the game folder that your PS3 starts. Keep the original file there too.

## Undo it

### Before you saved

Click **Edit > Undo Archive Edit**. The menu also shows what it will undo. **File > Revert** throws away everything you haven't saved. ASTra asks "You have unsaved changes. Discard them?" first. Click **Discard**.

### After you saved

1. In the list on the left, under "Base", click `qkl_fe2ig.ast`.
2. Click **File > Restore Latest Backup…**.
3. ASTra asks "Restore the latest backup?" and shows both files. Click **Yes**.

You see "Restored latest backup (current file was backed up)." The list now shows only this archive. To see the whole game again, close the window and double-click the game in the Game Library.

Do this only once. ASTra also backs up the changed file, so the next time you would get the white jersey back.

### In RPCS3

Close RPCS3. Delete `qkl_fe2ig.ast` from its game folder and rename `qkl_fe2ig.ast.original` back to `qkl_fe2ig.ast`.

Backups are never deleted for you. When everything works, you can delete the `.bak_` files in File Explorer.

## If it doesn't work

| ASTra says | What to do |
| --- | --- |
| "This folder does not look like a recognized game root." | Click **Cancel**. Choose the folder that contains `PS3_GAME`, not `PS3_GAME` or `USRDIR`. |
| "Game is not .ast/.bgfa format (or no ASTs were found)." | The folder has no archives. Check that the copy is complete: `PS3_GAME\USRDIR` must contain files such as `qkl_boot.ast`. |
| "[File name] needs a key that ASTra does not have." | Some files in the DLC folder are locked. Click **Cancel** to go on without them. You don't need them on this page. |
| "Choose the source database" | More than one archive has a team list. Keep the suggested one and click **OK**. |
| "The source files changed during scanning. Reopen Teams to rescan." | Another program wrote to the game folder. Close it, then click **Tools > Teams…** again. |
| "Expected [one size]. Received [another size]. Dimensions, FourCC and mip count must match." | You chose a different picture. Choose the file from part 3. Nothing was changed. |
| "The source changed on disk. Export a new copy with Save As or revert." | Another program changed the archive after you opened it. Click **File > Revert**, then **Discard** if ASTra asks about unsaved changes. Then do part 4 again. |
| "Failed to write AST container." | Read the reason below it. Usually the drive is full or the folder is protected. The old file is still there. |

### No row appears in part 2

Your game has other uniforms. Clear the box, choose **Selected school** again, click Air Force on the left and type `JERSEYBAKED_COL`. You can use any two jerseys from that list.

### File > Save is gray

There is nothing to save, or a page with changes you haven't applied is still open. Finish or close that page first.

### File > Restore Latest Backup… is gray

Click the archive in the list first. If you have pending changes, save or undo them before you restore.

### The jersey is still blue in the game

RPCS3 may start another copy of the game than the one you changed. Close it and look at `games.yml` again, as in part 6. Then check that `qkl_fe2ig.ast` in the folder it names has today's date.

### You said No to the DLC folder and need it now

ASTra says you can set it later, but there is no place for that yet. In the Game Library, right-click the game, then click **Remove Game**, then **Yes**. This deletes no game files. Then do part 1 again and click **Yes** in step 4.

## What has been seen in the game

- Seen: on December 27, 2026, a changed picture in this same entry, 974/5, on Air Force's home jersey in RPCS3 with the College Football Revamped mod. After the original file was put back, the blue jersey was back too. That picture was pink, and it was put in with ASTra's command-line program.
- Tried outside the game: the two jersey pictures have the same size and format. ASTra accepted the white one for the blue jersey, and nothing else in that small archive changed.
- Not seen yet: the white picture itself in the game, and anything on a PS3.

Next: [Change a texture](Change-a-texture.md) with your own artwork, or [duplicate a uniform](Duplicate-a-uniform.md).
