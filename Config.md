Basic configuration can be found in the `sh_gmedals.lua` file

`gMedals.FallBackImage = "achievement.png" -- the fallback image to use in the editor

gMedals.Config = {
    [CADET_INSIGNIA] = {
        name = "Cadet",
        desc = "The rank insignia of an Cadet.",
        id = 1,
        priority = 1,
        material = Material("rank-1.png"),
        editorMat = "rank-1.png"
    },

    [SERGEANT_INSIGNIA] = {
        name = "Sergeant",
        desc = "The rank insignia of an Sergeant.",
        id = 2,
        priority = 2,
        material = Material("rank-2.png"),
        editorMat = "rank-2.png"
    },

    [OFFICER_INSIGNIA] = {
        name = "Officer",
        desc = "The rank insignia of an Officer.",
        id = 3,
        priority = 3,
        material = Material("rank-3.png"),
        editorMat = "rank-3.png"
    },

    [MEDAL_HONOR] = {
        name = "Medal Of Honor",
        desc = "The medal of Honor",
        id = 4,
        priority = 3,
        material = Material("allied-star.png"),
        editorMat = "allied-star.png"
    },
}`

here are all the attributes for the configuration:

`[UNIQUE_ID] = {
    name = "YOUR_NAME_HERE",
    desc = "Your Description here.",
    material = Material("YOUR_MATERIAL_PATH_HERE"),
    editorMat = "YOUR_MATERIAL_PATH_HERE" -- MUST be a string, this cannot be a IMaterial() because it is for the VGUI Editor!
    priority = NUMBER,
    id = NUMBER,
    width = NUMBER, -- Used for modifying the Width of the badge above the head
    height = NUMBER, -- Used for modifying the height of the badge above the head
    color = Color(255,255,255,255) -- Color Variable for the color that the badge should have
}`