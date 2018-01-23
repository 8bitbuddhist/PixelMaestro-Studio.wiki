You can change the program's settings by clicking *Edit* > *Preferences*.

![Preferences](images/preferences.png)

## Rendering Options
*Rendering Options* control how the Maestro is rendered to the screen. The *Pixel Size* and *Pixel Shape* options define the appearance of Pixels on the screen. The *Refresh Rate* defines how quickly the Maestro updates. This impacts how smooth animations appear.

**Tip:** For best performance, set the Pixel Size to *Full* and the Pixel Shape to *Square*.

## Animation Editor Options
*Animation Editor Options* control options specific to the Animation Editor. The *Sections* option sets the number of Sections assigned to the Maestro when opening the Animation Editor. Sections are drawn in order from left to right.

### Outputs
The *Outputs* list shows the available output devices for the Animation Editor. You can toggle an output by checking or unchecking it in the list. Two options are available by default:

* *Main window* displays the Maestro above the Animation Editor controls.
* *Detached window* displays the Maestro in a separate popup window.

This list also displays devices connected via USB. You can select any USB device currently attached to your PC, and any actions performed in the Animation Editor will be automatically sent to the device. If a device was previously enabled but is no longer attached, it will appear grayed out in the list.

**Tip:** To learn how to configure a device for PixelMaestro, see the PixelMaestro documentation or one of the example Arduino sketches.

### Pause on Start
The *Pause on start* option automatically pauses the Maestro when the Animation Editor opens. This is used in case you want to create a Show and want to preserve the runtime while you edit events. You can resume the Maestro at any time by opening the Show tab in the Animation Editor.

You may need to reopen any open Workspaces before your changes will take effect.
