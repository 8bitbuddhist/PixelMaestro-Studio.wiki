The Animation Editor is an interactive tool for modifying a Maestro in real-time. When you open the Animation Editor, it displays a set of controls for changing the Maestro's settings. You can perform actions such as configuring Animations, adding Canvases, and editing Show Events.

Controls are split into four tabs:

* [Section tab](#section-tab)
* [Animation tab](#animation-tab)
* [Canvas tab](#canvas-tab)
* [Show tab](#show-tab)

### Section Tab
The Section tab is where you customize Section-specific settings such as the grid size, scroll/offset, and number of layers. This is also where you set the _Active Section_ that the controls in the other tabs act upon.

![Section Controls](images/section-controls.png)

To modify a Section, you must first set it as the *Active Section*. Despite its name, the Active Section can be a layer as determined by the two drop-down boxes next to "Active Section". If Section 1 and Layout 3 are selected, then the active Section is Section 1's third Layout. If the Layout box is set to "Base Section" (as shown in the image), then Section 1 becomes the active Section.

If the active Section is a Layer, the *Mix Mode* and *Alpha* controls will become enabled. Mix Mode specifies how the Layer blends with its parent Section, while Alpha specifies how much blending will be applied (only if the Alpha Mix Mode is selected).

### Animation Tab
The Animation tab is where you set Animation-specific settings such as the color palette, the type of animation, and the speed. Selecting certain Animations will cause additional controls to appear, allowing you to tweak parameters specific to that Animation.

![Animation Controls](images/animation-controls.png)

#### Customizing Color Palettes
While PixelMaestro Studio comes with some default color palettes, you can create your own in the Palette Editor. Click _Edit Palettes..._ to open the Palette Editor dialog. You can select from a list of palettes using the drop-down list on the top-left. You can edit individual colors in the currently selected palette by clicking on the color in the center of hte dialog. You can delete a palette by clicking _Delete Palette_, or reset the entire palette set back to the default settings by clicking _Reset_.

![Palette Editor](images/palette-editor.png)

To create a new palette, click _New Palette_. Enter a name for the new palette, the number of colors, and the type of palette:

* **Blank** creates a palette where all the colors are black
* **Random** creates a palette where each color is randomly generated
* **Scaling** creates a palette that gradually scales from the _first color_ to the _last color_. Select _Mirror Palette_ to scale from the first color to the last color, then back to the first color.

![New Palette](images/new-palette.png)

Click _OK_ to save your new palette. You can now select the palette in the Animation tab.

### Canvas Tab
The Canvas tab is where you create and customize a Canvas. Canvases let you draw shapes, display pictures, and even play animations.

![Canvas Tab](images/canvas-controls.png)

To load an image, click the _Load Image..._ button. This supports common image formats such as PNG, JPEG, and GIF. If the image is animated, the Canvas will auto-play the animation.

**Note:** The quality of the final image depends on the type of Canvas. Color Canvases provide the best accuracy.

#### Drawing Shapes
When drawing a shape, you may need to specify coordinates such as the starting point and size. The Canvas uses a standard Cartesian coordinate (x/y) system, with the origin (0,0) starting in the top-left corner and increasing as you move away from the corner. For example, the point (2, 5) is 2 pixels to the right of the origin and 5 pixels down.

The coordinate boxes are found on the right-hand side of the Drawing Tools area, starting with the _Origin_.

* The _Origin_ is the shape's starting point. In most cases this is the top-left corner, but for circles this is the center.
* The _Target_ is the shape's ending point.
	- For lines and rectangles, this is the furthest point from the origin.
	- For circles, this is the radius.
	- For triangles, this is the location of the triangle's second corner.
* For triangles, _Target 2_ is the location of the triangle's third corner.

Selecting a shape enables the required fields and disables the other fields. Checking the _Fill_ box fills the shape, while leaving it empty draws only the shape's outline.

For color and palette canvases, you will need to select a color before drawing a shape. For color canvases, click the _Color..._ button to open a color picker. For palette canvases, use the palette drop-down to select from the list of color palettes. Click on the color you want to use to set it as the drawing color.

**Tip:** Palette canvases can use the same palettes as Animations.

When you're ready to draw, click the _Draw_ button.

#### Frame Editing
By default, Canvases with multiple frames will auto-play each frame at the Canvas' _Frame Rate_. If you want to edit a specific frame, check _Frame Edit Mode_ to stop the auto-play. Use the _Current Index_ box to jump to the index of the frame you want to edit. When you want to play the animation again, uncheck _Frame Edit Mode_.

### Show Tab
The Show tab lets you edit and mix your own Shows. Shows let you queue actions to run at a later point in the program's runtime.

The Show tab presents two lists: the _Event History_ and the _Event List_. When a Show is enabled, every action you perform in the Animation Editor generates an Event that appears in the Event History. These Events can then be assigned a start time and added to the Event List. When the program's runtime exceeds the Event's start time, the Event runs.

First, select a _Timing Method_ from the drop-down list. Absolute timing tracks time since the Animation Editor was opened, and relative timing tracks time since the last Event ran. While using relative timing, you can check _Loop Events_ to start the Show over after the last Event runs.

To add an Event to the Show, select one or more Events from the Event History. Enter the time you want the Event(s) to run in the _Event Time_ box. As a convenience, the _Absolute Time_ and _Relative Time_ boxes show the time since the Animation Editor was opened and the time since the last Event ran, respectively. Click _Add >_ to add the Event(s) with the specified time to the Event List. Events that have already ran will appear gray, while pending events will appear white.

![Show Events](images/show-controls.png)

#### Event Editing
To generate Events without actually changing the Maestro, check _Event Edit Mode_. This prevents any actions from affecting the Maestro. When you want to modify the Maestro again, simply uncheck _Event Edit Mode_.

### Saving and Loading Configurations
You can save the current Maestro configuration to a file by clicking *File* > *Save...*. Likewise, you can open a Maestro configuration using *File* > *Open...*. This file can be copied to any device running PixelMaestro.

### Controlling USB Devices
If you selected a USB device as an output device in the [*Settings*](Settings.md) dialog, the Animation Editor automatically connects to the device and sends commands to the device. Commands are sent as soon as they're performed (unless Edit Show mode is enabled). The device must be actively listening for PixelMaestro Cues. For an example on doing this with Arduino, see the Arduino example folder distributed with the PixelMaestro core library.
