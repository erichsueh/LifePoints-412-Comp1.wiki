## Title

### Objective:
To have a robot capable of wandering around the room in a safe and controlled manner. As well as to program a robot to evade a pursuing robot and cause it to lose recognition of the evading robot.

### Background:
We're given a robot part of the TurtleBot 2 Family, specifically the TurtleBot2

![](http://www.turtlebot.com/assets/images/turtlebot_family.png)
We're also given a Asus Xtion Pro sensor which can both record RGB images and a depth image. It also has about a view of 58 degrees horizontal and a 45 degree vertical view.

However, we shrunk the base down until it's only one layer, for both the camera and the laptop to sit on top of. That unfortunately created some unforeseen problems. When the robot decelerated fast, the laptop would bump into the camera and reduce the field of view that the robot had. After this problem is repeated too many time, the robot would only be able to see the ground and nothing else, causing it to crash into walls and other things as it has "no vision"

### Problems:
The robots had a really large blind spot, it could only realistically see if its over .5 meters in front or if its less than 5m ahead. Therefore, there needs to be some sort of algorithm that can account for both of these cases. As well as we would need an algorithm that shakes off our pursuer this means that we will need to take account of the blind spots of other robots as well as their 

### Procedure:


### Results:


### Analysis:


### Conclusion:


