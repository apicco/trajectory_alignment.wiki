Trajectories that describe the spatio-temporal properties of an event can be aligned in space and in time together to estimate what is their average behaviour. 
The trajectories must obey to some important prerequisites, which are essential:
* The event that the trajecotories describe must be homogeneous. Trajectories describing heterogeneous events cannot be obviously averaged together.
* All the trajectories must share the same spatial and temporal units. It is not possible to align trajectories whose frames are spaced by different time intervals.
* Trajectories need to describe an event that moves in a clear direction. Unmotile events cannot be reliably aligned in space. 

The functions necessary to average the different trajectories together are defined in [average/average.py](https://github.com/apicco/trajectory_alignment/tree/master/average) and can be imported as

	from trajectory_alignment.average.average import load_directory
	from trajectory_alignment.average.average import average_trajectories

`load_directory( path , pattern = '.txt' , sep = None , comment_char = '#' , dt = None , t_unit = '' , attrs...)` loads all the trajectories listed in 'path', which have the same 'pattern', into a list of trajectories. The trajectories in 'path' must be text files with the data organised in columns separated by 'sep'. When 'sep' is set to _None_ the separation can be an indefinite number of white spaces. Comment lines in the trajectory files must be identified by the the 'comment_char' at their beginning. 'comment_char' can be a string of any length. 'attrs' is used to assigne each column of the trajectory file to the rigth attribute and it is used to add annotations, if necessary.

A trajectory file can look as such:

	# This is an example of a trajectoty. 
	# The file name is example.txt
	# frames x_coord y_coor fluorescence
	0 34.037666 47.123764 3.577058
	1 34.128681 47.177021 3.506692
	2 34.187073 47.090092 3.378920
	3 34.162273 47.169624 3.616615
	4 34.225525 47.163013 3.667110

The trajectory _example.txt_ can be loaded with:

	load_directory( 
		path = 'wherever_the_trayectory is',
		frames = 0 ,
		coord = (1 , 2) ,
		f = 3 ,
		note = 'this is an example of how to load a trajectory' ,
		experiment = 'an important one' ,
		coord_unit = 'pixels of our EM-CCD camera')

If the _dt_ is given ( as a float or int ) and no _t_ attribute is later specified, then the time `.t()` attribute is created and it is computed from the frame numbers as <math display="inline">t = ( frame_number - 1 ) * \Delta t$</math>. As for the coordinates, a _t_unit_ attibute must be added, specifying the unit of time in which _dt_ is expressed.
http://mathurl.com/render.cgi?%5Czeta%28s%29%20%3D%20%5Csum_%7Bn%3D1%7D%5E%5Cinfty%20%5Cfrac%7B1%7D%7Bn%5Es+1%0A%7D%5Cnocache
