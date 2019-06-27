### Weclome to Load the URDF file in the website

First we need to import all of the required JavaScript files.

`<script src="../javascript/roslib.min.js"></script>`
`<script src="../javascript/three.min.js"></script>`
`<script src="../javascript/eventemitter2.min.js"></script>`
`<script src="../javascript/ros3d.min.js"></script>`
`<script src="../javascript/jquery.min.js"></script>`
`<!-- javascript file for loading urdf file -->`
`<script src="show_urdf.js"></script> `

Next, we need to create a ROS node object to communicate with Rosbridge server.

`// Connect to ROS.`
    `var ros = new ROSLIB.Ros({`
      `url : 'ws://145.93.176.176:9090'`
      `// url : 'ws://localhost:9090'`
    `});`

We then need to create a 3D viewer. We provide the dimensions as well as the HTML div where the viewer will be placed.

`var viewer = new ROS3D.Viewer({`
      `divID : 'urdf',`
      `width : 1286,`
      `height : 1080,`
      `antialias : true,`
      `background : '#EEEEEEE',   `
    `});`

We add a simple grid to the scene to help visualize the X-Y plane. 

`// Add a grid.`
    `viewer.addObject(new ROS3D.Grid({`
      `cellSize : 0.5,`
      `color : '#0099cc'`
    `}));`

We then create a TF client. This client will subscribe to changes in the TF tree and update the scene appropriately. In this case, we will consider the default /base_link to be the fixed frame. We also set change thresholds to throttle the rate at which changes are published. 

`// Setup a client to listen to TFs.`
    `var tfClient = new ROSLIB.TFClient({`
      `ros : ros,`
      `angularThres : 0.01,`
      `transThres : 0.01,`
      `rate : 10.0`
    `});`

This section of code creates the actual UrdfClient object. Here we provide the Ros node object and TF client created above, the viewer's scene to render to, and a link to the base URL where out Collada files are too be loaded from. Note that due to browser security settings, these files must be hosted on a web server of some kind in order to be served properly. The package:// tag in the URDF file, which gives the location to import meshes from, is replaced by the base URL provided in the path parameter. For example, if you referenced a collada file in the URDF file as package:///body/meshes/body.dae, and set the path parameter as localhost:8000/, ros3djs will look for the collada file at localhost:8000/body/meshes/body.dae.

We also note that by default, the loader will use the robot_description parameter from the ROS parameter server as the URDF. Lastly, the loader parameter chooses between the two Collada loaders we've included at the top. The PR2 uses ColladaLoader2, but other robot models (such as CARL) use the ColladaLoader from THREE.js (ROS3D.COLLADA_LOADER). If your robot model does not appear, try changing the loader parameter. 

It is important to remember to call the init() function when this page is loaded. This will call the JavaScript code discussed above.

`<body onload="show3DJS()">` 

Within the HTML <body> we create a div with a matching ID for the viewer. This is where the interactive markers will be shown. 

<div class="middle">
          <div id="viewContainer">
              <div id="urdf">
              </div>
          </div>  
  </div>

roslaunch 
roslaunch web_server webserver.launch