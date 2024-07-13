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

You probably don't want to go searching through the code to look for usable attributes so here's the list of usable attributes:

```lua
[UNIQUE_ID] = {
    name = "YOUR_NAME_HERE",
    desc = "Your Description here.",
    material = Material("YOUR_MATERIAL_PATH_HERE"),
    editorMat = "YOUR_MATERIAL_PATH_HERE" -- MUST be a string, this cannot be a IMaterial() because it is for the VGUI Editor!
    priority = NUMBER,
    id = NUMBER,
    width = NUMBER, -- Used for modifying the Width of the badge above the head
    height = NUMBER, -- Used for modifying the height of the badge above the head
    color = Color(255,255,255,255) -- Color Variable for the color that the badge should have
}
```

> [!CAUTION]
> Remember: Equivocate your UNIQUE_ID with a number so that the program can use it! This MUST be a unique number to avoid conflicts!

Here is what you should do for your `UNIQUE_ID` so that it is findable and is able to be used by the script:

```lua
CADET_INSIGNIA = 1
SERGEANT_INSIGNIA = 2
OFFICER_INSIGNIA = 3
MEDAL_HONOR = 4
```
These are the default medals, note how I order them sequentially, this is also useful for priority medals and the `id` attribute!

# Utils

The way to open the gMedal player editor is a console command, this is the command:
`gmedal_editor` 

Upon using the command, you will be greeted with this screen -

![20240713110053_1](https://github.com/user-attachments/assets/37484df8-703d-44fd-8532-6b160eafbbe0)

For some users this may be a little tricky to navigate so I will assist you.

In order to select a player to receive/remove a medal click 'choose your target'

![20240713110053_1](https://github.com/user-attachments/assets/8ec3d4ed-3e05-4cfb-9243-643bb1c1720b)

then choose the action you want to perform by pressing the 'Give or Take away?' button

![20240713110053_1](https://github.com/user-attachments/assets/b57febc2-2ab9-44f3-9642-a0a3995425ff)

After that you can choose which medal you want to give by using the side bar to the left:

![20240713110053_1](https://github.com/user-attachments/assets/1b994af9-a0e2-4878-97a4-e858ca8f2d9a)

and voila, you should have either removed or given a medal to the selected player!

> [!NOTE]
> The `target` is set to `nil` after doing a action, it will say your target is the same but you will need to click on their name again if you wish to perform another action on that player! >> FIXED

> [!WARNING]
> We need to make a `CanGive()` attribute so that there are custom checks in RP gamemodes! (*cough* PR *cough*)