Welcome to the tide_rep wiki!

This program simulates a system of 2 gravitationally bonded bodies. 

# Module *Physics*
responsible for interaction between bodies                                                                               
## functions:
### calculate force
Calculates force applied to the body.
### colliders
Determines which objects on the screen are colliding with the body.
### collision
Recalculates velocity of the body after collisions with objects.


# Module *Objects*
Uses module *Physics*. Describes objects on the screen
## classes
### class *PhysicalBall*
attributes
1. ***type*** - type of the object (water/Earth/Moon)
2. ***m*** - mass (kg)
3. ***x*** - x-coordinate of the object in real measurements (meters)
4. ***y*** - y-coordinate of the object in real measurements (meters)
5. ***Vx*** - x-component of the objects velocity in real measurements (m/s)
6. ***Vy*** - y-component of the objects velocity in real measurements (m/s)
7. ***R*** - radius of the object in real measurements (meters)
8. ***color*** - color of an object
8. ***image*** - surface for the object to be drawn on
10. ***Fx*** - x-component of the force applied to the object
11. ***Fy*** - y-component of the force applied to the object
12. ***drag_readiness*** - an attribute which characterizes if there is a cursor on the object when the right mouse button is pressed

methods
1. ***move***
   <p> Calculate object's acceleration and velocity. Makes correspondent movement of the object. </p>                                                            
   <p> Parameters: list of all physical objects </p>
   <p> Returns: None </p>
2. ***create_image***
   <p> Creates image of the object </p>
   <p> Parameters: none beside the object itself </p>
   <p> Returns: None </p>

## fuctions
### create_water
   <p> Creates N water balls around planet. </p>
   <p> water ball is a  * PhysicalObject *  sample </p>
   <p> Parametrs: *Planet* - a planet around which oceal is created, *density* - density of the liquid, *N* - number of balls to be created </p>
   The function calculates the mass according to water ball's density and radius and uniformly covers the planet with the liquid.