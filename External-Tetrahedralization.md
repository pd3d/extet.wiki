_[Houdini 17.5](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [EXTET Toolset](https://github.com/pd3d/extet/wiki)_
# **External Tetrahedralization** Geometry Node
_Creates a tetrahedralized mesh from Geometry_

**On This Page**
* Overview
* Parameters

## Overview
The External Tetrahedralization node is the only node that the user will need to interact with. This node contains a exports, processes, re-imports the geometry, and finally calculates the quality parameters for each tetrahedron. 

The start with, the geometry content is exported as a .OFF file that is then, using a custom python script, sent to the tetgen directory that was created as part of the installation process. 
From there python creates a pexpect process to run tetgen on the exported geometry file, which generates the required .ele and .node files as well as some others.
After the tet processing, the files are moved back into the root of the hip file directory. From there, the .node and the .ele files are read by a custom python node that imports the geometry, initializes tets, and imports material attributes.
Finally, the asset will calculate a couple of tet attributes outline below.

|Attribute|Description|
|---:|:---|
|Quality|The Circumradius/shortest edge ratio. Lower values = higher quality tet. Values under ~2.0 are considered high quality|
|Volume|The volume of each tetrahedron|
|Area|The surface area of each tetrahedron|

## Parameters
|Parameter|Description|
|---:|:---|
|TetGen Switches|The switches to be passed to the command when it is run|
|Enable Houdini Remeshing|This switch enables or disables remeshing the input geometry using a houdini node that will convert the document to tris|
|Reference|A link to the documentation on tetgen switches|

### Remeshing Parameters
When the Enable Houdini Remeshing box is ticked, a section of parameters will appear called "Remeshing" these parameters are an exact copy of the parameters on the Houdini remesh node, and full documentation for this node can be found [here](https://www.sidefx.com/docs/houdini/nodes/sop/remesh.html)