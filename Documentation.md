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

![20240714151801_1](https://github.com/user-attachments/assets/d7ba7f7a-7b14-496c-b32e-f81cd85cc4fa)

For some users this may be a little tricky to navigate so I will assist you.

In order to select a player to receive/remove a medal click 'choose your target'

![20240714151801_1](https://github.com/user-attachments/assets/78ce6028-e2e3-468c-ac14-02899b26ac55)

A Dropdown menu will pop up and you will be able to choose from a list of players as seen here:

![20240714152042_1](https://github.com/user-attachments/assets/63f819af-f359-4948-b806-e908d5166241)

then choose the action you want to perform by pressing the 'Give or Take away?' button

![20240714152219_1](https://github.com/user-attachments/assets/b6ef5dad-b9eb-466c-b6a7-64fd64a9b727)

After that you can choose which medal you want to give by using the side bar to the left:

![20240714152316_1](https://github.com/user-attachments/assets/3ec87398-c677-4632-ae2a-d798bc747408)

Click it and voila, you should have either removed or given a medal to the selected player!

> [!WARNING]
> We need to make a `CanGive()` attribute so that there are custom checks in RP gamemodes! (*cough* PR *cough*)