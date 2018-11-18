## Main Window and Tabs
The main window consists of three areas...
* The [Menu Bar](Menus)
* A large tabbed area containing...
  - The Live (video) Feed
  - Tracker (positional)
  - Profile (vertical flight)
* The Status Bar

### Live Video Feed
Live video will appear here once the drone is connected.  Use the Settings option to change between the default 4:3 view which give the maximum field-of-view, or the 16:9 view which has a smaller field-of-view but may be electronically stabilised by the drone in certain circumstances.

Recorded video will be in the same ratio as displayed here.

Some warnings may be superimposed on the video feed, in order of priority they are...
* Battery Critical - the drone should soon auto-land
* Wifi Strength Below 30% - navigate closer immediately!
* Battery Low
* Wifi Strength Below 50%
* Low Light - position holding, tracking and automatic flight will be unreliable

### Status
The Status tab shows some detailed information sent by the drone when it is connected.
* The Yaw field is derived from IMU data
* The X-, Y-, and Z-Positions are from the VMO (visual positioning system) data

### Tracker
The Tracker chart shows an overhead view of the drone's flight path as reported by the on-board sensors.

During non-flight operation it shows any track loaded into TelloDesk via the Track | Import menu.  There are options on that menu to toggle display of (approx.) drone heading, and the straight-line path between position reports.

### Profile
The Profile chart shows the vertical flight profile of the active or imported flight.  The vertical scale represents metres above or below the starting height as reported by the drone.  A vertical gridline is shown for every 60 seconds of flight time.

### Status Bar
The status bar is updated every quarter-second and contains five items.
* Connection indicator
* Height display - this is relative to the initial (take-off) height of the drone
* Battery indicator - goes red when level is below 30% remaining
* Wifi Strength indicator - goes red when below 50%
* Buffered Photos - number of photos temporarily stored from the drone.  These are automatically saved in your chosen data directory when the program exits normally, or when you use the Save Photo(s) option on the Imaging menu

Until the drone is connected the status bar will show all values at zero and the battery and wifi indicators will be red.
