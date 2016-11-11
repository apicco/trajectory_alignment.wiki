	from trajectory_alignment.format.traj import Traj
	from trajectory_alignment.average.average import load_directory
	from matplotlib import pyplot as plt
	
	#when a trajectory is defined, we can enter annotations
	t = Traj(what="my first trajectory",mood="today is a beautiful day")
	print( t )
	t.annotations( 'mood' , 'all this seems pretty complicated, depressing!' )
	
	print( t.annotations( 'what' ) )#these annotations can be read#these annotations can be read
	
	t.input_values('t',[0.1,0.2,0.3,0.4,0.5,0.6,0.7,0.8,0.9,1]) # set the time  attribute of the trajectory
	print(t) #note that also the frames are automatically generated
	
	t.annotations( 't_unit' , 's' )
	print(t) 
	
	t.input_values('coord',
			[[0.1,0.2,0.3,0.4,0.5,0.6,0.7,0.8,0.9,1],
				[1,1.1,1.2,1.3,1.4,1.5,1.6,1.7,1.8,1.9]],
			unit='apples')
	print(t)
	
	#Let's load a real trajectory. We define the new trajectory first
	d = Traj( 
			experiment = 'Sla1-GFP' , 
			date = '01/01/2000' , 
			temperature = 'cold!' , 
			note = 'Happy new millenium' )
	d.load(file_name='example_trajectories/02.data',
			frames = 0, coord = (1,2), f = 3, 
			comment_char='%', weather = 'clear and sunny' )
	#note that the coord_unit is left empty as none was specified 
	#in the attributes when calling load
	print(d) 
	d.annotations('coord_unit' , 'pxl')
	
	d.time(0.1045,'s')
	print(d)
	
	#there are some missing frames, let's fill them:
	d.fill()
	print(d)
	
	d.save('my_first_trajectory') #save our trajectory, as a .txt file:
	
	d.translate( - d.center_mass() )
	
	plt.figure()
	plt.plot( d.coord()[ 0 ] , d.coord()[ 1 ] , 'b-' )
	d.rotate( 3.14/2 )
	plt.plot( d.coord()[ 0 ] , d.coord()[ 1 ] , 'r-' )
	plt.show()
	##
	###let's rotate the trajectory (in radiants)
	##from numpy import pi
	##d.rotate(pi/2)
	##
	###let's shift it
	##d.translate((1000,-1000))
	##
	##
	##d.save('my_first_trajectory_rototraslated')
	##
	###print(d)
	##
	###what are the first 3 time values:
	###print(d.t(0,1,2))
	###print(d.t([0,1,2]))
	###print(d.t(range(0,3)))
	##
	###what are the first 3 coordinate values:
	###print(d.coord(0,1,2))
	###print(d.coord([0,1,2]))
	###print(d.coord(range(0,3)))
	##
	###when the trajectory starts
	###print(d.start())
	##
	###when the trajectory ends
	###print(d.end())
	##
	###what is its length?
	###print(len(d))
	##
	###what is the trajectory lifetime?
	###print(d.lifetime())
	##
	###select only a part of the trajectory comprised in the range inputed
	##dshort = d.extract(10,11)
	###print(dshort)
	##
	##dshort2 = d.extract(range(10,30))
	###start dshort2 from t > 0
	##dshort2.start(0)
	###end dshort2 at t < 36
	##dshort2.end(36)
	###print(dshort2)
	##
	###load a full directory and assign some annotations
	##experiment = load_directory(path = 'example', pattern = '.data', comment_char = '%', dt = 0.1045, t_unit = 's', coord_unit = 'pxl', frames = 0, coord = (1,2), f = 3, protein = 'Sla1-GFP', date = '10/10/13', notes = 'one of my first experiments')
	##
	##align_trajectories(experiment)
	##
	###align trajecotries together
	###align('my_first_trajectory.txt')
	##
