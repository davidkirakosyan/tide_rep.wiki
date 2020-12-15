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
15. ***job*** - *None* if there are no objects to be moved or if window is closed. *run* otherwise

### methods
1. in ***init*** function, beside setting initial attributes, events are binded with corresponing functions and controllers are set via *set_controllers* function
2. ***on_closing*** - destroys *job* and closes the main window
3. ***set_controllers*** - set controllers of mass, velocity and depicts them
4. ***start_running*** - starts the modelling
5. ***drag_start*** - grabs an object via clicking on it by mouse. Make it being ready for dragging
6. ***drag*** - moves an object (tags the cursor when left mouse button is pressed)
7. ***drag_finish*** - releases an object after dragging it by mouse
8. ***run*** - changes positions via *change_position* of all objects until *job* is not *None*
9. ***stop_running*** - pause modelling (when *Pause* button is pressed)
10. ***zoom*** - set *zoom_percent* during zooming
11. ***scale_coordinates*** - converts real-measured coordinates into screen coordinates
12. ***change_position*** - moves all objects (one time) and depicts them on new positions
13. ***resize*** - resizes all elements when window size is changed
14. ***upload_data*** -  reads planets' data from file. Creates planets and water molecules.
15. ***save_to_file*** - Saves planets' data to file 
16. ***change_mass*** - changes body's mass when controller is moved
17. ***change_velocity*** - changes body's velocity when controller is moved
18. ***show_ocean*** - creates water balls when Check box is checked fills
19. ***change_sliders_value*** - changes velocity slider values when celestial bodies are moving

## commands
calls *run* for main window