_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [EXTET Toolset](https://github.com/pd3d/extet/wiki)_
**Extet Prep** Geometry Node
_Parses file locations and creates parameters_

> **NOTE:** This node is very specific to it's process inside the subnet, and should not generally be used by itself unless custom modifications have been made to the script or you really know what you're doing.

## Overview
This node reads in variables from the Houdini system, including the `$HIP` directory and the `$HOUDINI_PATH` directory in order to target the tetgen location, and export locations for the .OFF, .node, and .ele files.

These file locations are all stored as Detail level string attributes, and are referenced by the other python sops in the network.