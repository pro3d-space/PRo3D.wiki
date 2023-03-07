# View Planner

![ViewPlanner1](https://user-images.githubusercontent.com/24911426/223366165-17b95179-18cc-4a8f-8a57-05107561d6ac.png)

To use the View Planner make sure that **rover.xml** file is in the Release\InstrumentStuff folder. Then you can place one or more rover into your scene.
Therefore set "PlaceRover" in the actions menu (see A in the image above), select a rover model in the rover menu (see B in the image above), press CTRL+LMB and pick two points on the surface in the main view. The first point (green) is the position and the second point (yellow) the viewing direction of the rover. In the ViewPlanner tab is a listing that shows all ViewPlans in the scene (see C in the image above). There is a little menu beside each ViewPlan shown in D in the image above:
* FlyTo: clicking on the "house button" triggers an animation to the camera position from where the rover placement happened.
* (In)Visible: switch the rover to visible\invisible.
* Remove: clicking on the red "x" removes the View Plan from the list and the view.

Select a view plan by clicking on the square icon in front of it to adjust it's properties:
* ChangeVPName: change the name and press the enter button.
* Name: shows the rover's name.
* Instrument: select an instrument (camera) from the list (see E).

![ViewPlannerGuiAi](https://user-images.githubusercontent.com/24911426/223417897-3604be47-674d-496e-a3e3-e7d2e62a9e8d.png)
The footprint for the selected camera is shown in light gray on the surface in the main view. In the properties panel (right) you can adjust the rover and camera parameters.
When a camera is selected you can change the instrument parameters as shown in A:
* Sensor (px): the image size in pixel.
* Focal (mm): the focal length of the camera sensor (zoom).

You can also change the rover's pan- and tilt axis (in degree) B.

In the main view the footprint of the selected camera is shown in light gray. For the footprint there are following settings:
* show footprint: you can enable\disable the footprint in the main view.
* export footprint: you get one screenshot from the main view, one from the instrument view *.svx file with diverse meta information.
* open footprint folder: opens the folder with the screenshots and the meta file.

![InstrumentView](https://user-images.githubusercontent.com/24911426/223420507-81d1e714-aefa-4ca4-baff-c4b8ee5cdbf3.png)
The instrument view (right) shows the instrument's camera view.

![Depth](https://user-images.githubusercontent.com/24911426/223432190-f7820227-ce7f-4af5-8123-98c84c8053fe.png)
You can also see the depth values in the InstrumentView:
* show depth: you can enable\disable the depth color visualization in the InstrumentView.
* show legend: you can enable\disable the color legend in the InstrumentView.
* max: the maximal distance considered by the color range.
* min: the minimal distance considered by the color range.
* interval: the colorbucket interval.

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


