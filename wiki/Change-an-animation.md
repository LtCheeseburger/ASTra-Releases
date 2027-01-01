# Change an animation

[All tutorials](README.md)

This needs ASTra 0.5.0-beta.1 or newer. A test program did these steps with the real window on a copy of the game. Nobody has seen a changed animation in the game yet, so keep your first one simple and easy to spot.

## What you have at the end

A copy of one game file, in which a player moves differently than in the original. Your original file is unchanged.

## Before you start

- Do [Getting started](Getting-started.md) first, and work in a copy of the game.
- You need the .NET 9 runtime. Without it the list of animations stays empty.

## Steps

1. Click **Animations** on the left and choose a team. Wait until the list is complete.
2. Search for an animation, select it and click **Load native clip**. Choose one with the note "Edits can be saved".
3. Play it once, so that you know what the original looks like.

To change a joint:

4. Open the **Edit motion** tab. Choose a joint in the list, for example `LeftArm.q`, and go to the key you want to change.
5. Change **X**, **Y** and **Z**, or drag the colored rings on the player.
6. Click **Blend outwards**. The keys around it now lead up to your change, so that the player doesn't jerk.

To change where the player runs:

7. Open the **Path** tab. You see the run from above, with one point for each key.
8. Choose what moves along under **Also move**. Start with **the points around it**.
9. Drag a point. The dashed line shows the original. **Undo** takes back one step, **Reset path** takes back everything.

To save:

10. Open the **Save** tab and click **Validate**. ASTra packs the animation, reads it again and says how closely it holds your edit. The picture now shows the saved version.
11. Click **Stage**, then **Save As copy…**. Choose a folder outside your game and a new name.
12. Put the copy into your test game under the original's name. [Getting started](Getting-started.md) shows how.

## Good to know

- **The same animation can be in up to three files**, `qkl_boot.ast`, `qkl_fe2ig.ast` and `qkl_stream.ast`. Nobody knows yet which one the game uses. If you see no change, change it in all three.
- **The start of the path can't be moved.** The game decides where a player starts.
- **The legs keep their steps.** If you make a path much longer, the feet slide.
- **Edit motion** and **Path** share one list of undo steps.
- **Save project…** on the **Edit motion** tab keeps your edits in a small file, so that you can go on later.

## If something is wrong

| You see | It means |
|---|---|
| "Preview only. …" | This page can't save the clip. **Edit in Field Editor** may be able to |
| "This clip can't hold a path that goes so far." | The clip stores positions in a small range. Move the point less, or choose another clip |
| "… holds one turn for the whole clip" | The joint doesn't move in this clip. A change applies to every key |
| "That is more than usual" | Packing moved something more than in nearly all measured edits. Look at the picture before you save |
| "This clip keeps the player in one place." | There is no path to change. You can still change joints |
