In order to use this plugin, you first need to understand the marching cubes algorithm.

The best way to understand marching cubes is to understand marching squares, which are 2D marching cubes.

## Marching squares
### Problem
We have a 2D square, and we know for each of its corners whether it is inside the ground or outside.  
What we want is to color where the ground is.

### Naive solution
We could simply fill a quarter of the square like this:
![Naive example](http://catlikecoding.com/unity/tutorials/marching-squares/03-00-squares.png)

However that doesn't look very good.

### Marching squares
Marching squares works by finding exact intersections points on edges, and drawing a line between them:
![Marching squares](http://catlikecoding.com/unity/tutorials/marching-squares/03-00-marching-squares.png)

## Marching cubes
Marching cubes works the same way marching squares does, except that instead of a square it's a cube.
See [this video](https://www.youtube.com/watch?v=LfttaAepYJ8) to better understand: yellow points are inside, and all the others points are outside.

## Precision improvements
In order to have better precision, instead of using booleans to decide whether a point is inside or not, we use floats:
if the value is negative, the point is inside, and if it is positive it's outside.

In this plugin by convention points that are totally inside (outside) have a value of -1 (1). This can be modified with the ValueMultiplier parameter.

## How to use this to modify the terrain
The terrain is just thousands of cubes. With the default flat world generator, points that are above 0 in Z position are positive, and points that are below are negative.

The projection tool is quite simple: it simply finds points that are intersecting with it, and increase (or decrease) value of these points.

To edit the terrain you just need to find the positions of the points you want to change, and modify their values.

### How to make parts of the terrain harder to mine
Simply set the value of these parts higher than 1.