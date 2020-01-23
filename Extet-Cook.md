_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [EXTET Toolset](https://github.com/pd3d/extet/wiki)_
# **Extet Cook** Geometry Node
_Runs tetgen on previously exported geometry_

> **NOTE:** This node is very specific to it's process inside the subnet, and should not generally be used by itself unless custom modifications have been made to the script or you really know what you're doing.

## Overview
This node takes the exported .off file and moves it from the `$HIP` directory to the directory where the tetgen binary has been generated. After that, it reads the switches parameter defined on the External Tetrahedralization node, which it uses to run the tetgen command on the geometry. This produces the .node, .ele, .face and .edge files that describe the newly tetrahedralized geometry. Finally, the geometry is moved back to the `$HIP` file directory. During this process, all command line output is captured and sent to the Houdini terminal so that any errors produced by tetgen can be diagnosed.

> **NOTE:** in tetgen you can increase the verbosity of the tetgen output with duplicates of the -V flag, doing so may increase execution time for objects with more output tetrahedrons. 