# Change a texture

[All tutorials](README.md)

Checked with ASTra 0.4.1: a test program did the steps in ASTra on a copy of the game and painted a yellow band across the jersey itself. Image programs and copying the file into RPCS3 weren't part of that.

On this page you paint on Air Force's blue home jersey and put it back into the game. A texture is a picture that the game lays over a shape, such as a jersey, a helmet or a wall. The steps are the same for other textures.

## Before you start

- Do [Getting started](Getting-started.md) first. It explains the words archive, entry, working copy, pending change and backup, and how to save.
- Undo the white jersey from that page, or start with a fresh working copy.
- You need an image program that can open and save DDS files, such as GIMP or paint.net. DDS is the kind of picture file the game uses.

## 1. Find the texture

### If it belongs to a team

1. Open the game in ASTra and click **Tools > Teams…**.
2. Click **Browse linked assets**.
3. Open the list that says **Selected school** and choose **All assets**.
4. Click the box that says "Filter name, source or entry" and type `AIRFOR_JERSEY_2009_BLUE_JERSEYBAKED_COL`. For something else, type a part of its name, such as `HELMET`.
5. Click the row, then click **Open in Archive**.

### If it doesn't belong to a team

1. In the "Asset Browser" on the left, click the arrow next to an archive, such as `qkl_boot.ast`.
2. Click the arrow next to **Textures**. Small archives with textures in them have an arrow of their own.
3. Click a name to see its picture.

The box "Search loaded entries by name, type or path…" only searches archives that you have opened with the arrow.

You see the texture. Above it is its size, such as "1024 × 2048  ·  12 levels".

## 2. Write down its format

The game stores most textures in a compressed format, which takes less space. The new picture must have the same format, so you need to know which one it is.

Mipmaps are smaller copies of the same picture in the same file. The game uses them when something is far away. ASTra calls them levels, and the "Detail level" list above the picture shows each one. "Mip 0" is the full size.

1. Click **Settings > Developer Mode**.
2. In the "Detail level" list, choose "Mip 1" and then "Mip 0" again. Now there is more text above the picture.
3. Write down three lines. For the jersey they are "Resolution: 1024x2048", "Format: DXT5" and "Mipmaps: 12".
4. Click **Settings > Developer Mode** again to turn it off.

## 3. Save it as a file

1. In the list on the left, right-click the selected row and choose **Export DDS...**.
2. Choose a folder.
3. In File Explorer, make a copy of the new file and keep it. It is your original.

At the bottom of the window you see "Extracted 1 item to" and your folder.

## 4. Paint on it

1. Open the DDS file in your image program.
2. Paint something large and easy to see, such as a thick yellow line across the chest. On the jersey, the chest is around the words AIR FORCE.
3. Don't change the size of the picture, and don't crop or turn it.
4. Leave the transparent parts as they are. A texture can have an alpha layer, a fourth layer beside red, green and blue. In most programs it looks like transparency, but on this jersey it also holds lines and shapes of the cloth.
5. Export the picture as a DDS file with a new name. Use the format you wrote down, and let the program make new mipmaps.

DXT1, DXT3 and DXT5 are called BC1, BC2 and BC3 in some programs. In GIMP, the settings are called Compression and Mipmaps. In paint.net, choose BC3 (Linear, DXT5) and Generate Mip Maps. We haven't tried these two programs for this page, and the names can differ in your version.

A quick check: in File Explorer, right-click each file and open Properties. The new file must have exactly as many bytes as the one from part 3. The jersey has 2,796,368. If not, the size, format or mipmaps are different, and ASTra will refuse it.

## 5. Put it back

1. In ASTra, right-click the same row and choose **Replace Texture…**.
2. Choose your new file.
3. ASTra asks "Replace this entry in memory? Save to write the archive." Check that the text names your entry, for the jersey 974/5. Then click **Yes**.

You see your picture. Hold down **Hold for original** to see the old one.

4. Open the "Detail level" list and choose "Mip 3". Your change must be there too. If it isn't, the game shows the old picture from far away. Go back to part 4 and let the program make new mipmaps.
5. Click **File > Save**. If ASTra says "Review what this save affects.", click **Save**.

For a moment you see "Saved." and "AST backup created next to qkl_fe2ig.ast." at the bottom.

