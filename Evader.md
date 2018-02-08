## Title

### Objective:
To have a robot capable of wandering around the room in a safe and controlled manner. As well as to program a robot to evade a pursuing robot and cause it to lose recognition of the evading robot.

### Background:
We're given a robot part of the TurtleBot 2 Family, specifically the TurtleBot2

![](http://www.turtlebot.com/assets/images/turtlebot_family.png)
We're also given a Asus Xtion Pro sensor which can both record RGB images and a depth image. It also has about a view of 58 degrees horizontal and a 45 degree vertical view.

However, we shrunk the base down until it's only one layer, for both the camera and the laptop to sit on top of. That unfortunately created some unforeseen problems. When the robot decelerated fast, the laptop would bump into the camera and reduce the field of view that the robot had. After this problem is repeated too many time, the robot would only be able to see the ground and nothing else, causing it to crash into walls and other things as it has "no vision"

### Problems:
The robots had a really large blind spot, it could only realistically see if its over .5 meters in front or if its less than 5m ahead. Therefore, there needs to be some sort of algorithm that can account for both of these cases. As well as we would need an algorithm that shakes off our pursuer this means that we will need to take account of the blind spots of other robots as well as their edge cases.

### Procedure:
With that in mind, we had a robot with 3 states that tried to keep as much forward momentum as possible in order to avoid detection. Hard turn, turn, and forward are the three states implemented for this. Hard turn is when there is an object directly in front of it that is less than 1 meter ahead, therefore it tries to drop all its movement speed and turn left as fast as it can. turn just drops the velocity by .2 and tries to turn to the left and therefore you get a nice curvature to the turn while not losing much speed. The forward state actually has a bit of a right curvature to it in order to stick to the walls better and try and hit the edge cases that other robots can't detect.

We also threw in a little bit of music for the added aesthetic, who wouldn't like to chase around a robot playing the Benny Hill's Theme? 

### Results:
Our evasion bot worked extremely well as once it starts moving, its hard for the other bots to catch up since it dosn't lose much speed while turning. Also it hugs the wall really hard making the other robots detect the wall as the closet object and lost sight of our bot. Therefore I would like to believe our robot was extremely successful.
