Welcome to the PixelMaestro Studio wiki!

## What is PixelMaestro Studio?
PixelMaestro Studio is a Qt-based desktop application for the [PixelMaestro library](https://github.com/8bitbuddhist/PixelMaestro/). PixelMaestro Studio lets you control LED devices by creating your own animations, planning light shows, and more.

To start using PixelMaestro Studio, see the [Getting Started](Getting-Started) guide. To learn more about the PixelMaestro library, see the [PixelMaestro Wiki](https://github.com/8bitbuddhist/PixelMaestro/wiki).

## Running PixelMaestro Studio

### Windows

To run PixelMaestro Studio in Windows, download and run the latest PixelMaestro_Studio.exe file from the releases page.

### Linux

To run PixelMaestro Studio on Linux, you need to install Qt version 5.9.1 or higher. On Ubuntu 18.04, run the following command to install Qt from the repositories:

`$ sudo apt-get install qt5-default libqt5serialport5`

If your distro doesn't provide a recent version of Qt, download and install the open source version of Qt from the [Qt website](https://www.qt.io/download).

## Building PixelMaestro Studio
### Build Requirements
- QT 5.9.1 or higher with the QtSerialPort module
- [PixelMaestro library](https://github.com/8bitbuddhist/PixelMaestro) (included as submodule)

### Build Instructions
1. Install Qt 5 with the QtSerialPort module
2. Clone the repository to a folder on your computer
3. Navigate to the newly created repository folder and use `git submodule init` and `git submodule update` to fetch the PixelMaestro core library.
4. Open the `PixelMaestro_Studio.pro` file in Qt Creator, or use Qmake to build the project.

## Donate

If you find this project useful, cool, or just plain interesting, consider [making a donation](https://www.patreon.com/bePatron?c=1348704).
