# Module *Physics*
Responsible for interaction between bodies                                                                               
## functions:
### calculate force
Calculates force applied to the body.                                                                                                             
Parametrs: *body* - the object, forces applied to which are being calculated, *objects* - objects which impact the body with gravitational forces.             
Calculates x-component and y-component of each force applied to the body and summarize them.

### colliders
Determines which objects on the screen are colliding with the body.
Parametrs: *body* - the object, forces applied to which are being calculated, *objects* - objects which impact the body with gravitational forces.

### collision
Recalculates velocity of the body after collisions with objects (angular momentum conservation law)                                                                                   
Parametrs: *body* - the object, forces applied to which are being calculated, *objects* - objects which impact the body with gravitational forces.

