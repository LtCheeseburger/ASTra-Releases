# Duplicate a uniform

[All tutorials](README.md)

Checked with ASTra 0.4.1: a test program did the steps in ASTra with Air Force, BYU and Utah, on a copy of the game. Copying the files into RPCS3 and **In place of an existing part** weren't part of that.

New parts have only been seen in the RPCS3 emulator, on a game with the College Football Revamped mod. Nobody has tried them on a real PS3 or on a game without the mod. [More about that](#what-has-been-seen-in-the-game)

## What you have at the end

A copy of one part or of a whole uniform. The original stays as it is. There are three ways:

| Part | You get | Good for |
|---|---|---|
| [A](#a-copy-one-part) | One more helmet, jersey or other part | Recoloring one piece without touching the original |
| [B](#b-copy-a-uniform-that-uses-the-same-parts) | A uniform with a new name that wears the same parts | Mixing parts the team already has |
| [C](#c-copy-a-uniform-with-its-own-parts) | A uniform with a new name and its own parts | A new look, see [Make a new uniform](Make-a-new-uniform.md) |

The example is Air Force. Any other team works the same way, except where the page says so.

## Before you start

- Do [Getting started](Getting-started.md) first. It explains working copy, archive, entry, DLC folder and backup.
- Your working copy needs the DLC folder too, and ASTra has to know it. ASTra asks for it only while you add the game, and calls it **Update/Patch Directory**. If you clicked **No** there, [add the game again](Getting-started.md#you-said-no-to-the-dlc-folder-and-need-it-now). Without this folder ASTra can't make new parts.
- Make a backup of the DLC folder: in File Explorer, copy `D:\NCAA work\DLC` and name the copy `DLC backup`. You need it to undo things later.
- Close the game, and RPCS3 if you use it. The game reads DLC files only when it starts.

## How a uniform is built

- A *part* is one piece of a uniform: helmet, jersey, pants, socks, shoes or gloves. Each part has its own file.
- A *preset* is a complete uniform, such as Home. It has a name and says which six parts belong together.
- The *uniform list* is a small text file. It names all parts and presets of one team.

There are two kinds of teams. Below the team's name, the Uniform Editor shows where the list is:

| You see | The list is | Example |
|---|---|---|
| `qkl_fe2ig.ast` and a number | in the game's main archive. New parts go into an extra list called `Pack0`. | Air Force |
| `…_Pack0_MixAndMatch.XML.edat` | in the DLC folder already. New parts go into that same list. | BYU, with the mod |

An EDAT is a locked PS3 file. ASTra unlocks it when it opens it and locks it again when it saves.

## A. Copy one part

1. In the game window, choose **Game > Uniforms**.
   ASTra may show "Reading new and changed game files…" for a moment. Then a window asks for the team. If ASTra asks "Choose the source database" first, keep the suggested one and click **OK**.
2. Under **Select team**, choose Air Force and click **OK**.
   You see a tab that starts with "Uniform Editor" and a player wearing the uniform.
3. In the list under **PRESETS**, choose the uniform whose helmet you want to copy.
4. Click **New part from existing…**.
   You see the window **New part from an existing one** with pictures of the team's helmets. The helmet of your uniform is already selected.
5. To copy something else, choose another team next to **Copy from**, or another kind of part in the list beside it.
6. Click the picture of the part you want to copy.
7. If a row **Version** appears, several files hold this part and they look different. Choose the one you want by its picture. ASTra puts the one from `qkl_patch.ast` first, or from `qkl_patch.ast.edat` in your DLC folder. That's usually the right one.
8. In **Name in game**, type a name, such as `Astra Blue`.
9. In **Use it**, choose **Only add it to the team**.
10. Leave **File name** as it is, or change the end of it. It has to start with the team's code, here `AIRFOR_`.
11. Read the last lines of the window. They say which files ASTra is about to write and in which folder.
12. Click **Create part**.
    You see a box that starts with "Created" and shows the new file with its folder. Write that down. You need it to put the files into the game and to undo this later.
13. Click **OK**.
    The Uniform Editor opens again by itself. The box tells you to reopen the team, but you don't have to.
14. Open the list next to **helmet** and choose your new name.
    You see your copy on the player. It looks exactly like the original.

Both files are saved already. You don't need **File > Save** here.

Then [see it in the game](#see-it-in-the-game).

## B. Copy a uniform that uses the same parts

The new uniform wears the same parts as the old one. If you recolor one of them later, both uniforms change. For parts of its own, use [C](#c-copy-a-uniform-with-its-own-parts).

1. Open the team as in A, steps 1 and 2.
2. Click **Manage presets and parts…**.
   If a small menu opens, choose the entry that starts with **Main list in**. Your copy goes where the original is.
   If the button is gray, the team's list has a mistake in it and ASTra won't rewrite it. With the mod, that's the case for Utah. Use [C](#c-copy-a-uniform-with-its-own-parts) instead. It also works with such a list.
3. In **Preset**, choose the uniform you want to copy.
4. Click **New from selected…**.
5. Type a name for the copy and click **OK**.
   You see the new name in **Preset**. It comes right after the original.
6. Click **Move up** or **Move down** until it's in the place you want.
7. To give the copy another part, click a row in the table and then **Assign to preset**, then **Yes**. Rows in bold belong to the chosen preset.
8. Save it. The button at the bottom depends on the team:
   - Air Force: click **Apply to archive session**, then choose **File > Save**. If a box titled **Save** appears, read what's affected and click **Save**.
     You see "Saved." at the bottom of the window. ASTra writes the game's large main archive again, so this takes as long as in [Getting started](Getting-started.md#5-save).
   - Teams with their list in the DLC folder: click **Save uniform list**. That's all. It's saved right away, with a backup.

## C. Copy a uniform with its own parts

You make the first part together with the new uniform, then add the others. The example copies the helmet and the jersey. The other four parts work the same way.

### 1. The first part and the new uniform

1. Do A, steps 1 to 8, with the helmet.
2. In **Use it**, choose **In a new preset**.
3. In **New preset name**, type the name of your uniform, such as `Astra Home`.
4. In **Based on preset**, choose the uniform you want to copy.
5. Click **Create part**, then **OK**.
6. In the list under **PRESETS**, choose your new uniform.
   You see it on the player, with your helmet and the other five parts of the original.

### 2. The other parts

1. Click **New part from existing…**.
2. In the list beside the team, choose jersey.
3. Click the jersey you want to copy and type a name in **Name in game**.
4. In **Use it**, choose what fits your team:
   - Air Force: **Only add it to the team**. ASTra also shows **In an existing preset**, but your new uniform isn't in that list. You put the part in below.
   - Teams with their list in the DLC folder: **In an existing preset**, then your uniform in **Preset**. The part is in place right away, so you can skip step 3 below.
5. Click **Create part**, then **OK**.
6. Do the same for every other part you want to have your own copy of.

### 3. Put the parts into the uniform

You only need this for teams like Air Force.

1. Click **Manage presets and parts…** and choose **Added by AIRFOR_Pack0_MixAndMatch.XML.edat**.
   You see the window **Manage presets and uniform parts** with a table.
2. In **Preset**, choose your new uniform.
3. Click the row with your jersey, then **Assign to preset**, then **Yes**.
   You see your jersey in bold. The original jersey is no longer bold, and its column **Used by presets** is empty.
4. Click the row of that original jersey, then **Remove part…**, then **Yes**.
   This only takes out the second listing in `Pack0`. The team keeps the original jersey, because it's in the main list.
5. Do steps 3 and 4 for each of your other parts.
6. Click **Save uniform list**.
   It's saved right away, with a backup.

Why is there a second listing? A uniform in `Pack0` can only use parts that `Pack0` lists itself. So ASTra lists the other five parts there again. Until you remove them, they can show twice in the game's lists.

## See it in the game

Do you play in the PS3 recomp? [See it in the game](Add-a-uniform-part-to-the-PS3-recomp.md#2-see-it-in-the-game) on its own page replaces these steps.

After A and C:

1. Close RPCS3.
2. In File Explorer, open the folder that the "Created" box showed. With the College Football Revamped mod it's `CFBR_DLC_CUSTOM` inside the DLC folder of your working copy.
3. Open the folder with the same name in the RPCS3 you play with. It's inside `dev_hdd0\game\BLUS31159\USRDIR\DLC`.
4. If there is already an `AIRFOR_Pack0_MixAndMatch.XML.edat`, copy it to a new folder first, such as `D:\NCAA work\From RPCS3`. This is your way back. Do this only the first time. Later, the list in RPCS3 is your own.
5. Copy your files from the first folder into the second one:
   - every new file that ends in `_BIG.ast.edat`
   - the list, here `AIRFOR_Pack0_MixAndMatch.XML.edat`
   If File Explorer asks, replace the list.
6. Start the game, choose the team and look for the new name.

After B with Air Force, the change is in `qkl_fe2ig.ast` instead. Put that file into the game as in [Getting started](Getting-started.md#6-put-the-file-into-the-game).

Don't rename your own files. The lock of an EDAT is tied to its name.

## Undo it

### Right after making a part

In the Uniform Editor, click the button that starts with **Undo new part** and then **Yes**. ASTra deletes the file and puts the list back. If you made several parts, it takes back the newest one first.

This only works until you close the Uniform Editor, and only while you haven't changed the part or the list. After that, undo it by hand.

### By hand, everything at once

This is the easiest way. It takes back everything you did to this team's list since you made the backup.

1. Close RPCS3 and the Uniform Editor.
2. First the list. In File Explorer, look into `DLC backup`. Is there an `AIRFOR_Pack0_MixAndMatch.XML.edat` in the folder?
   - No: ASTra made that file. Delete it from the same folder in `DLC`.
   - Yes: copy it from `DLC backup` over the one in `DLC`.
3. Then the parts. In `DLC`, delete your new files, such as `AIRFOR_HELMET_CUSTOM1_BIG.ast.edat`.
4. If you've already copied the files into RPCS3, do the same there. Delete the list. If you kept one in `From RPCS3`, copy it back. Then delete your parts.
5. In ASTra, choose **Tools > Refresh Archive View**. Without this, ASTra may still look for the deleted files.
6. Choose **Game > Uniforms** again.
   You see the team without your parts.

Keep this order: first the list, then the part. The other way round, the list names a file that's gone, and nobody has tried what the game does then.

### By hand, one part of several

Use this if other things in `Pack0` should stay.

1. Close RPCS3.
2. Open the team and click **Manage presets and parts…**. If a menu opens, choose the entry that starts with **Added by**. If there is no such entry, go to [the next section](#by-hand-in-the-list-itself).
3. If the part belongs to a uniform you want to keep, choose that uniform in **Preset**. Click the row of the part it should wear instead, then **Assign to preset**, then **Yes**. If the table has no other part of that kind, click **Add existing part…** first, choose the team's list, then the part.
4. If the whole uniform should go, choose it in **Preset** and click **Delete preset…**, then **Yes**.
5. Click the row of your part, then **Remove part…**, then **Yes**. After step 4, do the same with the second listings of the original parts.
6. Click **Save uniform list**.
7. Close the Uniform Editor. In File Explorer, delete the part's file. Then choose **Tools > Refresh Archive View** in ASTra.
8. If the files are in RPCS3 already, copy the changed list there again. Then delete the part's file there too.

### By hand, in the list itself

ASTra doesn't offer a `Pack0` without any preset in **Manage presets and parts…**. That's the case after [A](#a-copy-one-part) if the list was new. It also doesn't delete the last preset of a list. Then change the text of the list:

1. Close RPCS3 and the Uniform Editor.
2. Choose **Tools > DLC assets…**. If the list there is empty, click **Choose DLC folder…** and choose `D:\NCAA work\DLC`.
3. In **Search by team code, pack or filename**, type `AIRFOR_Pack0`.
4. Click the file, then **Open**.
   You see the list as text.
5. Does the bottom of the window say "Read-only: the text encoding or line endings cannot be preserved."? Then you can't change the text here. That's normal for a list ASTra made. Change a plain copy of it instead:
   - Choose **File > Save As…** and save it as `D:\NCAA work\list.xml`. ASTra says that it "will be saved without encryption." Click **Save unencrypted**.
   - Choose **File > Open…** and open `D:\NCAA work\list.xml`.
6. Find `name="Astra Blue"`, the name you gave the part. Delete everything from the `<part` just before it to the next `</part>`, including both.
7. If you also want to remove a uniform, delete `<officialType name="Astra Home"/>`, and every `<official name="Astra Home"/>`. Delete only these pieces, not the whole line, because other settings can be on the same line. Parts that are listed a second time only for this uniform can go too, each from `<part` to `</part>`.
8. Save the list:
   - If you work in `list.xml`: choose **File > Save As…**, go to the DLC folder, choose `AIRFOR_Pack0_MixAndMatch.XML.edat` and confirm that you want to replace it. You can delete `list.xml` afterwards.
   - If not: choose **File > Save**.
   In the box **EDAT compatibility**, click **Save EDAT**.
9. In File Explorer, delete the part's file. Then choose **Tools > Refresh Archive View** in ASTra.
10. If the files are in RPCS3 already, copy the changed list there again. Then delete the part's file there too.

If no `<part` is left in the list and ASTra made the list, delete the list as well.

### After B with Air Force

- Before **File > Save**: choose **File > Revert**, then click **Discard**.
- After it: open B's window again, choose the copy in **Preset**, click **Delete preset…**, then **Yes**, and save as in step 8. Or use **File > Restore Latest Backup…** as in [Getting started](Getting-started.md#after-you-saved).

## If it doesn't work

| ASTra says | What to do |
|---|---|
| "New parts are saved as DLC files. Open the game together with its DLC folder first." | ASTra doesn't know the DLC folder, or there is no DLC file in it. See [Before you start](#before-you-start). |
| "No uniform list found for this team." | The team has no list ASTra can read. Choose another team next to **Copy from**. |
| "This part's file is not in the open game files." | The list names a part whose file you don't have. Its picture says "File missing". Choose another part. |
| "This part has no textures of its own. The copy shows the same shared textures as the original, so it cannot be recolored separately." | You can make the copy, but it will always look like the original. Click **Cancel** and copy a part that has its own textures. |
| "All [32 helmet] slots are used." | The team is full. With the mod, that's the case for Utah's helmets. Choose **In place of an existing part**, or remove one of your own parts. |
| "Another [helmet] part already has this name." | Choose another **Name in game**. |
| "The game already has a part called [name]." | Change the end of **File name**. |
| "Start the file name with [AIRFOR_]." | Put the team's code back at the start of **File name**. |
| "Use capital letters, digits and underscores in the file name." | Take out spaces, dashes and other signs. |
| "Close the game before changing DLC files, and RPCS3 too if you use it." | Close them, then click **I closed it**. |
| "The uniform list changed. Reopen the team. No part created." | Something else changed the list. Close the Uniform Editor and choose **Game > Uniforms** again. |
| "The source files changed during scanning. Reopen Teams to rescan." | A part's file is gone, but the list on the left still shows it. Choose **Tools > Refresh Archive View**, then **Game > Uniforms** again. |
| "Cannot confirm ownership of [path]." | You saved a change to the part, so ASTra won't delete it for you. Undo it by hand. |
| "The uniform list changed since the part was made. Undo it by hand." | Follow one of the sections by hand above. |
| "Reassign every preset using this part first." | A uniform still wears the part. Give it another one with **Assign to preset**. |
| "Keep at least one preset." | It's the last uniform in this list. Take it out [in the list itself](#by-hand-in-the-list-itself). |
| "This list has incomplete XML, so ASTra will not rewrite it." | The list has a mistake in it. You can still make parts and new uniforms, but not change or remove any. To undo something, use [By hand, everything at once](#by-hand-everything-at-once). |

## What has been seen in the game

All in RPCS3, on a game with the College Football Revamped mod:

- A new Utah sock with its own file.
- A new Air Force helmet from a new `Pack0`. All original parts and uniforms were still there. This is A.
- New uniforms with six own parts for Air Force, Florida, LSU and Ohio State. A test program made them with the same code. Only Ohio State was seen in a match. This is C.

Not seen yet: a uniform copied as in B, a part put in place of another one, a team after undoing, and anything on a real PS3.

Next: [Make a new uniform](Make-a-new-uniform.md), or [change a texture](Change-a-texture.md) first.
