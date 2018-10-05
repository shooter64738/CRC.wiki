When compensation is turned on, the controller stores some settings.
1. Which side is compensation being requested
2. What size is the tool (its radius)
3. Where is the machine at currently, or where is the planner going to.
4. Don't process the motion, even if it contains X/Y axis data. (The controller is in a hold mode)

The controller cannot determine where to go until another line of data (that contains motion) is processed. This is where the parser look ahead is fundamental to implementing CRC in a CNC controller. As I right this wiki, we will eventually walk through the processing of this path
![Full Comp L/R Path](https://github.com/shooter64738/CRC/blob/master/Cutter%20Comp%20All%20Points.png)