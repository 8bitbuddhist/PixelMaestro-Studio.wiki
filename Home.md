# Home

Welcome to the PixelMaestro Studio wiki!

## What is PixelMaestro Studio?

PixelMaestro Studio is a desktop application for creating LED animations. It's based on the [PixelMaestro library](https://github.com/8bitbuddhist/PixelMaestro/). PixelMaestro Studio lets you create your own animations, plan animated light shows, control USB devices, and more.

To start using PixelMaestro Studio, see the [Getting Started](Getting-Started) guide. If you want to learn more about the PixelMaestro library, visit the [PixelMaestro Wiki](https://github.com/8bitbuddhist/PixelMaestro/wiki).

## FAQ

**How do I connect my Arduino, Raspberry Pi, Teensy, etc?**

Connect your device to your PC using USB, then follow the instructions under [Device Tab](Animation-Editor#device-tab).

**When I click Connect on the Device Tab, nothing happens/I get an error message!**

Make sure you have read and write access to the serial port that the device is connected on. Also, make sure the port isn't being used by another process.

**My device is connected, but when I upload a Cuefile or enable Live Updates, nothing happens!**

In your device's sketch, make sure you [enabled the CueController](https://github.com/8bitbuddhist/PixelMaestro/wiki/Cues#initializing-the-cuecontroller) and appropriate [CueHandlers](https://github.com/8bitbuddhist/PixelMaestro/wiki/Cues#enabling-cuehandlers). Read input from `serial::read()` to [CueController::read()](https://github.com/8bitbuddhist/PixelMaestro/wiki/Cues#running-cues) *before* running `Maestro::update()`.

Also, try one of the [Arduino sketches](https://github.com/8bitbuddhist/PixelMaestro/blob/master/examples/arduino/NeoPixel/USB/USB.cpp) included with PixelMaestro.

If that fails, you may be hitting the limits of your device. Try disabling or removing features from your sketch, especially Canvases and Shows. Or, try using a more powerful device.

**Changing the grid size in PixelMaestro Studio doesn't change the grid size on my device!**

Changing the grid size is a memory-intensive process that can cause problems on low-memory devices. To prevent unexpected problems, the grid resize Cue is blocked from being sent to remote devices. If you need to resize your grid in real-time, you'll need to comment out or remove the following line in [this file](https://github.com/8bitbuddhist/PixelMaestro-Studio/blob/develop/src/widget/devicecontrolwidget.cpp0) and rebuild the project:

```c++
		block_cue(CueController::Handler::SectionCueHandler, static_cast<uint8_t>(SectionCueHandler::Action::SetDimensions));

````

**The app runs really slow at high resolutions!**

All rendering is done on the CPU, so the amount of processing power required increases as you increase your resolution. You can try:

- Reducing the size of your grids
- Not rendering the Maestro locally by unchecking the options in the *Window* menu
- [Tweaking Pixel performance options](https://github.com/8bitbuddhist/PixelMaestro/wiki/Pixels#performance-options)

**You should add X animation or Y feature!**

Submit a pull request! :D
