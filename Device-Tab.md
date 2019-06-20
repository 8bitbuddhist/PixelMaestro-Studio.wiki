# Device Tab

- [Device Tab](#device-tab)
	- [Adding a Device](#adding-a-device)
		- [Enabling Live Updates](#enabling-live-updates)
		- [Mapping Sections](#mapping-sections)
	- [Connecting to a Device](#connecting-to-a-device)
	- [Uploading Cuefiles](#uploading-cuefiles)

The Device Tab lets you connect to and configure devices over USB. You can mirror actions performed in PixelMaestro Studio on multiple devices in real-time, or upload your entire Maestro configuration (known as a [_Cuefile_](https://github.com/8bitbuddhist/PixelMaestro/wiki/Cues)).

![Device tab](images/device-tab.png)

## Adding a Device

Before you can connect to a device, you first need to add it. Click the *Add* button to open the new device dialog. Select the port that the device is connected on from the drop-down menu (or enter it manually). Enable *Auto-connect* to automatically connect to the device when PixelMaestro Studio starts. Live Updates are explained in more detail in the next section. Click *Ok* to save your device and add it to the Device List.

### Enabling Live Updates

With Live Updates enabled, any actions you perform in the Animation Editor are automatically sent to the device in real-time. This essentially mirrors your Maestro to your device.

For this to work, your device will need to be configured to receive and interpret Cues. For an example, see the [USB Arduino sketch](https://github.com/8bitbuddhist/PixelMaestro/blob/master/examples/arduino/NeoPixel/USB/USB.cpp) included in the PixelMaestro library.

Check the *Live Updates* box to enable live updates. This also enables the Map Sections button, which is explained in the next section.

### Mapping Sections

Section maps allow you to map Sections in PixelMaestro Studio to separate Sections on your remote device. This lets you send Cues to devices that don't have the same Section layout. For example, you may want to control 3 different Sections for 3 different devices. Each Section will have a different Section ID in PixelMaestro Studio, but you can map these to the appropriate Section ID on each device.

To create a map, click the *Map Sections...* button. This opens a dialog box showing a table with two columns:

- The `Local Section` column is the index of each Section in the Animation Editor.
- The `Remote Section` column is the index of the Section on the remote device. This applies in real-time as the Cue is being uploaded.

In the following image, Cues that run on Sections 3 and 4 (indices 2 and 3) in the Animation Editor will run on Sections 1 and 2 (indices 0 and 1) on the remote device. Setting the remote Section to -1 blocks Cues from the local Section from being uploaded to the remote device.

![Section Map Dialog](images/section-map-dialog.png)

By default, Sections are mapped directly to each other. You can change the `Remote Section` column to any numeric value. If the device doesn't contain a Section with that ID, then the Cue simply won't run. Click *OK* to save your changes, or click *Reset* to revert back to the default mapping.

## Connecting to a Device

Once a device has been added, it appears in the device list. Disconnected devices appear gray, while connected devices appear white. Select a device and click *Connect* to open a serial connection to it. In addition to turning the device name white, connecting to a device will also display a connection icon next to the tab name. Devices with live updates enabled will automatically begin receiving Cues as they're created. Click *Disconnect* to close the connection to a device. Devices are automatically disconnected when PixelMaestro Studio closes.

## Uploading Cuefiles

Live updates only send individual events to your devices. If you want to send your entire configuration (the Cuefile) at once, select a device and click the *Upload* button.

In addition to sending all Cues at once, the Cuefile also sends two special flags: `ROMBEG` at the start of the Cuefile, and `ROMEND` at the end. In [this example sketch](https://github.com/8bitbuddhist/PixelMaestro/blob/develop/examples/arduino/NeoPixel/USB.cpp), these flags are used to write the Cuefile to EEPROM. The Arduino then reads the Cuefile from EEPROM the next time it boots. This lets you store your configuration on the device itself and persist it across reboots.

Before uploading a Cuefile, select your device in the Device List. The *Size* text box shows the current size of the Cuefile in bytes. An Ardunio Uno can store a maximum of 2,048 bytes in EEPROM, and any Cuefile longer than this will be truncated. Click *Preview* to see the contents of the Cuefile, or click *Upload* to immediately begin uploading it. The progress bar shows how much of the Cue has been uploaded.

<!--
[//] ## Blocking Cues

You can prevent certain Cues from being sent to your devices by editing the Blocked Cue list. This is useful for blocking specific Cues that are unnecessary or could negatively impact a device without having to disable it on the device. For example, you probably don't need to change a Section's dimensions when controlling physical LEDs, or send an entire Canvas frameset to a device where the CanvasCueHandler is disabled.

Click the *Block List* button to open the Blocked Cues dialog. Select the `Handler` in the first combobox, and the `Action` to block in the second. Click the `Add` button to add the Cue to the block list. Now, any Cues that match the `Handler` and `Action` will not be sent to any device. Click the *Remove* button to remove the block. Note that these actions apply immediately.
-->
