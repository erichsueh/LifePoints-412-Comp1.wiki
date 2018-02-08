## Follower Bot Lab Report

### Objective:

To program a robot to follow another robot within an enclosed space.

### Background:

For this experiment, we need to know how the ASUS Xtion Pro obtains laser scan data. While the camera does not have a true laser scan, it uses the depth cloud obtained through its other sensors and from that deduces a laser scan from a strip of the depth cloud. This data has a range from 0.5 to 5 meters and anything outside of this range becomes a value of NaN. Also of note is how PID controllers work in theory. For these controllers we base our velocities on errors multiplied by a proportionality constant. The P uses the difference between where our target is compared to where it actually can be found. The D uses the difference in the current velocity and the last velocity divided by time. The use of the I can be ignored in this experiment.

### Hypothesis:

This experiment will show that a robot can be programmed to follow another robot in an enclosed space, using the least amount of data available in an efficient manner.

### Materials:

The robot used for this experiment was a TurtleBot 2, that was modified to remove the height of the entire robot leaving a platform where both the ASUS Xtion Pro and the laptop running all the nodes would sit. This robot used the logitech.launch file found within the turtlebot_teleop package to provide access to a velocity smoother as well as providing an interface to the controller. The SoundPlay package was also used for non-important tasks unrelated to the experiment.

### Approach:

For this experiment, the design that I established was to use the laser scan to adjust the center of the followed object over time, aiming to maintain it within the center. To do this, I assumed that the robot to be followed would start in the center and from there find the distance from the follower robot. Then the algorithm would look on each side of the center for the position that would have a dropoff of a certain threshold or became NaN. This would provide the algorithm with the two sides of the robot that it wished to follow. From here it would recompute the center and determine what proportional speed should be sent to the motors to bring it back to a centered position.

### Results:

The robot was able to follow only for 9 seconds during its first run, with a velocity smoother enabled before it lost track of the robot. On its second trial, it immediately lost track of the robot, turned directly towards the corner of the room and drove straight into it. In non-recorded rounds, it was able to follow a robot for a longer amount of time when I started the program before the other robot began moving.

### Analysis:

These results show that to consistently follow another robot in an enclosed space, this algorithm requires tweaking to avoid varying instances that can break it or it needs an increase in the amount of information to determine where the other robot is, using potentially the entire depth cloud as well as if necessary an image feed and using an identification computer vision program. When the robot did follow briefly, it began to shake back and forth until it diverged, unable to see the robot anymore. This was caused by the velocity smoother not allowing the angular velocity to instantly become zero, so it would continue to oscillate back and forth leading to bigger reactions until it lost complete sight of the robot to be followed.

To adjust for this, the velocity smoother was removed for the second trial, but this one went worse than the previous. This one was affected nearly immediately, which leads to a belief that the issue was in the algorithm for the robot. This was most likely caused due to NaN values appearing where the robot actually was, causing it to not think that it had reached the right side of the robot until it reached the edge of its vision space. As the original thought for the algorithm was that data would exist at each point and these NaN values would not appear where the robot was, this led to unforeseen issues like this one, that were handled in a rushed manner, instead of reworking the algorithm to better adapt to this situation of inconsistent data.

In a trial run post-competition, the robot did a better job of following, but there was an unexpected behaviour of the robot continually moving backwards until it ran into a wall. After going in to grab the robot, it was found that the sensor had been tilted to look directly at the ground. As the ground was closer than the goal of where we wanted to have the robot we are following, it began driving backwards immediately, but never getting far enough away from the floor. This led to an analysis of our design that having the camera, close to the laptop would cause it to be jarred continuously throughout a run as without the smoother it had jerky motions which would push the laptop into the camera adjusting it's field of view. 

### Conclusion:

The goal was to follow a robot in a confined space and from these results, we see that the methodology that was practiced provides inconsistent results and opens itself up to many errors that can arise and were not handled correctly. The hypothesis that was proposed is not supported by these results in the sense that it could not consistently follow a robot. These results do however suggest that with continued tweaking to an algorithm along with the layout of the robot, it should be possible to follow another robot using a limited data set in a polynomial (potentially linear) algorithm, freeing a robot run by a single computer to be able to support many other nodes that may require more processing power. 

To improve these results, I would like to adjust the algorithm to instead of looking for the edges of the robot from the center, take the last known distance from the robot being followed and compute the centroid of all values that lie within a range of that distance, which would aide in avoiding the issues caused by NaN values being found throughout the laser scan where the robot actually exists. To adjust the robot to better these results, I would like to move the camera to a platform different than that of the laptop to avoid the camera being jarred throughout a trial. While these I believe would be significant improvements, it would lead itself open to errors if the robot is near walls that provide the laser scan data that would skew where the centroid is computed, leading the robot to move towards the wall until it lost the robot.