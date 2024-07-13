# Basic Configuration

> [!TIP]
> Configuration can be done in the sh_gmedals.lua file!

You can configure new medal types in the `gMedals.Config` table found on line 18 of the sh_gmedals.lua file.

here is an example medal: 
```lua 
[MEDAL_HONOR] = {
        name = "Medal Of Honor",
        desc = "The medal of Honor",
        id = 4,
        priority = 3,
        material = Material("allied-star.png"),
        editorMat = "allied-star.png"
    },
```