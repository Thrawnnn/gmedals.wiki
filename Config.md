Basic configuration can be found in the shared file

Here is an example:
***


` [MEDAL_HONOR] = {
        name = "Medal Of Honor",
        desc = "The medal of Honor",
        id = 4,
        priority = 3,
        material = Material("allied-star.png"),
        editorMat = "allied-star.png"
    },`

here are all the attributes for the configuration:

`
name = "YOUR_NAME_HERE"
    desc = "Your Description here."
    material = Material("YOUR_MATERIAL_PATH_HERE")
    editorMat = "YOUR_MATERIAL_PATH_HERE" -- MUST be a string, this cannot be a IMaterial() because it is for the VGUI Editor!
    priority = NUMBER
    id = NUMBER
    width = NUMBER -- Used for modifying the Width of the badge above the head
    height = NUMBER -- Used for modifying the height of the badge above the head
    color = Color(255,255,255,255) -- Color Variable for the color that the badge should have`