To see it in the game, copy the archive as in [part 6 of Getting started](Getting-started.md#6-put-the-file-into-the-game). In the PS3 recomp, [just start the game](Your-first-change-in-the-PS3-recomp.md#7-play). Changed textures have only been seen in RPCS3 with the College Football Revamped mod, never on a PS3.

## Which textures you can't put back

| Kind | You can see it | **Export DDS...** | **Replace Texture…** |
| --- | --- | --- | --- |
| Compressed: DXT1, DXT3, DXT5 and similar | Yes | Yes | Yes |
| Grayscale, a picture with only shades of gray. ASTra calls it L8 | Yes | Yes | No |
| 32-bit color, which is not compressed. ASTra calls it RGBA32 | Yes | Yes | No |
| Cube map, six pictures for the six sides of a box, used for reflections | Only the first of the six | Yes, all six | No |
| 16-bit color. Only four are known, all in `qkl_misc.ast`: 1134, 1297, 1298 and 1459 | No | No | No |

ASTra refuses these and changes nothing.

Orange faces are normal. A texture whose name ends in `_CHROMA` holds only the colors. The brightness is in the one next to it, whose name ends in `_S_V`.

## Undo it

### Before you saved

Click **Edit > Undo Archive Edit**.

### After you saved

Click the archive in the list, then **File > Restore Latest Backup…**, then **Yes**. Do this only once, because ASTra also backs up the changed file. This brings back the whole archive, with everything else you changed in it since that backup.

### Only this texture

Do part 5 again with the original file from part 3.

## If it doesn't work

After the first five messages, ASTra also says "The archive has not been changed."

| ASTra says | What to do |
| --- | --- |
| "Select a standard DDS file." | You chose another kind of file, such as a PNG. Export it as DDS. |
| "Expected [1024x2048 DXT5, 12 mip(s)]. Received [1024x2048 DXT5, 1 mip(s)]. Dimensions, FourCC and mip count must match." | Compare the two halves. Here the mipmaps are missing. If the first numbers differ, the picture has another size. FourCC means the format, here DXT5. |
| "Expected one complete 2D block-compressed DDS without extra data. [Details]" | If the details say RGBA32, the picture was saved without compression. If they say Unknown, the program used a newer kind of DDS, such as BC7. Export it again in the format from part 2. |
| "ASTra can export this [grayscale] texture, but cannot replace it." | See the table above. There is no way around it in ASTra yet. |
| "This texture layout is read-only. [Details]" | This is a cube map. See the table above. |
| "Cannot export texture: [reason]" | ASTra can't read this texture. See the table above. |
| "Archive changed while selecting a replacement. Review the entry again." | The archive was changed while you were choosing the file. Click the entry again and repeat part 5. |
| "Finish the save or apply your text draft before replacing an entry." | Wait for the save to finish, or apply the text you changed in another tab. |
| "No pending texture change to compare." | You held **Hold for original**, but the texture is unchanged since the last save. |
| "No loaded entries match. Expand an archive to search its entries." | Click the arrow next to the archive you want to search, then search again. |

### Your picture is in ASTra but not in the game

Check that you changed the texture this uniform uses. Teams often have several jerseys with similar names.

Many helmets are stored twice when College Football Revamped is installed: the old picture in `qkl_fe2ig.ast` and the new one in `qkl_patch.ast`. The game most likely uses the one in `qkl_patch.ast`, so change that one. If your DLC folder has a `qkl_patch.ast.edat`, change it there. The Uniform Editor shows and changes that one first. The helmet can also have another school's name. Louisville's red helmet is called `VATECH_HELMET_2007_RED`.

Then read about the wrong copy of the game in [Getting started](Getting-started.md#the-jersey-is-still-blue-in-the-game).

## What has been seen in the game

- Seen: on December 27, 2026, the home jersey from this page, entry 974/5, turned pink in RPCS3 with the College Football Revamped mod. The number, helmet and pants stayed as they were. After the original file was put back, the blue jersey was back too. The picture was put in with ASTra's command-line program, and its alpha layer was unchanged.
- Tried outside the game: the refusals in the first six rows of the table above are real answers from ASTra for files made that way.
- Not seen yet: a picture from GIMP or paint.net, a changed alpha layer, and anything on a PS3.
