# Add a uniform part to the PS3 recomp

[All tutorials](README.md)

Checked with ASTra 0.5.0: the steps in ASTra are the same as in [Duplicate a uniform](Duplicate-a-uniform.md), which a test program did on a copy of the game. Nobody has looked at a new part in the PS3 recomp yet.

## What you have at the end

Air Force has one more helmet. It starts as a copy of an old one, so you can recolor it while the original stays as it is. Any other part and team works the same way.

## Before you start

- Do [Your first change in the PS3 recomp](Your-first-change-in-the-PS3-recomp.md) first. It shows how to open the recomp's files, and what **Disc folder** and **Update folder** in the launcher are.
- ASTra must know the DLC folder. If you clicked **No** to that question, right-click the game in the Game Library, click **Remove Game**, then **Yes**. This deletes no game files. Then add the game again.
- Is the update folder outside the recomp's own folder? Then it is your original, or the one that RPCS3 uses. Copy the whole `BLUS31159` folder to a new place, choose the copy in the launcher, and add the game in ASTra again with the `DLC` folder in the copy.
- Make a backup: in File Explorer, copy the `DLC` folder and name the copy `DLC backup`. Put it outside the recomp's folder.
- Close the game. ASTra 0.5.0 only notices when RPCS3 is running, not the recomp.

## 1. Make the part

1. In ASTra, choose **Game > Uniforms**. If ASTra asks "Choose the source database", keep the suggested one and click **OK**.
2. Choose Air Force and click **OK**. You see a player who wears the uniform.
3. Click **New part from existing…**. You see pictures of the team's helmets.
4. Click the helmet you want to copy.
5. In **Name in game**, type a name, such as `Astra Blue`.
6. In **Use it**, choose **Only add it to the team**.
7. Read the last lines of the window. They say which files ASTra will write, and where.
8. Click **Create part**, then **OK**.
9. Open the list next to **helmet** and choose your new name. It looks exactly like the original.

ASTra wrote two files into the DLC folder, and both are saved already:

- the part itself. Its name ends in `_BIG.ast.edat`.
- the team's uniform list, for Air Force `AIRFOR_Pack0_MixAndMatch.XML.edat`.

Don't rename them. Their lock is tied to the name.

To give the helmet its own colors, go on with [Make a new uniform](Make-a-new-uniform.md).

## 2. See it in the game

**The update folder is inside the recomp's folder `game`:** there is nothing to copy. Click **PLAY**.

**It is anywhere else, for example in `installed`:** the recomp plays from a second copy of the update folder, which it makes only once. So it doesn't see your change yet.

1. Close the game.
2. In File Explorer, open the recomp's folder, then `run`, `dev_hdd0` and `game`.
3. Rename the folder `BLUS31159` to `BLUS31159 old`. This changes nothing in your update folder, and your saves are somewhere else.
4. Click **PLAY**. The recomp makes a new copy first. This takes a minute or two, and the window stays empty meanwhile.
5. When everything works, delete `BLUS31159 old`.

Do this again after every change in the DLC folder.

In the game, choose Air Force and look for the new name among its helmets.

## Undo it

**Right away:** in the Uniform Editor, click the button that starts with **Undo new part**, then **Yes**. ASTra deletes the file and puts the list back. This works only until you close the Uniform Editor or change the part.

**Later:**

1. Close the game and the Uniform Editor.
2. First the list. Is there an `AIRFOR_Pack0_MixAndMatch.XML.edat` in your `DLC backup`? Then copy it back over the one in `DLC`. If not, delete the one in `DLC`.
3. Then delete your part, the new file that ends in `_BIG.ast.edat`.
4. In ASTra, choose **Tools > Refresh Archive View**.
5. If you renamed `BLUS31159` in part 2, do that again.

Keep this order. The other way around, the list names a file that is gone.

## If it doesn't work

| What happens | What to do |
| --- | --- |
| "New parts are saved as DLC files. Open the game together with its DLC folder first." | ASTra doesn't know the DLC folder. See [Before you start](#before-you-start). |
| "All [32 helmet] slots are used." | The team is full. Choose another team, or remove one of your own parts. |
| The new name isn't in the game | Your update folder is outside `game`, and the recomp still uses its old copy. Do part 2 again. |
| The new name isn't in the game, and the launcher lists mods | A mod that is switched on can bring its own list for this team, and that one counts. Switch the mod off and look again. |

More messages, whole uniforms and other ways to undo are in [Duplicate a uniform](Duplicate-a-uniform.md).

## What has been tried

- Seen in RPCS3, with the College Football Revamped mod: a new Air Force helmet, made this way. All original parts were still there.
- Not seen yet: a new part in the PS3 recomp, and a new part in a game without College Football Revamped. If you try it, please [tell us](https://github.com/LtCheeseburger/ASTra-Releases/issues) what you saw.

Next: [Make and install mods for the PS3 recomp](Make-and-install-mods-for-the-PS3-recomp.md).
