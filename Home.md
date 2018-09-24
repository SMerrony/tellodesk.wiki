# Welcome to the TelloDesk wiki

TelloDesk aims to provide a comfortable desktop environment for flying the Tello mini drone from a Windows or Linux desktop or laptop computer.  It is assumed that you have a supported controller and a Wifi connection to the Tello.

## Running TelloDesk
 
### Before You Start
If you are planning on using a joystick/game controller/flight controller then ensure it is connected or paired with your system before you start TelloDesk.  USB connection is recommended.

Currently supported controllers are:
 * DualShock 3 (Windows only - needs testing)
 * DualShock 4 (Windows and Linux)
 * T-Flight Hotas X (Windows and Linux)
 * XBox 360 (Windows and Linux - needs testing!)

If your controller is not supported and it is not too obscure, please [raise an issue](https://github.com/SMerrony/tellodesk/issues) and we will try to add it to the next release.

### Launching TelloDesk

Ensure that you have connected via Wifi to the Tello's network.

On Windows - you **must** allow the application full access through your firewall the first time you run it (and if asked, after a re-install).  This access is required to view the video stream from the drone.

Just click on the application icon, or start from a command/shell window in the usual way.
TelloDesk stores a single settings file `tellodesk.yaml` in the same directory/folder from which you launch the application.

#### First Time
The first time you start TelloDesk in a new installation it will pop up a warning box saying that it `Could not open settings file` - this is normal.

Close the warning, and go into File | Settings then choose your joystick and data directory (see below).

### Operation
* [Menus](Menus)
* [Main Window](MainWindow) and status bar
