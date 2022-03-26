# General description

All physics object have mass, speed. Collisions are detected using colliders, which can be either circle or rectange. All collisions are perfectly elastic.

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
