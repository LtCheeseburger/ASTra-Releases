# Look at a head

[All tutorials](README.md)

This needs ASTra 0.5.0 or newer. A test program opened all 790 heads in a copy of the game this way, and five of them from files too. Those five looked exactly the same both ways. The view is not the game, so check a finished head there too.

## What you have at the end

You see a head from the game, or from a file, large and with its skin, eyes and hair. ASTra doesn't change the game here.

## Before you start

Do [Getting started](Getting-started.md) first.

## Steps

1. Open your game and choose **Game > Heads**.
2. Type a part of a name in the search field. Player heads are named like `FLUTIEDOUG`, last name first. Coaches start with `COACHHEAD`. Names such as `5_B_N_006` are heads that many players share. Heads that a mod made from another head's scene are listed since ASTra 0.5.3.
3. Click a head. Drag to turn it, and use the mouse wheel to zoom. Double-click to go back.
4. To see a head that isn't in the game, click **Open head file…** and choose a file such as `FLUTIEDOUG_BIG.ast` or `FLUTIEDOUG_BIG.ast.edat`.
5. After you change the file, open it again. ASTra doesn't notice changes by itself.
6. To get a head as a file, right-click it in the list, choose **Extract AST…** and pick a folder. ASTra writes `FLUTIEDOUG_BIG.ast` there. This needs ASTra 0.5.1 or newer.

## Good to know

- When you choose another head, the view stays on the same side, so you can compare them.
- You can open a head file without a game. Eyes, teeth and usually the skin need the game, because heads share them.
- A name with an archive behind it is there more than once. The one from `qkl_patch.ast` is newer and comes first.

## If something is wrong

| You see | It means |
|---|---|
| "Missing in the file and in the open game: …" | The head needs these textures and ASTra can't find them. Those parts are gray |
| "The face has no texture here. …" | The file doesn't say where the skin goes, and the head that does isn't open. Open the whole game folder |
| "The scene asks for …, which isn't in this file. …" | The head was made from another head's scene, which still asks for that head's textures. ASTra shows the textures in the file. The game may not. In the game's own heads, textures have the names that the scene asks for |
| "The gray cloth has team colors in the game. …" | A cap or bow. The file doesn't say which team it is for |
| "… isn't a head." | It's an archive with something else in it, such as a uniform part |
| "… is damaged." | The file was cut short or changed badly. Export or download it again |
| "qkl_stream.ast is damaged. Heads that can't be read aren't in this list." | Something in that archive is broken. The heads in the list are fine, but get a good copy of the archive, because ASTra can't save into a damaged one |
| "Can't read … from qkl_stream.ast." for nearly every head, in ASTra 0.5.0 | The same. Update ASTra to see the heads |
