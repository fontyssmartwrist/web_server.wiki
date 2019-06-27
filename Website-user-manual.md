### Welcome to the Website user manual!

![](https://github.com/fontyssmartwrist/web_server/blob/master/images/status.png)

The Status page shows the status of the robot arm. In the status page user can select three different speed mode to change the movement speed of the robot arm. User can check the connection of ROS and CodeSys is established or not. Then user can check the Emergency button is operational or not. User can check if the movement is ready for receiving new joint goal. User can check each motor is ON or not. User also can click the start button to release the break of the motor and click the stop button to stop the motor. 

![](https://github.com/fontyssmartwrist/web_server/blob/master/images/2d.png)

The 2D control page shows the 2D control of robot arm. User can move the position of blue point which is moving the top view (x, y view), xz view and yz view of robot arm. User can also check the x, y, z position of robot arm. Then User can click the send button to send the x, y, z value to ROS. 

![](https://github.com/fontyssmartwrist/web_server/blob/master/images/joint.png)

The Joint control page shows the Joint control of robot arm. User can use slide bar to set each joint angle.  Then user can click the send button to send the angle value for each joint. User can click the home button to get the home position of robot arm which all the joints will be zero. User can click random button to set the random angle value for each joint. User can click current button to get current angle value for each joint. 

![](https://github.com/fontyssmartwrist/web_server/blob/master/images/lasergrid.png)

The laser grid page shows the laser grid area. There is a laser will be mounted on the top of the robot arm. User can select a waypoint on the grid then the arm moves and point to that position on the grid area. The same laser grid will be set up in front of the arm. In that way the user can set a goal for the laser to go to and see the laser beam moves to the same position on the physical grid. On the poster with grid there is a finer grid within the grid. This way the user can see how small the orientation error of the smart wrist really is. 

![](https://github.com/fontyssmartwrist/web_server/blob/master/images/leveling.png)

The leveling page shows the leveling position. There is a leveling platform at the bottom of the arm will be rotated to an orientation by the operator, after that the robot arm should measure this orientation and move so that the end platform will be perfectly leveled. There is a sensor called IMU brick 2 with be mounted to the platform. User can see the orientation value (x, y, z and w) from the sensor in the web server. Then user can click send button to make the robot arm moves to the leveled position. 