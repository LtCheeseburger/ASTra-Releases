# Look at a uniform file

[All tutorials](README.md)

This needs ASTra 0.5.0-beta.1 or newer. A test program did these steps on a copy of the game, with 24 real files from Arizona's DLC uniforms. From the file each one looked exactly the same as from the team's own list. The preview is not the game, so check the finished uniform there too.

## What you have at the end

You see a helmet, jersey, pants, gloves, socks or shoes from a file on the player. The file doesn't have to be in the game. ASTra only reads it. Nothing is copied, saved or added to a team.

## Before you start

- Do [Getting started](Getting-started.md) first.
- You need a file with one uniform part, such as `NAVYXX_HELMET_HOME_BIG.ast` or `NAVYXX_HELMET_HOME_BIG.ast.edat`. It can be in any folder.

## Steps

1. Choose **Game > Uniforms**, then a team, then click **OK**. Any team works. Choose the one the uniform is for, so that the other parts fit.
2. Click **Try part file…**.
3. Choose the file and click **Open**. To see a whole uniform, select several files at once.
   You see the part on the player. The list of that part now shows **File** and the name of your file.
4. Turn the player with the mouse. **Before try-on** shows the uniform without your file.
5. To compare your file with a part of the team, choose the other part in the list. Your file stays in the list, also when you choose another preset.
6. After you change the file, choose it again with **Try part file…**. ASTra doesn't notice changes by itself.
7. Click **Reset try-on** when you're done. Your files are gone from the lists.

## Good to know

- ASTra finds out from the file what kind of part it is. The name doesn't matter. A helmet in a file named after pants is shown as a helmet.
- **Customize Uniform…**, **Try DDS…** and **Apply texture to archive** are off for a part from a file, because it isn't in an archive that ASTra could save. They work again when you choose a part of the team.
- Textures that the file only refers to are taken from the open game.
- Some shoes and gloves only mark where the school's colors go. The preview puts the colors of the team you chose there.

## If something is wrong

| You see | It means |
|---|---|
| "… is damaged." | The file was cut short or changed badly. Export or download it again |
| "… isn't an AST archive." | It's another kind of file, such as a picture or a team's uniform list |
| "… isn't a uniform part." | It's an archive, but it holds no uniform part or more than one |
| "Missing in the file and in the open game: …" | The preview needs these textures and can't find them. The part is shown without them |
| "Not drawn here, but also missing: …" | The file names more textures that aren't there. Some parts that work in the game are like this too |
| "Can't read … No available dev_klic matches this EDAT." | The file is locked with a key that ASTra doesn't have. See **Tools > EDAT keys** |
