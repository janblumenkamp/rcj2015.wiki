How to create a map?

After we created our atomic driving instructions and making the robot follow the right wall with these instructions, we can start thinking about the map. First of all: What do we need to create a map? Which information should be stored in a map?
At least you need to store the information of the walls (where is a wall, where is no wall). If your map design is good, you can easily add more information. You should part the maze in smallest objects, in our case, one object is one tile in the maze (as this is the atomic driving instruction). So we need an array of tiles. Each tile should contain the information of the walls. Actually, each tile only needs two walls as two tiles share one wall. One thing we may also think about right now is the ground (is the tile a whit one or a black one). Furthermore, we need some orientation. You can just say "front, right, left, back", but we thought it would be more logical to make the orientations like the heavens directions (north, east, south, west), just relative to the starting direction of the robot. So right now, we have to store in each tile this information:

- Is there a wall in the south of this tile?
- Is there a wall in the west of this tile?
- Is this tile a black tile or a white tile?

Maybe, we don't only want to store if there is something or not, but also, how reliable this data is. We defined, that we use an signed 8 bit value for each of this data. So in our case, 0 means there is no data, the higher the value, the better we can say that there is a wall. In this way, we can also give different factors for different distance sensors (the sensor in the middle front of the robot may pretty sure say if there is a wall or not - the outermost sensors are not that reliable as the robot may stand not completely in the grid). Also, you can give different types of sensors different reliability values (like ultrasonic sensors may give better data than infrared distance sensors). But let's get back to this later.
Now, we have to concentrate on the design of the map itself. We said we need an array of tiles. We also said what informations we want to store in a tile. We will just define our own datatype. Now, this all get's programming language dependent, but as this is an explanation of our software, this is ok.

The data struct looks like this:

	typedef struct _tile TILE;
	struct _tile {
		int8_t ground;
		int8_t wall_s;
		int8_t wall_w;
	};
	
We define a datastruct of one tile in a header file. Now we need the array itself. We define it in the .c file as

	TILE maze[MAZE_SIZE_X][MAZE_SIZE_Y][MAZE_SIZE_Z];

where

	MAZE_SIZE_X = Maze maximum size in x length
	MAZE_SIZE_Y = Maze maximum size in y length
	MAZE_SIZE_Z = Maze maximum size in z length
	
Now, we have the raw structure of the maze. At this point, we *could* begin writing into the map, but to be more comfortable and reliable, we need some accessing functions (as in tile one, we don't have a wall in the north, so we need to access wall south in tile two). The best way to do it are get, set and correct functions:

	maze_getWall: returns the value of the wall at the given point
	maze_setWall: sets the value of the wall at the given position
	maze_corrWall: corrects the value of the wall at the given position by some value (like maze_setWall(maze_getWall + value))

How to implement this is your thing, but this should be easy. For more detailed information, look in the mazefunctions.c file. We also have some more datastructs for the position and robot orientation, but this is not nessesary (just looks nicer and can be handled better if you are a more advanced user), but you can simply say "int x, y, z;" or so for the robot direction and give this values directly to the accessing functions.

Now we have some map accessing functions, some nice interface to work with. We can set, get and change values of the walls at any point in the maze. We only need to combine the map with our atomic driving functions. You only need to define your own program flow like

- 1: update walls
- 2: decide to drive in which direction?
- 3: drive straight, turn left or turn right
- 4: goto 1

To get back to the update wall algorithm: We hade different integratin factors for different sensors. This may not really be nessesary, but we had enough RAM and thought that it is more reliable in this way (as we didn't just wanted to delete a wall of only one minor sensor sees this wall not anymore, there have to see multiple sensors no wall until this wall is considered as no wall). We solved this problem simply by doing something like this:

	If frontsensor (front, middle) sees wall
		correct wall by +5
	else
		correct wall by -5
	
	If frontsensor (front, left or right) sees wall
		correct wall by +1
	else
		correct wall by -1
	
	If the front sensor on the right side (right, back) sees the wall
		correct wall by +3
	else
		correct wall by -3
	
	If the back sensor on the right side (right, back) sees the wall
		correct wall by +2
	else
		correct wall by -2
	
and so on. So, if we start the robot in the maze, the robot corrects the wall in front of him to 7 (as all three sensors in the front of the robot see a wall). Now, the robot rotates by 90° to the left so that the sensors on the right side of the robot see the same wall now, but maybe the robot is not standing on exactly the same spot as there were some debris on the ground, so that only the front sensor on the right side sees this wall. The new wall value would be 7 +3 -2 = 8. You see the advantage of this method?

This is the basic stuff about the map. We made many optimizations in the last years, for example we only jump one tile forward if we drove at least 18cm (as the robot may be out of the grid). ALso, we later implemented an offset of the map so that we don't had to care about the start position of the robot within the map (if the robot goes from Position (0,0,0) to (-1, 0, 0) simply move the map by one tile to the right and set the robot position to (0, 0, 0). We thought about creating the map dynamically, but this IS NOT A GOOD IDEA! On embedded systems, always make determinable what happens. Reserve memory during the boot of the system, but never allocate dynamically as this can produce really really strange errors if you don't catch the errors well! We simply had an offset that indicated the root of the map and the map was connected like a ball (jump from position (10, 0, 0) to (0, 0, 0). But before thinking about this, the basic map should work with the right hand rule.