Basic configuration can be found in the shared file


`[CADET_INSIGNIA] = {`
`name = "Cadet",`
`desc = "The rank insignia of an Cadet.",`
`id = 1,`
`priority = 1,`
`material = Material("rank-1.png"),`
`editorMat = "rank-1.png"`
`},`

here are all the attributes for the configuration:

`name = "YOUR_NAME_HERE",
    desc = "Your Description here.",
    material = Material("YOUR_MATERIAL_PATH_HERE"),
    editorMat = "YOUR_MATERIAL_PATH_HERE" -- MUST be a string, this cannot be a IMaterial() because it is for the VGUI Editor!
    priority = NUMBER,
    id = NUMBER,
    width = NUMBER, -- Used for modifying the Width of the badge above the head
    height = NUMBER, -- Used for modifying the height of the badge above the head
    color = Color(255,255,255,255) -- Color Variable for the color that the badge should have`