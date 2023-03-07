# View Planner

![ViewPlanner1](https://user-images.githubusercontent.com/24911426/223366165-17b95179-18cc-4a8f-8a57-05107561d6ac.png)

To use the View Planner make sure that a \textbf{rover.xml} file is in the \textbf{\path{Release\InstrumentStuff}} folder. Then you can place one or more rover into your scene.
Therefore set ``PlaceRover'' in the actions menu (see image above, A), select a rover model in the rover menu (see image above, B), press CTRL+LMB and pick two points on the surface in the main view. The first point (green) is the position and the second point (yellow) the viewing direction of the rover. In the ViewPlanner tab is a listing that shows all ViewPlans in the scene (see image above, C). There is a little menu beside each ViewPlan shown in the image above, D:

# Rover Traverse

![Traverses](https://user-images.githubusercontent.com/24911426/223350551-31df8cbe-cb86-41c9-acbe-b8ef905b1b68.png)

To **load a new traverse** select Extras -> Import Traverse

**The listing** (right) shows all traverses in the scene. Under the traverse's name is a little menu:
- FlyTo: triggers a FlyTo animation to the first sol in the list
- Toggle Visible: toggles the traverse visible/invisible
- Remove: removes the traverse from the scene

You can select a traverse by clicking on it's name, which turns the color to green. Then you can see the traverse's properties in the Properties panel and the sols in the Sols panel.
The **Properties panel**:
- Name: the name in the listing (press enter to change)
- Textsize: the textsize of the sol labels
- Show Text: toggles the traverse's labels visible/invisible
- Show Lines: toggles the traverse's lines between the sols visible/invisible
- Show Dots: toggles the dots which mark the sols visible/invisible
- Color: color of the traverse's lines and dots

![Sols](https://user-images.githubusercontent.com/24911426/157002470-f274248f-6c90-4c64-8a44-e2fa90f114a2.png)


The **Sols panel**:
The listing shows all sols of the selected traverse.
You can select a sol by clicking on it's name, which turns the color to green. Also the dot in the 3d view turns its color to green.
Under the sol's name is a little menu:
- FlyTo: triggers a FlyTo animation to the sol position
- Make Viewplan: creates a new ViewPlan at this position

# Batch Rendering

# Sequenced Bookmarks

# Transformation Tools

![pivot](https://user-images.githubusercontent.com/24911426/223357105-aff52cfa-c9ab-4e23-b26f-21da0aa791af.png)

# OBJ Importer

Note: Annotating on OBJs is only in the projection mode "Line" possible!

Additional OBJ improvements:

* OBJs without textures (with vertex colors)

![vertexColors](https://user-images.githubusercontent.com/24911426/223352621-fa992068-674a-4d62-bfae-25874f560f42.png)

* OBJs with big coordinates

![bigCoords2](https://user-images.githubusercontent.com/24911426/223352846-f1c6d178-4761-4b32-a7e9-7b9f0b8269c8.png)

* OBJs with more than one texture


