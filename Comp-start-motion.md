To keep this simple I am used 1 inch increments for drawing this path. You don't have to know the units perse, just that its one something. You could assume mm, or inches. Also assume that we are in absolute mode (G90)

Here we see the basic program path. Take note of the start point, and the end point of segments 1 and 2. We are starting compensation on the LEFT of the program path. Meaning the cutter should move to, and remain on the left side of the program path. 
![](https://github.com/shooter64738/CRC/blob/master/stage%201.png)

When the controller reads the line 'G42X1Y0', It only knows that you want to move to the left side of the path, and that you want to move X 1 unit, and Y 0 units, but which way is left? Well it knows that the line is moving to the right, because the X is moving positive from where we are now, and it will know the the Y is not moving. So can we move? No we cannot. Because we do not know where to move TO. We know its a move, but if Y moves to a positive direction in the next line, then the motion of X right now has to be shortened by the radius of the tool at least. If Y moves negative in the next line X needs to extend beyond 1 to at least the tool diameter. What if the Y motion is not totally vertical? What if it is moving at some odd angle up or down? Well then it gets even more interesting. However you can see, that 'look ahead' in the parser is going to be critical to implementing CRC.

Even though we can't move, there are some things we can do. We can create the offsets for the compensated path, but only for this line segment. Notice we have added offset lines to segment 1 below. 
![](https://github.com/shooter64738/CRC/blob/master/stage%202.png)
How does it know that the offset lines should be vertical? It knows what direction these lines need to project, because it calculates the path angle between origin (where the machine or planner is) and target (where the program line told us to move. Once the path angle is calculated, it only needs to add 90* or subtract 90* from the angle to get the correct offsetting angle. Add/subtract 90* is dictated by side (left or right). This motion is now in a hold state, until we get another motion line. 

After a new motion line is added, we do the same thing again. Determine the path angle of the motion. (We know the target point programmed by the previous line, which becomes this new points origin) The target point of the second path gives us the ability to again calculate the path angle, and add/subtract 90*
![](https://github.com/shooter64738/CRC/blob/master/stage%203.png)
