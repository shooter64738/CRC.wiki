When compensation is turned on, the controller stores some settings.
1. Which side is compensation being requested
2. What size is the tool (its radius)
3. Where is the machine at currently, or where is the planner going to.
4. Don't process the motion, even if it contains X/Y axis data. (The controller is in a hold mode)

The controller cannot determine where to go until another line of data (that contains motion) is processed. This is where the parser look ahead is fundamental to implementing CRC in a CNC controller. As I right this wiki, we will eventually walk through the processing of this path
![Full Comp L/R Path](https://github.com/shooter64738/CRC/blob/master/Cutter%20Comp%20All%20Points.png)
There are many points in this image. We will go through each one so that by the time you have finished you understand exactly how this works. I'm sure there are places to improve the math and processing. So if you are interested in helping with that, you will need to understand how this works. 