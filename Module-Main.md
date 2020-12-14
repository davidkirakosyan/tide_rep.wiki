# Main
Uses all other modules. Creates the window, controls events and depicts objects' movement according to their parametrs and events. Responsible for interface.

## class Window
Main window where objects and controllers are displayed. 
### attribures
1. ***width*** - window width in pixels
2. ***height*** - window height in pixels
3. ***zoom_percent*** - an attribute which characterizes how much the scale real-to-desplayed measurements is increased or decreased 
4. ***is_running*** - True if objects data is already ridden from file and the button *Pause* is not pressed. Otherwise False. Charactrizes the fact that objects are moving or not. Initially False.
5. ***scale_factor*** - 
6. ***root*** - main window as an object itself
7. ***root.title*** - title of main window 
8. ***root.geometry*** - set parametrs of the main window as parametrs of an object via which main window is displayed
9. ***space*** - a surface on which *root* is displayed
10. ***frame*** - a frame set on main window
11. ***celestial bodies*** - list of all celestial bodies (planets) on the screen
12. ***ocean*** - list of water balls
13. ***showing ocean*** - True if ocean is displayed (if tick near *Ocean On/Off* button is put). False otherwise. Initially False.
14. ***fps*** - the relative speed of time. Initially 100.

### methods
