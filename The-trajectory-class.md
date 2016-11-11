#The trajectory class

##Trajectory definition

`Traj(annotations)` creates a new empty trajectory. Annotations are an optional dictionary allowing whatever entries are needed about the trajectory (name, date, experiment,..)

	`t = Traj( what = "my first trajectory" , folder = "home/foo/" , experiment = "very important" , mood = "today is a beautiful day" )`

Annotations can be read and modified at anytime (see `.annotations()`).

`print(t)` prints the trajectory content and its annotatinos.

##Trajectory attributes

A trajectory contains several attributes:
* `.frames()` is an array of frame indexes of the original image. If the time is present, then `.frames()` and `.t()` must have the same length.
* `.t()` is an arry of time values associated to each frame, if any. Te array of `.t()` must have the same length as `.frames()`.
* `.coord()` is a matrix of the spatial coordinate of the fluorescent spot centroid.
* `.f()` an array of fluorescence intensities measured from the spots.
* `.mol()` an array of number of molecules, if known.
* `n()` if traj() is an average trajectory, then `.n()` outputs an array containing the number of trajectories used to compute the average at each datapoind.

`.t()`, `.coord()`, `.f()` and `.n()` have related attributes containing the measured errors, if known. The errors are called with `.t_err()`, `.coord_err()`, `.f_err()` and `.mol_err()` respectively.

Attribute values can be set with `input_values( attribute , array , unit = '' )`:

	`d.input_values( 't'  ,  [ 0.1 , 0.2 , 0.3 , 0.4 , 0.5 , 0.6 , 0.7 , 0.8 , 0.9 , 1 ]  ,  unit = 's' )
	d.input_values( 'coord'  ,  [[ 0.1 , 0.2 , 0.3 , 0.4 , 0.5 , 0.6 , 0.7 , 0.8 , 0.9 , 1] , [1 , 1.1 , 1.2 , 1.3 , 1.4 , 1.5 , 1.6 , 1.7 , 1.8 , 1.9 ]] , unit = 'pixels' )`

**Properties of the trajectory class:**

Each attribute of the trajectory allows integer arguments to index elements in its array, which are then returned.

`print( d.t( 0 , 1 , 2 ) )`

`print( d.t( [ 0 , 1 , 2 ] ) )`

`print( d.t( range( 0 , 3 ) ) )`

or (deprecated) `print( d.t()[ range( 0 , 3 ) ] )`

`print( d.coord( 0 , 1 , 2 ) )`

`print( d.coord( [ 0 , 1 , 2 ] ) )`

`print( d.coord( range( 0 , 3 ) ) )`

or (deprecated) `print( [ d.coord()[ 0 ][ range( 0 , 3 ) ] , d.coord()[ i ][ range( 0 , 3 ) ] ] )`

**`.annotations( annotation = None , string = '')`**: output the dictionary of the annotations associate to the trajectory (equivalent to `.__dict__()`). If an annotation is inputed it changes the value of the annotation with string. If the annotation is not defined it defines it.

Annotations can be outputed:

`print( d.annotations()[ 'what' ])`

They can be added

`d.annotations( 'goals' , 'Understand the meaning of live' )`

or modified

`d.annotations( 'mood' , 'all this seems pretty complicated. But it is not!' )`

which is equivalent to (deprecated) `d.annotations()[ 'mood' ]= 'all this seems pretty complicated. But it is not!'`

`.start( t = None )` returns the start of the trajectory if the time attribute is defined. If t is specified then it returns the trajectory attibutes starting from t.

`print( d.start() )`

`print( d.start( t = 0.5 ) )`

`.end( t = None )` returns the end of the trajectory if the time attribute is defined. If t is specified then it returns the trajectory attibutes ending at t.

`print( d.end() )`

`print( d.end( t = 0.5 ) )`

`len( d )` outputs the length of the trajectory (i.e. the length of the arrays in the trajectory attributes).

`extract(*items)` extracts the listed items from the trajectory attributes.

`print( d.extract( 2 , 3 , 8 )`

`print( d.extract( [ 2 , 3 , 8 ] )`

`print( d.extract( range( 0 , len( d ) ) ) )` is the identity to `d`.


##Operations on the trajectories

`.fill()` fills attributes with NaN where there are missing frames.

`.rotate( angle , angle_err = 0 )` rotates the coordinates by an angle expressed in radiants and propagate the errors accordingly if `.coord_err()` is not empy or if angle_err is not 0.

`.translate( v , v_err = ( 0 , 0 ) )` translate the trajectory by a vector v. If v_err is not 0 it propagates the error accordingly.

`.lag( time_shift )` shift in time of the trajectory by time_shift, in the trajectory time units.

