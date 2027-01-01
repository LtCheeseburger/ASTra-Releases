# Make a new AST

[All tutorials](README.md)

Checked with ASTra 0.4.1: a test program did the steps in ASTra, on a copy of the game. Copying the files into RPCS3 wasn't part of that.

New files like this have only been seen in the RPCS3 emulator, on a game with the College Football Revamped mod. Nobody has tried them on a real PS3 or on a game without the mod. [More about that](#what-has-been-seen-in-the-game)

ASTra makes a new AST from a uniform part that already exists. It can't make one from nothing, and it can't make new files for anything other than uniform parts.

## What you have at the end

Two files in the DLC folder:

- `AIRFOR_HELMET_CUSTOM1_BIG.ast.edat`: a new helmet for Air Force, in an AST of its own.
- `AIRFOR_Pack0_MixAndMatch.XML.edat`: the list that tells the game about it.

You also know what each file does, where it goes and how to take it out again.

## Do you need a new file?

An AST is a container the game keeps its pictures, models and lists in. [Getting started](Getting-started.md) explains it.

| You want to… | New file? | Go to |
|---|---|---|
| add a part and keep the original | Yes | This page |
| change a part for only one uniform or one team | Yes, a copy | This page |
| change a part everywhere it's used | No | [Make a new uniform](Make-a-new-uniform.md), without its first step |
| put existing parts together into a new uniform | No | [Duplicate a uniform](Duplicate-a-uniform.md#b-copy-a-uniform-that-uses-the-same-parts) |
| change a picture that isn't part of a uniform | No | [Change a texture](Change-a-texture.md) |

A new file has one big advantage: the game's main archive stays as it is. To take your work out, you only need the two files above.

## What's in the two files

An EDAT is a locked PS3 file. ASTra unlocks it when it opens it and locks it again when it saves. Both new files are EDATs, like the other files in the DLC folder.

### The part

`AIRFOR_HELMET_CUSTOM1_BIG.ast.edat` holds everything that belongs to one part:

- one entry that describes the material, such as how much it shines
- the pictures of the part. Their names usually start with the name of the part, here `AIRFOR_HELMET_CUSTOM1`.

The file is named after the part:

| Piece | Here | Meaning |
|---|---|---|
| Team code | `AIRFOR` | The game's short name for the team. It has to come first. |
| Your name | `HELMET_CUSTOM1` | Only letters, digits and `_`. ASTra makes all letters capital. |
| End | `_BIG.ast.edat` | Always the same. ASTra adds it. |

### The list

`Pack0` is a short text. It says which parts and uniforms the team has in addition to its main list. For one new helmet it looks like this:

```xml
<part name="Astra Blue" type="helmet">
  <bigfile name="AIRFOR_HELMET_CUSTOM1_big"/>
  <scene name="AIRFOR_HELMET_CUSTOM1"/>
</part>
```

- `part name` is the name you see in the game.
- `bigfile` is the file, without `.ast.edat`.
- `scene` is the name of the part inside that file.

All three have to fit together. That's why it's best to let ASTra write both files.

Some teams, such as Utah with the mod, keep their whole list in this file. For those teams, ASTra adds your part to the list that's there.

## Before you start

- Do [Getting started](Getting-started.md) first. You also need everything from [Before you start](Duplicate-a-uniform.md#before-you-start) in Duplicate a uniform, including the DLC folder and `DLC backup`.
- There has to be at least one DLC file in the DLC folder. ASTra takes the beginning of the file from it, because it can't make that part itself.
- Close RPCS3.

## Make the file

1. Choose **Game > Uniforms**, then Air Force under **Select team**, then click **OK**.
2. Click **New part from existing…**.
   You see the window **New part from an existing one**.
3. Click the picture of the helmet you want to start from. It can also come from another team: choose the team next to **Copy from** first.
4. In **Name in game**, type `Astra Blue`.
5. In **Use it**, choose what should happen with the part:
   - **Only add it to the team**: one more helmet to choose from. This is the smallest change.
   - **In a new preset**: a new uniform that wears it. A preset is a complete uniform.
   - **In an existing preset** or **In place of an existing part**: a uniform you already have wears it. For teams like Air Force, this changes the main list in `qkl_fe2ig.ast`, not `Pack0`.
6. In **File name**, keep `AIRFOR_HELMET_CUSTOM1` or type your own name after `AIRFOR_`.
7. Read the last lines of the window. They say which two files ASTra writes and in which folder. If it's the wrong folder, click **Cancel** and check the DLC folder.
8. Click **Create part**.
   You see a box that starts with "Created". It shows the new file and the list.
9. Write down the folder and both names, then click **OK**.

Both files are saved now. If you chose **In an existing preset** or **In place of an existing part** for a team like Air Force, choose **File > Save** as well. Until then, no list names your new file.

ASTra chooses the folder: the one that already has the team's list. If there is none, it takes `CFBR_DLC_CUSTOM`, and without that the folder with the most EDAT files.

## Check both files

1. Choose **Tools > DLC assets…**.
2. If the list is empty, click **Choose DLC folder…** and choose `D:\NCAA work\DLC`.
3. In **Search by team code, pack or filename**, type `AIRFOR`.
   You see both files. In the column **Status**, the part says "EDAT archive" and the list says "EDAT XML".
4. Click the list, here `AIRFOR_Pack0_MixAndMatch.XML.edat`, then **Open**.
   You see the text with your part in it. The bottom of the window may say "Read-only: the text encoding or line endings cannot be preserved." That's normal. Close the window without changing anything.
5. Open **Tools > DLC assets…** again, click the part and then **Open**.
   A new window opens. The list on the left shows only your file.
6. Click the arrow in front of its name.
   You see the pictures and the material inside your new AST.

To change how it looks, go on with [Make a new uniform](Make-a-new-uniform.md#2-first-round-the-helmet).

## Put it into the game

The game needs both files. Without the list it doesn't know the part, and without the part the list names a file that isn't there.

Do you play in the PS3 recomp? [See it in the game](Add-a-uniform-part-to-the-PS3-recomp.md#2-see-it-in-the-game) on its own page replaces these steps.

### RPCS3

1. Close RPCS3.
2. In File Explorer, open the DLC folder of the game you play, then the folder with the same name as in your working copy. With the College Football Revamped mod that's:
   `dev_hdd0\game\BLUS31159\USRDIR\DLC\CFBR_DLC_CUSTOM`
3. If there is already an `AIRFOR_Pack0_MixAndMatch.XML.edat`, copy it to a new folder first, such as `D:\NCAA work\From RPCS3`. This is your way back. Do this only the first time. Later, the list in RPCS3 is your own.
4. Copy both files from your working copy into this folder. If File Explorer asks, replace the list.
5. Start the game, choose Air Force and look for your part.

`BLUS31159` is the number of the American version. Other versions have another number, and nobody has tried them.

### PS3

Nobody has tried this. The files should go into the game's DLC folder there too, under `game/BLUS31159/USRDIR/DLC`. But ASTra can't make Sony's signature for a file it saves, so a PS3 without changed system software may refuse it.

## Rename the file

Don't rename it in File Explorer. The lock is tied to the name, and the list and the entries inside use the name too. If you want another name, undo the part and make it again with the name you want.

## Undo it

If the Uniform Editor is still open, click the button that starts with **Undo new part**, then **Yes**. That deletes the file and puts the list back.

Later, by hand, in this order:

1. Close RPCS3 and the Uniform Editor.
2. First the list. In File Explorer, look for `AIRFOR_Pack0_MixAndMatch.XML.edat` in `DLC backup`:
   - It isn't there, and you've made nothing else for this team: delete the list from the same folder in `DLC`.
   - It's there, and you've changed nothing else in it: copy it from `DLC backup` over the new one.
   - You want to keep other changes in it: take only your part out of the list. Follow [By hand, in the list itself](Duplicate-a-uniform.md#by-hand-in-the-list-itself) in Duplicate a uniform, steps 2 to 8.
3. Then the part. Delete `AIRFOR_HELMET_CUSTOM1_BIG.ast.edat`. In ASTra, choose **Tools > Refresh Archive View**.
4. If you've already copied the files into RPCS3, do the same there. Delete the list. If you kept one in `From RPCS3`, copy it back. Then delete the part.

The order matters. If you delete the part first, the list names a file that's gone, and nobody has tried what the game does then.

If you chose **In an existing preset** or **In place of an existing part** for a team like Air Force, there is nothing to take out of `Pack0`. Click `qkl_fe2ig.ast` in the list on the left and choose **File > Restore Latest Backup…** instead, then delete the part. If you haven't saved yet, choose **File > Revert** and click **Discard**. In this case **Undo new part** only changes the list, so you always delete the part yourself.

## If it doesn't work

| ASTra says | What to do |
|---|---|
| "New parts are saved as DLC files. Open the game together with its DLC folder first." | ASTra doesn't know the DLC folder, or it's empty. See [Before you start](Duplicate-a-uniform.md#before-you-start) in Duplicate a uniform. |
| "Use capital letters, digits and underscores in the file name." | Take out spaces, dashes and other signs. |
| "Start the file name with [AIRFOR_]." | Put the team's code back at the start of **File name**. |
| "The game already has a part called [name]." | Change the end of **File name**. |
| "This archive holds several scenes. Choose a single uniform part." | This file holds more than one part. Start from another one. |
| "These textures are not named after the part, so the copy keeps their names. The game may treat them as shared with the original:" | You can go on. If you change one of these pictures, the original may change with it. |
| "Another save is unfinished. Restart ASTra to review it first. No part created." | Close ASTra and start it again. It shows what was left over. |
| "The new part failed validation." | ASTra checked its own work and found a mistake. No list was changed. Start from another part. |
| "A new uniform part is missing. Put the file back or undo the list change." | You deleted the part before saving the list. Choose **File > Revert**, or put the file back. |
| "The source files changed during scanning. Reopen Teams to rescan." | A part's file is gone, but the list on the left still shows it. Choose **Tools > Refresh Archive View**, then **Game > Uniforms** again. |
| "The uniform list uses this part, but its file is gone. Put the file back, or [remove it from the list]." | Click **Remove from the list** in the same window. |

**Unfinished parts** in the Uniform Editor: a button that starts with these words only appears if a new file has no place in a list. Click it, then choose **Add to the uniform list** or **Delete the file…**.

**Status** says "Key needed": ASTra can't open this file. It isn't one of yours. You can use every other file.

The part doesn't show in the game: check that both files are in the same DLC folder, that nobody renamed them, and that you restarted the game.

## What has been seen in the game

All in RPCS3, on a game with the College Football Revamped mod:

- A new Utah sock in its own file, with a changed list. No other file had to change.
- A new Air Force helmet in its own file, with a new small `Pack0`. All original parts were still there.
- 24 new files for four teams, six for each. The game opened all of them.

Not seen yet: what the game does when the list names a missing file, teams whose list ASTra can't find, other versions of the game, and a real PS3.
