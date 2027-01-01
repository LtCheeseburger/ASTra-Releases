# Make a new uniform

[All tutorials](README.md)

Checked with ASTra 0.4.1: a test program did the steps for the helmet and the jersey in ASTra, on a copy of the game. Copying the files into RPCS3 and the other four parts weren't part of that.

Uniforms with new colors have been seen in the RPCS3 emulator, on a game with the College Football Revamped mod. Helmet finishes, number switches and moved lettering haven't been seen in the game at all. Nobody has tried any of this on a real PS3 or on a game without the mod. [More about that](#what-has-been-seen-in-the-game)

## What you have at the end

A new Air Force uniform with its own name, its own helmet and its own jersey. The original uniforms stay as they are. The [other four parts](#the-other-four-parts) work the same way.

## Before you start

- Do [Getting started](Getting-started.md) first, then read [Duplicate a uniform](Duplicate-a-uniform.md). You need everything from its part [Before you start](Duplicate-a-uniform.md#before-you-start), including the DLC folder and `DLC backup`.
- Close RPCS3.
- For your own logo you need a PNG picture with a transparent background, at most 4096 pixels wide and high.

Each part has its own file, and changes can wait in only one file at a time. So every part is one round:

1. Change the part.
2. Close the Uniform Editor and save.
3. Open the Uniform Editor again for the next part.

## 1. Make your own parts

Follow [Copy a uniform with its own parts](Duplicate-a-uniform.md#c-copy-a-uniform-with-its-own-parts) for the helmet and the jersey. In this example the uniform is called `Astra Home`, the helmet `Astra Blue` and the jersey `Astra Blue Home`.

Don't skip this. If you change an original part, every uniform that uses it changes too.

## 2. First round: the helmet

### Color

1. Choose **Game > Uniforms**, then Air Force under **Select team**, then click **OK**.
2. In the list under **PRESETS**, choose `Astra Home`.
   You see your uniform on the player. It still looks like the original.
3. Click **Recolor part…**.
   You see the window **Recolor uniform part** with two pictures, **Current** and **Preview**.
4. In **Equipment**, choose helmet.
5. Look at **Part**. It has to show `Astra Blue`. If it doesn't, choose it.
6. If **Texture** says "Select source…", choose an entry. The file is shown below it. It has to be your own file, such as `AIRFOR_HELMET_CUSTOM1_BIG.ast.edat`.
7. Turn on **Replace matching colors only**. Without it, the new color covers the whole picture, logos included.
8. In the picture **Current**, click the color you want to replace. Air Force's helmet is white, so click a white place.
   You see its number next to **Match**.
9. To protect a logo, drag a box around it in the same picture. **Clear protection** removes all boxes.
10. Click **Choose color…** and choose the new color. You can also type it, such as `#2463eb`.
11. Set **Strength**. At 100% you get exactly the new color, with less you still see the old one.
    You see the result in **Preview**. If too much or too little changes, change **Tolerance**.
12. Click **Stage color**.
    You see "Color staged. Use File > Save in the archive window." and the new color on the player. The archive window is the game window you're already in. Don't save yet.

If ASTra asks "Edit source texture?", look at the file name in the question. If it isn't your own file, click **No** and check **Part** again.

### Your own logo

Skip this if you only want another color.

1. In the list above **Customize Uniform…**, choose helmet.
2. Click **Customize Uniform…**.
   You see a tab that starts with "Customize Uniform", with your player in the middle.
3. Turn off **Full kit** below the player.
   You see only the helmet, and much larger.
4. Open the tab **Decals** and click **Import PNG**. Choose your picture.
5. Click **Left** below the helmet to see its side. Then click the place where the logo should go. If nothing moves, you clicked beside the helmet.
6. Set the size with **Scale** and turn it with **Rotation**.
7. Click **Right** to see the other side. If the logo should be there too, click **Duplicate** and then the place on that side. If it's the wrong way round, turn on **Flip X**.
8. Click **Apply Texture Changes**, then **Yes**.
   You see "Texture staged. File > Save commits the archive."

After this, the logo is part of the helmet's picture. If you may want to move it later, click **Save project** as well and keep that file.

### Finish

1. In the same tab, open **Options**. If you skipped the logo, first do its steps 1 and 2.
2. In **Right side shine**, choose Gloss, Satin, Metallic or Chrome. The left side changes with it as long as **Change left and right together** is on.
3. For a dull helmet, turn on **Matte finish** instead. It covers both sides and dulls any shine.
4. Click **Apply Material Changes**, then **Yes**.
   You see "Material staged. File > Save commits the archive."

If an option is gray, this helmet doesn't have it. Hold the mouse over it to read why. More than half of the helmets we looked at have no matte setting. To get one, copy a helmet that has it.

ASTra's preview of the finish is only close to the game. Satin is an estimate.

### Check and save

1. Click **Back to Presets**.
2. Look at the player from all sides with **Front**, **Left**, **Right** and **Back**.
3. Click **Close Uniform Editor**.
   Everything you applied stays. If ASTra asks about edits you haven't applied, click **Cancel** and apply them first.
4. Choose **File > Save**.
   **Save** is gray as long as the Uniform Editor is open after **Customize Uniform…**. That's why you close it first.
5. In the box **EDAT compatibility**, click **Save EDAT**. The box says that a saved file no longer has Sony's signature. RPCS3 has loaded such files.
6. If a box titled **Save** appears, check that it shows only your helmet's file, then click **Save**.
   You see "Saved." at the bottom of the window. ASTra keeps a backup of the file from before, next to it.

## 3. Second round: the jersey

1. Open the Uniform Editor again: **Game > Uniforms**, Air Force, **OK**, then `Astra Home` under **PRESETS**.
   You see your new helmet. Its small picture in the list can look as if parts of the logo were missing. The player shows it right.
2. Do the steps under [Color](#color) again, with jersey in **Equipment** and `Astra Blue Home` in **Part**.

### Numbers and name

1. In the list above **Customize Uniform…**, choose jersey and click **Customize Uniform…**.
2. To see other digits, type a number and a name in the two fields below the player. This only changes the preview.
3. Open the tab **Options**. Turn these on or off:
   - **Left shoulder number** and **Right shoulder number**
   - **Left sleeve number** and **Right sleeve number**
   - **Player name on the back**
4. To move a number or change its size, open the tab **Lettering**. Choose the place in the list at the top, such as Back Number, and click **View region**.
5. Turn on **Update all body types**. Otherwise only one of the game's four body types changes.
6. Change **Horizontal position**, **Vertical position**, **Width (%)** or **Height (%)**. **Reset placement** takes it back.
7. Click **Apply Material Changes**, then **Yes**.

Front and back numbers can't be switched off. A number that is painted into the jersey's picture always stays.

The color of the numbers is in a picture of its own, inside the same jersey file. [Change a texture](Change-a-texture.md) shows how to change it.

### Save

Do the steps under [Check and save](#check-and-save) again. This time it's the jersey's file.

## 4. See it in the game

Follow [See it in the game](Duplicate-a-uniform.md#see-it-in-the-game) in Duplicate a uniform. These are the files:

- `AIRFOR_HELMET_CUSTOM1_BIG.ast.edat`
- `AIRFOR_JERSEY_CUSTOM1_BIG.ast.edat`
- `AIRFOR_Pack0_MixAndMatch.XML.edat`

Then start the game, choose Air Force and then `Astra Home`.

Your files may have other names. The box after **Create part** showed them.

If you change a part again later, copy only that part's file again. The list stays the same.

## The other four parts

Make your own copy of each part first, as in step 1. Then every part is a round of its own: change it, close the Uniform Editor, save, open it again.

| Part | How to change it | What's different |
|---|---|---|
| Pants | **Recolor part…** or **Customize Uniform…** | No options for numbers or finish. |
| Socks | **Recolor part…** | They aren't in **Customize Uniform…**. |
| Shoes | **Recolor part…** | Many shoes have no colors of their own and can't be recolored. For those, the Uniform Editor says "shoes use a texture that many schools share". Copy a pair without that note. In v0.4.2 and older, copy a pair whose picture shows its own colors. Some pairs have a second picture for higher shoes, called Midcut in **Texture**. Recolor both. A team can have only 8 pairs. |
| Gloves | **Recolor part…** | **Glove celebration…** sets the hand sign players make with them. ASTra can't preview it, and it hasn't been seen in the game. |

## Undo it

- A step in **Customize Uniform…** that you haven't applied: click **Undo** there.
- Something you applied but didn't save: in the game window, choose **Edit** and then the entry that starts with **Undo Archive Edit**. To drop everything you haven't saved, close the Uniform Editor, choose **File > Revert** and click **Discard**.
- Something you saved:
  1. Close RPCS3 and the Uniform Editor.
  2. In the list on the left, open "Update/Patch", then the folder, such as `CFBR_DLC_CUSTOM`. Click the part's file, such as `AIRFOR_HELMET_CUSTOM1_BIG.ast.edat`. ASTra may show another name first and the name of the file in brackets. If the file isn't there, choose **Tools > Refresh Archive View** first.
  3. Choose **File > Restore Latest Backup…**, then click **Yes**.
     You see "Restored latest backup (current file was backed up)." The window now shows only this file. Close it and double-click the game in the Game Library to see the whole game again.

  This takes back one save. Do it only once, because ASTra backs up the changed file too. For an older version, look in File Explorer: next to the part there is a file ending in `.bak_` with date and time for every save. Delete the part's file and rename the backup you want to exactly the old name.
- The whole uniform: see [Undo it](Duplicate-a-uniform.md#undo-it) in Duplicate a uniform. **Undo new part** no longer works once you've saved a change to the part, so do it by hand.

## If it doesn't work

| ASTra says | What to do |
|---|---|
| "Save or revert the pending changes in [file] before editing another archive." | You changed a second part before saving the first. Close the Uniform Editor, choose **File > Save**, and open it again. |
| "Archive changed on disk. Preserve your drafts and rescan Teams before staging." | You saved, or the file changed in another way. Close the Uniform Editor and choose **Game > Uniforms** again. |
| "No local color map found. Shared textures cannot be recolored independently. Choose a part with its own texture." | This part has no colors of its own. Copy another one. |
| "Choose the exact source file before staging." | Several files hold this part. Choose your own file in **Texture**. |
| "No pixels changed. Click a color in the current map or adjust tolerance." | Click the color in **Current** again, or raise **Tolerance**. |
| "No visible change. Choose another color or increase the strength." | Raise **Strength**, or choose a color that differs more. |
| "Recoloring requires a DXT1 or DXT5 map." | The part's picture has a format this window can't change. See [Change a texture](Change-a-texture.md). |
| "Use artwork up to 4096 pixels per side." | Make your PNG smaller. |
| "No texture resolved for this part." | ASTra can't find the part's file. Check that it's still in the DLC folder. |
| "This helmet's material has no matte setting. Copy a helmet that has one." | Do what it says, or use the shine settings. |
| "Discard uniform or animation edits you haven't applied? Changes you applied stay and wait for File > Save." | Something isn't applied yet. Click **Cancel** and apply it, or click **Discard** if you don't want it. The X on the tab also asks when you've applied everything. Then click **Discard**. |
| "The source changed on disk. Export a new copy with Save As or revert." | Another program changed the file. Choose **File > Revert** and do this round again. |

**File > Save** is gray: close the Uniform Editor. If it's still gray, nothing is waiting to be saved.

The game doesn't show your uniform: check that both the parts and the list are in the game's DLC folder, that the names are exactly the same, and that you restarted the game.

## What has been seen in the game

All in RPCS3, on a game with the College Football Revamped mod:

- New uniforms with six recolored parts of their own for Air Force, Florida, LSU and Ohio State. A test program made them with the same code. Only Ohio State was seen in a match. Stripes, decals, numbers and lettering were still there.
- An Air Force jersey with a changed texture, and the original after restoring it.

Not seen yet: every helmet finish, switching numbers and names on or off, moved lettering, glove celebrations, and anything on a real PS3.

Next: [Make a new AST](Make-a-new-AST.md)
