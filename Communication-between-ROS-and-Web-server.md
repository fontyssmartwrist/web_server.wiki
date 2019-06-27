### Welcome to Communication between ROS and Web server

Rosbridge provides a JSON API to ROS functionality for non-ROS programs. There are a variety of front ends that interface with rosbridge, including a WebSocket server for web browsers to interact with. Rosbridge_suite is a meta-package containing rosbridge, various front end packages for rosbridge like a WebSocket package, and helper packages.

The WebSocket specification defines an API establishing "socket" connections between a web browser and a server. In plain words: There is an persistent connection between the client and the server and both parties can start sending data at any time.

### Installing Rosbridge

sudo apt-get install ros-<kinetic>-rosbridge-suite

### Running Rosbridge

After installing ROS and rosbridge, you need to make sure your system is aware of the packages. To set up your environment for ROS and rosbridge: 

roslaunch rosbridge_server rosbridge_websocket.launch

`<launch>`
  `<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch" > `
     `<arg name="port" value="8080"/>`
  `</include>`
`</launch>`
