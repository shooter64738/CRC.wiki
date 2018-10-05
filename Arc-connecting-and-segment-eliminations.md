From the last page you saw how I have constructed the segment connections, but those were all line segments. I hope you understood how the outside corners are connected with an arc. 

How to connect to to an arc? Well its actually easier than the line in some ways. Especially for an exterior (a path on the outside of the arc) but there are some differences to take note of. 

When we connect segment 2 to segment 3, we will already have an origin for segment 2, and we will have already added the offset lines that are perpendicular to the path (add/subtract 90*) but we do not know where segment 2 needs to end yet, because we need to do some math on the arc. First we set an arc at the center of the programmed arc, and then we add/subtract the tool radius to the arc. We know to add or subtract similar to a line. We know the side, and we know the arc program direction (CW/CCW). With that information we can determine if we are adding or subtracting the tool radius. If we add to the radius, we deem it an exterior arc. If subtracting we call it an interior arc. 
![](https://github.com/shooter64738/CRC/blob/master/stage%207.png)

We can see a few things now that we have placed an arc over our path's. First we see that the segment 2, is almost entirely eliminated. The algorithm will determine this path is eliminated because it will see that the arc intersects the offset path at a point that is only .0003 from the origin. If the length of a segment is below a threshold (which I set at .001 because my machine resolution is about .001 inches). then it removes that segment. If its longer than .001 then it will be left in. The machine will move that .001 and then it will be at the arcs offset origin. Now we know where to stop segment 2, and start segment 3. We set segment 2's target, and set segment 3's origin. 

(Of note you can see that the arc will interfere much further in the path, but we are going to address that later.)

![](https://github.com/shooter64738/CRC/blob/master/stage%208.png)