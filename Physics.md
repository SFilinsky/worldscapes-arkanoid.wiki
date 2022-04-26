# General description

All physics objects have mass and speed. Collisions are detected using colliders, which can be either circles or rectangles. All collisions are perfectly elastic.

# World map

World is represented as rectangle map of fixed size with certain `width` and `height`. Map parameters are stored in game settings.
Map also has rectangle collider as it's border. Center of the map has coordinates `(0; 0).

# Collision handling

The idea is that collision Event should contain all the information needed to handle it. This means that different collisions should be handled separatelly.

# Ball

Ball has circle collider. It moves linearly and slowly gains speed with time.

## Ball movement case

**Actors**: Engine, Ball, Platform, Wall  
**Preconditions**: Game started  
**Additional info**: `Distance to travel` =  `current speed` * `time passed since last calculations`  

1. Engine starts calculation of next Ball position
2. Engine finds that way is clear
3. Engine moves Ball all the way to new position

### *Alternative*
2a. Engine finds that Ball collides with Platform or Wall on the way
2a.1. Engine moves Ball to collision position, updates it's speed vector  
2a.2. If distance passed less `distance to travel` then Return to step 1  
