The Animation Editor is an interactive tool for modifying a Maestro in real-time. When you open the Animation Editor, it displays a set of controls for changing the Maestro's settings. You can perform actions such as configuring Animations, adding Canvases, and editing Show Events.

The output of the Animation Editor depends on your configuration in the Settings dialog. The Animation Editor will update any devices checked in the *Output devices* list, including connected USB devices. Checking *Main window* or *Detached window* opens a visual representation of the Maestro on your PC. If no devices are selected, you won't be able to see any changes to your Maestro.

The controls are split into several tabs:

* [Section tab](#section-tab)
* [Animation tab](#animation-tab)
* [Canvas tab](#canvas-tab)
* [Show tab](#show-tab)

### Section Tab
The Section tab is where you customize Section-specific settings such as the grid size, scroll/offset, and number of layers. This is also where you set the _Active Section_ that the controls in the other tabs act upon.

![Section Controls](images/section-controls.png)

To modify a Section, you must first set it as the *Active Section*. Despite its name, the Active Section is determined by both the *Section* and *Layout* drop-down boxes. That is, if Section 1 and Layout 3 are selected, then the active Section is Section 1's third Layout. If the Layout box is set to "Base Section", then Section 1 becomes the active Section.

If the active Section is a Layer, the *Mix Mode* and *Alpha* controls will become enabled. the Mix Mode specifies how the Layer blends with its parent Section, while the Alpha specifies how much blending will be applied (only if the Alpha Mix Mode is selected). These controls are only available for Layers.

### Animation Tab
The Animation tab is where you set Animation-specific settings such as the color palette, the type of animation, and the speed. Some Animation types may cause additional controls to appear, which allow you to tweak parameters specific to that Animation type.

![Maestro Controls](images/animation-controls.png)

#### Custom Color Palettes
You can create your own custom color palettes in the Palette Editor. Click _Edit Palettes..._ in the Animation tab to open the Palette Editor dialog. You can select from the currently available palettes from the drop-down list on the top-left. You can edit individual colors in the currently selected palette by clicking on the color in the center of hte dialog. You can also delete the palette by clicking _Delete Palette_, or reset the entire palette set back to the defaults by clicking _Reset_.

![Palette Editor](images/palette-editor.png)

To create a new palette, click _New Palette_. Enter a name for the new palette, the number of colors (i.e. the palette size), and the type of palette:

* **Blank** creates a palette where all the colors are black
* **Random** creates a palette where each color is randomly generated
* **Scaling** creates a palette that gradually scales from the _first color_ to the _last color_. Select _Mirror Palette_ to scale from the first color to the last color, then back to the first color.

![New Palette](images/new-palette.png)

Click _OK_ to save your new palette. You can now select the palette in the Animation tab.

### Canvas Tab
The Canvas tab is where you create and customize a Canvas. You can draw shapes, create videos, and even load images from your PC.

![Canvas Tab](images/canvas-tab.png)

To load an image, click the _Load Image..._ button. This supports common image formats such as PNG, JPEG, and GIF. If the image is animated, each frame will be imported into the Canvas and the Canvas will auto-play the animation.

When drawing shapes, you will need to specify x and y values for the shape's origin and any other properties that require coordinates. Selecting a shape enables the required fields and disables the rest. For shapes that support it, click _Fill_ to enable filling the shape instead of simply drawing the outline. If you're using a color canvas, click the _Color..._ button to select the color that the shape is drawn in. When you're ready to draw, click the _Draw_ button.

#### Frame Editing
By default, Canvases with multiple frames will auto-play each frame at the Canvas' _Frame Rate_. If you want to edit a specific frame, check _Frame Edit Mode_ to stop the auto-play. Use the _Current Frame_ box to jump to the index of the frame you want to edit. When you want to play the video again, uncheck _Frame Edit Mode_.

### Show Tab
The Show tab lets you edit and mix your own Shows. Shows let you queue actions to play at a later point in the program's runtime.

The Show tab presents two lists: the _Event History_ and the _Event List_. When a Show is enabled, each and every action in the Animation Editor generates an Event that appears in the Event History. These Events can then be assigned a runtime and moved into the Event List, and when the program's runtime passes the Event's time the Event will run.

First, select a _Timing Method_ from the drop-down list. Absolute timing tracks time from when the Animation Editor was opened, while relative timing tracks time since the last Event was ran. While using relative timing, you can check _Loop Events_ to start the Show over after the last Event is executed.

To add an Event to the Show, select one or more Events from the Event History. Enter the time you want the Event(s) to run in the _Event Time_ box. The _Current Time_ box is available as a convenience and shows the time since you opened the Animation Editor. Click _Add >_ to add the Events with the specified time to the Event List. When the Current Time reaches the Event time, the Event(s) will automatically execute.

![Show Events](images/show-events.png)

#### Event Editing
You can only generate Events in the Event History by performing actions in the Animation Editor. If you want to generate Events without actually modifying the Maestro, check _Event Edit Mode_ to prevent any actions performed from affecting the Maestro. This lets you generate Events by using the Animation Editor without actually changing any settings. When you want to modify the Maestro again, simply uncheck _Event Edit Mode_.

### Saving and Loading Configurations
You can save the current Maestro configuration to a file by clicking *File* > *Save...*. Likewise, you can open a Maestro configuration using *File* > *Open...*. This file can be copied to any device running PixelMaestro.
