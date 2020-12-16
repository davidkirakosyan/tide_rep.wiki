# Input_and_output
Responsible for reading initial objects' parametrs from a file and writing objects' parametrs to a file
## funtions
### parse_space_object_parameters
Read parametrs (***type***, ***R***, ***color***, ***m***, ***x***, ***y***, ***Vx***, ***Vy***) of one object from one line
Parametrs: *line* - a string with all object's parametrs, *object* - a *Physical Ball*, parametrs of which are being read
### read_space_objects_data_from_file
Read parametrs of all objects from file. Consists of applying *parse_space_object_parameters* to all lines in the file
### write_space_objects_data_to_file
Writes all parametrs of all objects to a file. One object corresponds to one line in the file.

Syntacsys of input file: ***type***, ***R***, ***color***, ***m***, ***x***, ***y***, ***Vx***, ***Vy***                                                   
Syntacsys of output file: ***type***, ***R***, ***color***, ***m***, ***x***, ***y***, ***Vx***, ***Vy***, ***orbit type***, ***a***, ***b***, ***e***
