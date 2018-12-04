Welcome to the PixelMaestro Studio wiki!

## What is PixelMaestro Studio?
PixelMaestro Studio is a desktop application for creating LED animations. It's based on the [PixelMaestro library](https://github.com/8bitbuddhist/PixelMaestro/). PixelMaestro Studio lets you create your own animations, plan animated light shows, control USB devices, and more.

To start using PixelMaestro Studio, see the [Getting Started](Getting-Started) guide. If you want to learn more about the PixelMaestro library, visit the [PixelMaestro Wiki](https://github.com/8bitbuddhist/PixelMaestro/wiki).

## FAQ

**How do I connect my Arduino, Raspberry Pi, Teensy, etc?**

Connect your device to your PC using USB, then follow the instructions under [Device Tab](Animation-Editor#device-tab).

**When I click Connect, nothing happens/I get an error message!**

Make sure you have read and write access to the serial port that the device is connected on. Also, make sure the port isn't being used by another process.

**My device is connected, but when I upload a Cuefile or enable Live Updates, nothing happens!**

In your device's sketch, make sure you [enabled the CueController](https://github.com/8bitbuddhist/PixelMaestro/wiki/Cues#initializing-the-cuecontroller) and appropriate [CueHandlers](https://github.com/8bitbuddhist/PixelMaestro/wiki/Cues#enabling-cuehandlers). Read input from `serial::read()` to [CueController::read()](https://github.com/8bitbuddhist/PixelMaestro/wiki/Cues#running-cues) *before* running `Maestro::update()`.

Also, try one of the [USB Arduino sketches](https://github.com/8bitbuddhist/PixelMaestro/blob/master/examples/arduino/NeoPixel/USB/USB.cpp).

**Changing the grid size in PixelMaestro Studio doesn't change the grid size on my device!**

Changing the grid size reinitializes each individual pixel, which can cause problems on low-memory devices. To prevent this, there's a hard-coded block on the Cue that resizes Sections that prevents it from being sent to devices. If you need to resize your device's grid on-the-fly, you'll need to comment out or remove [this line](https://github.com/8bitbuddhist/PixelMaestro-Studio/blob/develop/src/widget/devicecontrolwidget.cpp#L30) and rebuild the project.

**The app runs really slow at high resolutions!**

All rendering is done on the CPU, and the amount of time needed increases as resolution increases. Try reducing the size of your grid, or don't do any local rendering at all by unchecking both display options in Preferences.

**You should add X animation or Y feature!**

Submit a pull request! :)