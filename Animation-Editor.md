The Animation Editor is an interactive tool for controlling an LED grid. Here you can edit the LED grid, control USB devices, and more.

## Contents

<!-- TOC START min:2 max:5 link:true update:true -->
- [Contents](#contents)
- [Layout](#layout)
  - [Maestro Viewport](#maestro-viewport)
  - [Maestro Controller](#maestro-controller)
- [Section Tab](#section-tab)
  - [Setting the Active Section](#setting-the-active-section)
  - [Section Settings](#section-settings)
  - [Layer Settings](#layer-settings)
  - [General Settings](#general-settings)
- [Animation Tab](#animation-tab)
  - [Choosing an Animation](#choosing-an-animation)
  - [Setting Timers](#setting-timers)
  - [Customizing Color Palettes](#customizing-color-palettes)
- [Canvas Tab](#canvas-tab)
  - [Loading Images](#loading-images)
  - [Drawing](#drawing)
    - [Specifying Coordinates](#specifying-coordinates)
    - [Free Drawing](#free-drawing)
  - [Managing Animations](#managing-animations)
  - [Clearing the Canvas](#clearing-the-canvas)
- [Show Tab](#show-tab)
  - [Selecting a Timing Mode](#selecting-a-timing-mode)
  - [Modifying the Event List](#modifying-the-event-list)
  - [Locking the Maestro](#locking-the-maestro)
  - [Controlling Maestro Playback](#controlling-maestro-playback)
- [Devices Tab](#devices-tab)
  - [Connecting to a Device](#connecting-to-a-device)
    - [Enabling Live Updates](#enabling-live-updates)
    - [Storing Configurations on a Device](#storing-configurations-on-a-device)

<!-- TOC END -->

## Layout

When you first run PixelMaestro Studio, the Animation Editor is split into two halves: the _Maestro Viewport_, and the _Maestro Controller_.

### Maestro Viewport

The Maestro Viewport displays a virtual output of the LED grid. Each of the Maestro's Sections is displayed in order from left to right. The Section that currently has focus (known as the _Active Section_) is displayed with a white border, or a light gray border if one of its Layers is active.

**Note**: The Maestro Viewport may not be visible if _Main Window_ is not selected as an output in the [Preferences](#Preferences) screen.

### Maestro Controller

The Maestro Controller is a group of controls used to modify the Maestro. It's used for everything from changing the size of the grid to controlling USB devices.

The Controller is split into five tabs, each of which contains controls relevant to a particular PixelMaestro component. Each of these tabs is discussed below in detail.

## Section Tab

The Section tab is where you set Section-specific settings such as the grid size, the number of Layers, and whether to scroll or offset the Section.

![Section Controls](images/section-controls.png)

### Setting the Active Section

To interact with a Section or Layer, you must first set it as the *Active Section*. Almost all actions in the Animation Editor modify the Active Section. Despite its name, the Active Section can be either a Section or a Layer. You can change the Active Section using the _Active Section_ and _Active Layer_ drop-down menus in the Section tab.

For example, if Section 0 and Layer 3 are selected in the drop-downs, then the active Section is the third Layer of the Maestro's first Section. If the Layer box is set to "Base Section" (as shown in the image), then Section 0 becomes the active Section.

**Note:** Section counting starts from 0, but Layer counting starts from 1.

### Section Settings

Section settings change the behavior of the base Section.

The _Layers_ text box lets you change the number of Layers belonging to the Section. You can switch between the base Section and its Layers using the _Active Layer_ drop-down box.

### Layer Settings

The _Active Layer_ specifies the Section/Layer combination currently in focus. If you want to make a Layer the Active Section, select the Layer from this drop-down box. Otherwise, select _Base Section_.

The _Mix Mode_ and _Alpha_ controls are only enabled when the Active Section is a Layer. Mix Mode specifies how the Layer blends with its parent Section, while Alpha specifies how much blending will be applied (only if the Alpha Mix Mode is selected).

### General Settings

The _Grid Size_ changes the horizontal and vertical dimensions of the Section. Dimensions are measured in individual pixels. Layers and Canvases automatically scale to fit these dimensions.

_Scroll_ lets you scroll the Active Section along the x and y axes. Each box sets the amount of time needed to complete a scroll along either axis in milliseconds. For example, a value of `1000` in the first text box means it takes 1000 milliseconds (or 1 second) to scroll the Section once along the x axis. Making either number negative changes the direction of the scroll.

_Offset_ lets you shift the Section a certain number of pixels along the x and y axes. This is disabled while _Scroll_ is set.

## Animation Tab

The Animation tab is where you set Animation-specific settings such as the type of animation, the color palette, and the animation timing. Selecting certain Animations will cause additional controls to appear, allowing you to tweak parameters specific to that Animation.

![Animation Controls](images/animation-controls.png)

### Choosing an Animation

Select an Animation using the _Animation Type_ drop-down. You can also customize basic options such as:

- _Orientation_: Whether the Animation moves horizontally or vertically
- _Reverse_: Whether to run the Animation forwards or in reverse
- _Fade_: Whether to gradually transition or jump between colors

The _Color Palette_ drop-down lets you set the colors used to render the Animation.

### Setting Timers

The _Cycle Interval_ sets the amount of time (in milliseconds) between Animation cycles. A cycle is the amount of time needed for a pixel to change from one color to the next. For example, a Blink Animation with a Timer set to 1000 means a single blink will take 2 seconds to complete (1 second to cycle to black, and 1 more second to cycle back to the starting color).

The _Delay Interval_ sets the amount of time (in milliseconds) to wait before starting a cycle. This only works when _Fade_ is checked.

### Customizing Color Palettes
PixelMaestro Studio comes with several default color palettes. You can modify these palettes or create your own using the Palette Editor. Click _Edit Palettes..._ to open the Palette Editor.

Select from the list of stored palettes using the drop-down list in the top-left corner. You can change individual colors in the palette by clicking on the color you want to change. You can delete the palette by clicking _Delete Palette_. Clicking _Reset_ removes all customizations and restores the default palette set.

![Palette Editor](images/palette-editor.png)

To create a new palette, click _New Palette_. Enter a name for the new palette, the number of colors, and the type of palette:

* **Blank** creates a palette where all colors are black.
* **Random** creates a palette where each color is randomly generated.
* **Scaling** creates a palette that gradually scales from the _first color_ to the _last color_. Select _Mirror_ to scale from the first color to the last color, then back to the first color.

![New Palette](images/new-palette.png)

Click _OK_ to save your new palette. You can now select the palette in the Animation tab.

## Canvas Tab

The Canvas tab is where you draw shapes, load pictures, and run animated images on your Maestro. The Canvas sits on a separate layer from Animations, allowing you to display both at the same time.

![Canvas Tab](images/canvas-controls.png)

### Loading Images

To load an image, click the _Load Image..._ button and select a PNG, JPEG, or GIF image. If the image is animated, the Canvas will auto-play the animation.

**Note:** The quality of the final image depends on the type of Canvas. Color Canvases provide the best accuracy.

### Drawing

The _Drawing Tools_ box provides controls for drawing shapes and text onto the Canvas. You can choose a shape by selecting from one of the icons on the left-hand side of the box. Unlike traditional drawing tools, Canvases draw shapes by specifying their coordinates, sizes, and other options numerically. However, you can [free draw](#free-drawing) onto a Section by selecting the brush tool.

For shapes that support it, check the _Fill_ box to fill the shape, or leave it blank to draw the shape's outline.

You will need to select a color before drawing a shape. Select a Palette using the _Color Palette_ drop-down. Then, click on the color you want to use to set it as the drawing color. To clear a pixel, click the **X** button at the far left of the color list. This sets the active color to transparent. You can "draw" using this transparent color in order to erase parts of the Canvas.

**Tip:** Canvases have access to the same Palettes as Animations, but they can only use a maximum of 255 colors (instead of 256). The last color is reserved for transparency.

When you're ready to draw, click the _Draw_ button.

#### Specifying Coordinates

When drawing a shape, you will need to specify coordinates for the location and size of the shape. The Canvas uses a standard [Cartesian coordinate system](https://en.wikipedia.org/wiki/Cartesian_coordinate_system) with the origin (0,0) starting in the top-left corner and increasing as you move away from the corner. For example, the point (2, 5) is 2 pixels to the right of the origin and 5 pixels down.

The coordinate boxes are found on the right-hand side of the Drawing Tools box:

* The _Cursor_ is the shape's starting point. In most cases this is the top-left corner, but for circles this is the center.
* The _Target_ is the shape's ending point.
	- For lines and rectangles, this is the furthest point from the origin.
	- For circles, this is the _radius_.
	- For triangles, this is the location of the triangle's second corner.
* For triangles, _Target 2_ is the location of the triangle's third corner.

#### Free Drawing

You can draw directly onto a Canvas by selecting the brush icon and clicking directly on the Section with the left mouse button. Use the right mouse button to erase.

### Managing Animations

The _Animation Tools_ box contains controls used to manage and edit animated Canvases. An animated Canvas is any Canvas with one or more frames. The _Playback_ buttons let you control frame playback. _Frame Count_ displays the total number of frames, while _Current Frame_ displays the index of the current frame when the animation is stopped. _Frame Interval_ sets the amount of time (in milliseconds) between each frame.

**Tip:** Press the space bar to start and stop playback. You can also use the arrow keys to step through frames individually.

### Clearing the Canvas

To erase the Canvas, click the _Clear..._ button. This erases every frame in the Canvas.

## Show Tab

The Show tab lets you queue actions to run at a later point in the program's runtime.

![Show Events](images/show-controls.png)

The main focus of the Show tab is the _Event History_ and _Event List_ boxes. When a Show is enabled, every action you perform in the Animation Editor generates an `Event` in the Event History. This Event can then be given a start time and added to the Event List. When the current time exceeds the Event's start time, the Event runs. Events that have already ran will appear gray, while pending events will appear white.

### Selecting a Timing Mode

_Timing Modes_ let you change how the Show tracks time. _Absolute Time_ tracks time since the Animation Editor was opened, and _Relative Time_ tracks time since the last Event ran. When using relative time, you can check _Loop Events_ to repeat the Show after the last Event runs.

### Modifying the Event List

To add an Event to the Show, select the Event from the Event History. Enter the time you want the Event(s) to run in the _Event Time_ box. As a convenience, the _Absolute Time_ and _Relative Time_ boxes show the time since the Animation Editor was opened and the time since the last Event ran, respectively. Click the right arrow to add the Event(s) to the Event List.

To remove an Event from the Show, select the Event in the Event List and click the left arrow.

To reorder the Event List, select the Event whose order you want to change and click the up or down arrows.

### Locking the Maestro

Locking the Maestro lets you generate Events without actually changing the Maestro. To do this, click _Lock Maestro_. Note that this won't prevent any changes to the Show. When you want to directly modify the Maestro again, uncheck _Lock Maestro_.

### Controlling Maestro Playback

The Show tab also provides tools for controlling the Maestro's running state. The play/pause button lets you start or stop the Maestro.

The _Resync Timers_ button resets each timer-based component back to its initial timer state. Timers trigger by comparing the current time to the last time they were executed, and this may cause some timers to fall out of sync. This button lets you remove synchronization differences by resetting every timer's last run time to 0.

## Devices Tab

The Devices Tab is where you can connect to and configure devices over USB or serial. You can upload your Maestro's configuration to a connected device and upload configuration changes in real-time (known as _live updates_). This tab is also where you can see your entire Maestro configuration.

![Device tab](images/device-controls.png)

### Connecting to a Device

To connect to a device, select the port that the device is connected on from the drop-down and click _Connect_. You can also type a port directly into the drop-down. If the connection was successful, the device appears in the list box below. Otherwise, an error message is displayed.

Clicking on a device in the device list enables the _Device Settings_ controls, which let you configure and interact with the device. To disconnect the device, click _Disconnect_.

#### Enabling Live Updates

Live updates send changes to a device whenever you perform an action in the Animation Editor. As you change the Maestro on your computer, the same changes are sent in real-time to each device configured to support live updates. If the device is configured to receive these actions, it will perform the action on its own Maestro. For a demo, see the example [USB Arduino sketch](https://github.com/8bitbuddhist/PixelMaestro/blob/master/examples/arduino/NeoPixel/USB.cpp) included with the PixelMaestro library.

#### Storing Configurations on a Device

Live updates don't persist after the device is rebooted. To store a Maestro configuration permanently, you will need to use the _Upload Cuefile_ button.

The _Upload Cuefile_ button sends the entire Maestro configuration (called a `Cuefile`) to a device all at once. It sends a special signal that prompts the device to store the Cuefile in long-term memory rather than RAM. In the case of an Arduino, this is the [EEPROM](https://www.arduino.cc/en/Reference/EEPROM). The Arduino copies the entire file to EEPROM, where it then reads and executes the Cuefile on each boot.

To upload a Cuefile, select your device in the Device List. The _Device capacity_ text box shows the storage capacity of the ROM in bytes. This defaults to 1024, but you can change it to match your device. The _Cuefile size_ is the total size of your current Maestro configuration (the Cuefile) in bytes. Click _Preview Cuefile_ to see the contents of the Cuefile, or click _Upload Cuefile_ to send the Cuefile to the device. You can find a sample [Arduino sketch](https://github.com/8bitbuddhist/PixelMaestro/blob/develop/examples/arduino/NeoPixel/USB.cpp) in the PixelMaestro library.

If the Cuefile is almost the same size as the device's memory, the Cuefile size text box is highlighted in orange. If it exceeds the total capacity, the box is highlighted in red. You can still upload the Cuefile, but it will get truncated and some settings won't apply.
