You can change the program's settings by clicking *Edit* > *Preferences*.

**Note:** You will need to open a new Maestro after changing any settings.

![Preferences](images/preferences.png)

## Rendering Options
*Rendering Options* control how the Maestro is rendered to the screen. The *Pixel Size* and *Pixel Shape* options define the appearance of Pixels on the screen. The *Refresh Rate* defines how quickly the Maestro updates. This impacts how smooth animations appear.

**Tip:** For best performance, set the Pixel Size to *Full* and the Pixel Shape to *Square*.

## Animation Editor Options
*Animation Editor Options* control options specific to the Animation Editor. The *Sections* option sets the number of Sections assigned to the Maestro when opening the Animation Editor. Sections are drawn in order from left to right.

### Pause on Start
The *Pause on start* option automatically pauses the Maestro when the Animation Editor opens. This is used in case you want to create a Show and want to preserve the runtime while you edit events. You can resume the Maestro at any time by opening the Show tab in the Animation Editor.

## Output Options

This section controls how the Maestro is rendered to the screen and to serial devices.

### Displays

There are two options for displaying a Maestro on the screen: in the same window as the Maestro controls, and/or in a separate window.

* *Main window* displays the Maestro above the Animation Editor controls.
* *Detached window* displays the Maestro in a separate popup window.

### Serial Devices

This list displays devices connected via USB. You can select any USB device currently attached to your PC or type in a custom port, and any actions performed in the Animation Editor will be sent to the device (assuming it can be successfully opened).

**Tip:** To learn how to configure a device for PixelMaestro, see the PixelMaestro documentation or one of the example Arduino sketches.
