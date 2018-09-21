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

## Menus
### File
* Settings - This dialog currently controls three settings for TelloDesk.
  - Joystick - choose a detected device from the dropdown list, then set its type
  - Data Directory - the place where photos, videos and tracks will be stored by default
  - Video Mode - Wide means 16:9 aspect but actually shows a smaller field of view (although it may be stabilised).  Restart if you change this.
  - Hit OK once you have chosen the settings.  If changing the joystick settings then it is probably wise to restart TelloDesk.
* Exit - quit the programme and save any buffered photos

### Drone
This menu has the Connect and Disconnect controls, and some basic flight functions which are disabled unless the drone is connected. The Navigation and Imaging menus are also disabled until the drone is connected.
* Connect
* Disconnect
* Flight
  - Take-off - also via joystick
  - Throw Take-off
  - Land - also via joystick
  - Palm Land
  - Sports (Fast) Mode - toggle the sports mode for faster flight and better gust response
   

### Navigation
The Navigation menu is enabled once the drone is connected
* Set Home Position - this sets, or resets, a 'home' position for the drone; the current position is set as 'home' for navigation purposes
* Return to Home - automatically fly back to the last-set 'home' position.  *There is no vertical navigation - the drone will attempt to fly at its current level*

### Track
TelloDesk stores tracks as comma separated (CSV) files.  You can view or edit these is a spreadsheet if you wish.
* Export Current Track as CSV - save the current (live) track
* Import CSV Track - load a previously-saved track
* Simplify (Reduce Points) - simplify the current track by eliminating repeated points within 30cm of each other
* Export Track as PNG (image) - save an image of the currently-shown track in standard PNG format for sharing or printing

There are also two checkbox items below: Show Drone Positions and Show Drone Path - these alter the display on tracks on the Tracker tab.  When Show Drone Positions is ticked, arrows showing the approximate yaw of the drone are drawn on the track at each logged position.  When Show Drone Path is ticked, a line is drawn between each adjacent logged position to clarify the path flown.

### Imaging
Here is where photos and videos from the Tello are handled.  The Imaging menu is disabled until the drone is connected.
* Record Video - a dialog will appear for you to enter the file name for the recorded video, then the live video from the drone will be saved to that file until you stop it via the below command
* Stop Recording Video
* Take Photo - also via joystick - requests the drone to take a hi-res photo.  The drone does not always honour the command.  If the drone does take the picture, it is gradually sent to the application where it is stored in memory until you save it (see below).  At the bottom right of the TelloDesk window is a count of currently-buffered photos.  If you forget to save the buffered photos, TelloDesk will try to save them for you when it exits.
* Save Photo(s) - any buffered photos (see above) are saved into the data directory specified in Settings

Videos are currently saved in .h264 format which is what the drone emits.  A few desktop players can play this format directly - notably the [MPV video player](https://mpv.io/), and VLC **if correctly configured**.  To convert these .h264 files to the more common MP4 format you can use [ffmpeg](https://www.ffmpeg.org/) and a command such as ` ffmpeg.exe -framerate 24 -i <inputName>.h264 -c copy <outputName>.mp4`

### Help
* Joystick Help - shows a pop-up with the joystick command mappings
* Online Help - should open this page in a browser if you are online
* About - pops up some info about the version of TelloDesk you are running, you will need the version number if [reporting an issue](https://github.com/SMerrony/tellodesk/issues)
