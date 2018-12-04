The Animation Editor is an interactive tool for modifying a [Maestro](https://github.com/8bitbuddhist/PixelMaestro/wiki/Cues). Here you can set Animations, draw Canvases, connect USB devices, and more.

## Contents

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Layout](#layout)
	- [Maestro Viewer](#maestro-viewer)
	- [Maestro Editor](#maestro-editor)
		- [Controlling Playback](#controlling-playback)
- [Section Tab](#section-tab)
	- [Setting the Active Section](#setting-the-active-section)
	- [Section Settings](#section-settings)
	- [Layer Settings](#layer-settings)
	- [General Settings](#general-settings)
	- [Brightness](#brightness)
- [Animation Tab](#animation-tab)
	- [Choosing an Animation](#choosing-an-animation)
	- [Setting Timers](#setting-timers)
	- [Customizing Color Palettes](#customizing-color-palettes)
		- [Creating a New Palette](#creating-a-new-palette)
		- [Selecting and Editing a Palette](#selecting-and-editing-a-palette)
		- [Resetting Palettes](#resetting-palettes)
- [Canvas Tab](#canvas-tab)
	- [Loading Images](#loading-images)
	- [Drawing](#drawing)
	- [Drawing Tools](#drawing-tools)
		- [Specifying Coordinates](#specifying-coordinates)
		- [Free Drawing](#free-drawing)
		- [Replacing Colors](#replacing-colors)
	- [Managing Animations](#managing-animations)
	- [Clearing the Canvas](#clearing-the-canvas)
- [Show Tab](#show-tab)
	- [Selecting a Timing Mode](#selecting-a-timing-mode)
	- [Modifying the Event Queue](#modifying-the-event-queue)
- [Device Tab](#device-tab)
	- [Connecting to a Device](#connecting-to-a-device)
	- [Enabling Live Updates](#enabling-live-updates)
		- [Mapping Sections](#mapping-sections)
	- [Uploading Cuefiles](#uploading-cuefiles)

<!-- /TOC -->

## Layout

The Animation Editor is split into two components: the _Maestro Viewer_, and the _Maestro Editor_.

### Maestro Viewer

The top half of the Animation Editor renders the output of the Maestro. Each Section is displayed in order from left to right. The Section that currently has focus (the _Active Section_) is displayed with a white border. If a Layer is the Active Section, then the Section is displayed with a light gray border. Inactive sections have no border.

**Note**: The Maestro Viewer may not be visible if _Main Window_ is not selected as an output in the [Preferences](Preferences) screen.

### Maestro Editor

The Maestro Editor is the bottom half of the Animation Editor. It provides controls for editing the Maestro. It's divided into five tabs:

- [Section Tab](#section-tab)
- [Animation Tab](#animation-tab)
- [Canvas Tab](#canvas-tab)
- [Show Tab](#show-tab)
- [Device Tab](#device-tab)

#### Controlling Playback

At the top of the Maestro Editor are three buttons:

- The _Lock Button_ prevents any actions you perform from modifying the Maestro. However, it does not prevent actions from generating [events](#show-tab). While the Maestro is locked, a padlock icon appears next to each tab and group of controls that is locked. Certain Maestro-level actions, such as enabling or disabling a [Show](#show-tab), will remain unlocked.
- The _Play/Pause Button_ lets you start or stop playback of the Maestro at any time. This also stops any Show timers, Animations, and communications with USB devices.
- The _Sync Button_ resets any and all timers. This synchronizes Animations, Shows, and other timer-based components.

## Section Tab

The Section tab is where you set [Section-specific](https://github.com/8bitbuddhist/PixelMaestro/wiki/Sections) settings such as the grid size, the number of Layers, and the scrolling speed.

![Section Controls](images/section-controls.png)

### Setting the Active Section

To edit a Section or Layer, you must first set it as the *Active Section*. Most actions performed in the Animation Editor modify the Active Section. You can set a regular Section as the Active Section, or you can also set a Layer as the Active Section.

In order to make a Layer active, you must first choose the base Section in the _Active Section_ drop-down menu. Then, select the Layer in the _Active Layer_ drop-down.

For example, if `Section 1` is selected in the *Active Section* drop-down and *Base Section* is selected in the *Active Layer* drop-down, then any actions performed will affect the Section. If you select *Layer 1* in the *Active Layer* drop-down, then the Section's first Layer will become the Active Section.

### Section Settings

Section settings change the behavior of the base Section.

The _Layers_ text box changes the number of Layers belonging to the Section. You can switch between modifying the base Section and one of its Layers using the _Active Layer_ drop-down.

### Layer Settings

The _Active Layer_ sets a Layer as the Active Section. Select _Base Section_ to change the Active Section back to the Section itself.

_Mix Mode_ specifies the method used to render the Layer onto the Section. The _Alpha_ spin box controls the amount of blending between the Layer and the base Section, and is only available when the Alpha mix mode is selected.

### General Settings

_Grid Size_ changes the horizontal and vertical dimensions of the Section. Dimensions are measured in individual pixels. The new dimensions automatically apply to all other components belonging to the Active Section including Layers, Canvases, and Animations.

**Warning:** Increasing the grid size too high will cause high CPU usage. Start with a smaller resolution and gradually increase the number of pixels.

_Scroll_ scrolls the contents of the Section across the grid. The boxes correspond to the X and Y axes respectively and indicate how much time it takes to complete a single scroll (in milliseconds) across each axis. For example, a value of `1000` in the first box means it takes 1000 milliseconds to scroll the Section once along the x axis. Making either number negative reverses the direction of the scroll.

_Offset_ shifts the Section the specified number of pixels along the X or Y axis. This is disabled while _Scroll_ is set.

### Brightness

The brightness controls change how colorful or dim the Section appears. Brightness is a numeric value between 0 and 255, where 0 is completely dark and 255 is completely bright. Note that you can control a Layer's brightness independently of its parent Section, but the Layer's maximum brightness is limited to its parent's brightness.

## Animation Tab

The Animation tab is where you set [Animation-specific](https://github.com/8bitbuddhist/PixelMaestro/wiki/Animations) settings such as the type of animation, the color palette, and the animation timing. Selecting certain Animations will cause additional controls to appear, allowing you to tweak parameters specific to that Animation.

![Animation Controls](images/animation-controls.png)

### Choosing an Animation

Select an Animation using the _Animation Type_ drop-down. You can also customize basic options such as:

- _Orientation_: Whether the Animation moves horizontally or vertically
- _Reverse_: Whether to run the Animation forwards or in reverse
- _Fade_: Whether to gradually transition between colors or jump from one color to the next

The _Color Palette_ drop-down lets you select the color palette used to draw the Animation. To learn more about customizing Palettes, see [Customizing Color Palettes](#customizing-color-palettes).

**Tip:** To reapply a Palette after customizing it, simply reselect it from the drop-down.

### Setting Timers

_Cycle Interval_ sets the amount of time (in milliseconds) between Animation cycles. A cycle is the amount of time required for each pixel to change from one color to the next. For example, a Blink Animation has two cycles: one to go from off to on, and one to go from on to off. A Blink Animation with a cycle interval of 1000 means the animation takes 2 seconds to complete: 1 second to turn on, and 1 more second to turn off.

_Delay Interval_ sets the amount of time (in milliseconds) to wait before starting a new cycle. For example, if our Blink Animation has a delay interval of 2000, then the animation will appear to pause for 2 full seconds at the end of each cycle. This is only available while fading is enabled.

### Customizing Color Palettes

The Palette Editor lets you create your own custom [color palettes](https://github.com/8bitbuddhist/PixelMaestro/wiki/Palettes) or modify existing palettes. To open it, click _Edit Palettes..._

![Palette Editor](images/palette-editor.png)

#### Creating a New Palette

To create a new palette, click _New Palette_. Enter a name for the new palette, the number of colors, and the type of palette:

* **Blank** creates a palette where all colors are black.
* **Random** creates a palette where each color is randomly generated.
* **Scaling** creates a palette that gradually scales from the _first color_ to the _last color_. Select _Mirror_ to scale from the first color to the last color, then back to the first color. This is useful for creating animations that seamlessly transition throughout the Palette

![New Palette](images/new-palette.png)

Click _OK_ to save your new palette.

#### Selecting and Editing a Palette

The drop-down in the top left corner lists all available palettes. Selecting a palette displays each of its colors. You can change any color by clicking on it and selecting a new color from the popup dialog. Clicking the _Edit_ button lets you change the palette's name, size, or generate a new color scheme.

You can also delete a palette by selecting it and clicking _Delete_. This won't affect any Maestro components that are currently using the palette unless you re-select the Palette from the drop-down.

#### Resetting Palettes

To revert back to the default settings, click the _Reset_ button. This will remove all customizations and restore the default palette set.

## Canvas Tab

The Canvas tab lets you create and customize [Canvases](https://github.com/8bitbuddhist/PixelMaestro/wiki/Canvases). You can draw shapes, load images, and even create custom animations.

To add a Canvas to the current Section, click _Enable Canvas_.

![Canvas Tab](images/canvas-controls.png)

Like Animations, Canvases use color palettes. The same palettes can be used for both components. However, Canvases are limited to the first 255 colors in a palette, since the last color is reserved for transparency.

**Tip:** To reapply a Palette after customizing it, simply reselect it from the drop-down.

### Loading Images

You can load an image file into the Canvas by clicking the _Load Image..._ button. You can select a PNG, JPEG, or GIF image file. If the image is animated, you can control its playback using the _Animation Tools_ controls.

### Drawing

Drawing on a Canvas works similar to normal image editors. You select the drawing tool you wish to use, select the location where you want to draw, select your colors and any additional parameters, then draw. The difference with Canvases is that instead of drawing directly on the Canvas, PixelMaestro Studio provides a set of controls that you use to define how you want your drawing to be done. This is designed so that drawings can be easily reproduced or copied to tiny devices such as an Arduino.

### Drawing Tools

The _Drawing Tools_ box provides controls for drawing on the the Canvas. Select a drawing tool using the icons on the left-hand side of the box. Depending on the tool you select, one or more text boxes will enable. These text boxes require you to specify the coordinates, size, or other options needed to create the drawing.

**Tip:** You can use the brush tool to [free draw](#free-drawing) directly on the Canvas using your mouse.

When drawing shapes, only the outline of the shape is drawn by default. Checking _Fill_ draws the shape filled in.

You will need to select a color before drawing a shape. Select a Palette using the _Color Palette_ drop-down. Then, click on the color you want to use to set it as the drawing color. To clear a pixel, click the **X** button at the far left of the color list. This sets the active color to transparent. You can "draw" using this transparent color in order to erase parts of the Canvas.

**Tip:** Canvases have access to the same Palettes as Animations, but they can only use a maximum of 255 colors. Technically they support 256 colors, but the last color is reserved for transparency.

#### Specifying Coordinates

When drawing a shape, you will need to specify where you want to draw the shape. Canvases use a standard [Cartesian coordinate system](https://en.wikipedia.org/wiki/Cartesian_coordinate_system) with the origin (0,0) starting in the top-left corner and increasing as you move away from the corner. For example, the point (2, 5) is 2 pixels to the right of the origin and 5 pixels down.

The coordinate boxes are found on the right-hand side of the Drawing Tools box:

* The _Cursor_ is the shape's starting point. For rectangles and text this is the top-left corner, but for circles this is the center.
* The _Target_ is the shape's ending point.
	- For lines and rectangles, this is the opposite point from the origin.
	- For circles, this is the _radius_.
	- For triangles, this is the location of the triangle's second corner.
* For triangles, _Target 2_ is the location of the triangle's third corner.

#### Free Drawing

You can draw directly onto a Canvas by selecting the brush icon, selecting a color, and left-clicking directly on the Section. Use the right mouse button to erase (sets the current pixel's color to transparent).

You can also click on a Section after selecting the replace tool. This replaces the color of the pixel you clicked on (along with all pixels of the same color) with your selected color.

#### Replacing Colors

You can replace a particular color with another color by using the *Replace* tool. The Replace tool replaces all instances of one color across the entire frame with another color. Select the pixel containing the color you want to replace, select the new color in the Palette, then click *Draw*. You can also select the color by left-clicking directly on the Section.

### Managing Animations

The _Animation Tools_ box contains controls for managing and editing animations. Any Canvas with more than one drawing surface (called a _frame_) is an animated Canvas.  _Frame Count_ displays the total number of frames, while _Current Frame_ displays the index of the current frame (while the animation is stopped). You can start or stop playback and step through frames using the playback buttons. _Frame Interval_ sets the amount of time (in milliseconds) between each frame.

**Tip:** Use the arrow keys to step through individual frames while the animation is paused.

### Clearing the Canvas

To erase the Canvas, click the _Clear..._ button.

**WARNING:** This will erase _every_ frame in the Canvas!

## Show Tab

The [Show](https://github.com/8bitbuddhist/PixelMaestro/wiki/Canvases) tab lets you queue actions to run at a later point in time.

![Show Events](images/show-controls.png)

The main controls in this tab are the _History_ and _Queue_ lists. Every action performed in the Animation Editor generates an `Event`, which appears in the History. You can give the Event an _Event Time_ and add it to the Queue, where it is scheduled for execution. When the runtime exceeds the Event's start time, the Event runs. Events that have already ran appear gray, while pending events appear white.

### Selecting a Timing Mode

The _Timing Mode_ determines how the Show tracks time. _Absolute Time_ tracks time since the Maestro was opened, and _Relative Time_ tracks time since the last Event ran. When using relative time, you can check _Loop Events_ to repeat the Show after the last Event runs.

### Modifying the Event Queue

**Note:** The Queue is a visual representation of a [Show](https://github.com/8bitbuddhist/PixelMaestro/wiki/Shows). Changing it will automatically update the Show and will even generate its own Event.

To add an Event to the Show, select one or more Events from the History. Enter the time you want the Event(s) to run in the _Event Time_ box. As a convenience, the _Absolute Time_ and _Relative Time_ boxes show the time since the Maestro was opened and the time since the last Event ran, respectively. Click the right arrow to add the Event(s) to the Event List.

To remove an Event from the Queue, select the Event(s) in the Queue and click the left arrow. To reorder an Event in the Queue, select the Event and click the up or down arrows.

To completely clear the History or Queue, click the **X** button closest to either list.

## Device Tab

The Device Tab lets you connect and configure devices connected over USB. You can upload your entire Maestro configuration (known as a [_Cuefile_](https://github.com/8bitbuddhist/PixelMaestro/wiki/Cues)) to connected devices, or send changes to devices in real-time.

![Device tab](images/device-controls.png)

### Connecting to a Device

To connect to a device, select the port that the device is connected on from the drop-down and click _Connect_. You can also type a port directly into the drop-down. If the connection was successful, the device appears in the list below.

**Tip:** If you don't see your device listed, click the refresh button next to the Connect button.

Clicking on a device in the device list enables the _Device Management_ controls, whic you can use to configure the device. Click _Disconnect_ to safely disconnect the device.

### Enabling Live Updates

With Live Updates enabled, any actions you perform in the Animation Editor are automatically sent to your devlce in real-time. For a demo, see the example [Arduino sketch](https://github.com/8bitbuddhist/PixelMaestro/blob/master/examples/arduino/NeoPixel/USB.cpp) included in the PixelMaestro library.

#### Mapping Sections

Section mapping lets you change which Section a Cue runs on once it's sent to a device. This makes it possible to send Cues to devices that don't have the same Section layout as the Animation Editor. Mappings are based on Section indexes.

**Note:** Section maps only apply to live updates.

To create a Section map, click the *Map Sections...* button. This opens a dialog box showing a table with two columns:
- The `Local Section` column shows the index of each Section in the Animation Editor
- The `Remote Section` column shows the index of the Section that the Cue will run on once it's sent to the device

In the following image, Cues that run on Sections 2 and 3 in the Animation Editor will run on Sections 0 and 1 on the remote device. For Sections 0 and 1, setting the remote Section to -1 prevents the Cues from running on the device at all.

![Section Map Dialog](images/section-map-dialog.png)

By default, Sections are mapped directly to each other. You can change the `Remote Section` column to any numeric value. If the device doesn't contain a Section with that ID, then the Cue simply won't run. Click *OK* to save your changes, or click *Reset* to revert back to the default mapping.

### Uploading Cuefiles

Live updates only send individual Events to your devices. To send the entire Cuefile in one go, use the *Upload* button.

The *Upload* button has two purposes:

1) Update your device so it matches your local configuration in a single go
2) Store a Cuefile in the device's long-term memory

Live changes only persist as long as the device is powered. But uploading a Cuefile also sends a special flag that signals devices to store the Cuefile in long-term memory rather than RAM. This way, the Cuefile persists even if the device is rebooted.

[This example sketch](https://github.com/8bitbuddhist/PixelMaestro/blob/develop/examples/arduino/NeoPixel/USB.cpp) lets you use this on an Arduino. This sketch allows you to use both live updates and [EEPROM](https://www.arduino.cc/en/Reference/EEPROM) for uploading Cuefiles less than 2048 KB.

Before uploading a Cuefile, select your device in the Device List and change the value in the *Device capacity* text box. This box stores the storage capacity of your device's ROM in bytes. This defaults to 2048, but you should change it to match your device. *File size* is the total size of the Cuefile in bytes. This gets updated automatically as you perform actions in the Animation Editor. Click *Preview* to see the contents of the Cuefile, or click *Upload* to immediately begin uploading it.

**Tip:** These settings are automatically saved per device.

If the Cuefile is close to the device's ROM limit, the *Cuefile size* text box appears highlighted in orange. If it exceeds the total capacity, the box appears highlighted in red. You can still upload the Cuefile, but it will get truncated and some configuration settings won't get properly transferred.