`.center_of_mass()` translate the trajectory so that its cententer of mass sits on the origin.

`.lifetime( round = 2 )` computes the lifetime of the trajectory and rounds it to 'round' number of float digits.

`.time( delta_t , unit )` times the trajectory using the frame information. Frames are spaced by delta_t of given unit. `.time()` operates only if the `.t()` attribute is empty. 

**Input and output**

`.save( filename )` saves the trajectory as txt to the filename.

`t.save( filename = 'my_first_trajectory.txt' )`

`.load( filename , sep = None , comment_char = '#' , **attribute_names )`: loads data from a txt table. Data must be ordered in columns. Columns can be separated by spaces or tabs or comas (for .csv files). The separator can be entered in sep as a string. The default for sep is None, which will recognise colums separated by an arbitraty number of spaces. The strings starting with the comment_char string will be disregarded. Attribute_names associate each column to the right attribute. Attribute_names can be only: "frames", "t", "coord", "f", "n", "mol","t_err", "coord_err", "f_err", "mol_err".

	`t = Traj() #empty trajectory
	t.load( 'my_first_trajectory.txt' , frames = 0 , t = 1 , coord = ( 2 , 3 ) )`

Note that 'coord' requires two valuse and the column indexing starts from 0.


lets discover the trajectory classfrom tracking.format.traj import Traj
from tracking.average.average import load_directory
from tracking.average.average import align_trajectories 
#from tracking.align.align import align
from matplotlib import pyplot as plt

#read the content of the class Traj
dir(Traj)

#many functions! all those starting with __*__ are system variables of methods. #The use of the others can be accessed with:
#print(Traj.__doc__)

#an empty trajectory is defined as
t = Traj()

#indeed, it is empty:
#print(t)

#when a trajectory is defined, we can enter annotations in the form of a dictionary:
t = Traj(what="my first trajectory",mood="today is a beautiful day")
#print(t)

#these annotations can be read
#we can fill some attributes of the trajectory, like the time:
t.input_values('t',[0.1,0.2,0.3,0.4,0.5,0.6,0.7,0.8,0.9,1])
#print(t)

#note that there is a new attribute that has been added but is empty:
#the time unit (t_unit) . It is a bad habit to keep it empty, and 
#should be filled:
t.annotations()['t_unit']= 's'
#print(t)

#let's add the spatial coordinates, and do not forget the units:
t.input_values('coord',[[0.1,0.2,0.3,0.4,0.5,0.6,0.7,0.8,0.9,1],[1,1.1,1.2,1.3,1.4,1.5,1.6,1.7,1.8,1.9]],unit='apples')
#print(t)

#let's load a real trajectory. We define the new trajectory first
d = Traj(experiment = 'Sla1-GFP', date = '25/12/2000', temperature = 'hot!')
#d.load("example_trajectories/01.data",frames = 0, coord = (1,2), f = 3)

#let's correct the comment character, but I do not remember the variable name:
#print(d.load.__doc__)
#comment_char!
d.load(file_name='example_trajectories/03.data',frames = 0, coord = (1,2), f = 3, comment_char='%', weather = 'clear and sunny')
#print(d)

#we add the units
d.annotations()['coord_unit']= 'pxl'
#print(d)

#let's compute the time from the frame numbers, we know that each frame is separated by 0.1045 s
d.time(0.1045,'s')

#there are some missing frames, easy! let's fill them:
d.fill()
#print(d)

#let's save our trajectory, as a .txt file:
d.save('my_first_trajectory')

#let's rotate the trajectory (in radiants)
from numpy import pi
d.rotate(pi/2)

#let's shift it
d.translate((1000,-1000))


d.save('my_first_trajectory_rototraslated')

#print(d)
#when the trajectory starts
#print(d.start())

#when the trajectory ends
#print(d.end())

#what is its length?
#print(len(d))

#what is the trajectory lifetime?
#print(d.lifetime())

#select only a part of the trajectory comprised in the range inputed
dshort = d.extract(10,11)
#print(dshort)

dshort2 = d.extract(range(10,30))
#start dshort2 from t > 0
dshort2.start(0)
#end dshort2 at t < 36
dshort2.end(36)
#print(dshort2)

#load a full directory and assign some annotations
experiment = load_directory(path = 'example', pattern = '.data', comment_char = '%', dt = 0.1045, t_unit = 's', coord_unit = 'pxl', frames = 0, coord = (1,2), f = 3, protein = 'Sla1-GFP', date = '10/10/13', notes = 'one of my first experiments')

align_trajectories(experiment)

#align trajecotries together
#align('my_first_trajectory.txt')

