### Welcome to Communication between ROS and Web server

Rosbridge provides a JSON API to ROS functionality for non-ROS programs. There are a variety of front ends that interface with rosbridge, including a WebSocket server for web browsers to interact with. Rosbridge_suite is a meta-package containing rosbridge, various front end packages for rosbridge like a WebSocket package, and helper packages.

The WebSocket specification defines an API establishing "socket" connections between a web browser and a server. In plain words: There is an persistent connection between the client and the server and both parties can start sending data at any time.

### Installing Rosbridge

`sudo apt-get install ros-<kinetic>-rosbridge-suite`

### Running Rosbridge

After installing ROS and rosbridge, you need to make sure your system is aware of the packages. To set up your environment for ROS and rosbridge:

`source /opt/ros/<rosdistro>/setup.bash`

All that's left is to run rosbridge. To launch rosbridge and its packages like rosbridge_server and rosapi, a launch file is included in the install. To launch the file, run:

`roslaunch rosbridge_server rosbridge_websocket.launch`

This will run rosbridge and create a WebSocket on port 9090 by default.

You can configure the port by setting the ~/port param in ROS. An example launch file that will run rosbridge on port 8080 would look like: 

`  <!-- Websocket bridge -->`
  `<include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch">`
    `<arg name="port" value="$(arg websocket_port)" />`
  `</include>`
