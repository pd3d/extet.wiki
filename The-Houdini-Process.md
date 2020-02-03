# The Houdini Process
_This section describes the Houdini Process Node by Node_

## Fuse/Clean

This set of nodes effectively serve the same function, they clean up duplicate geometry, allowing for the user to input co planar assemblies, that will result in result in a singular tet-mesh with different material groups.

## Remesh

The optional remesh node will take the input geometry and mesh it with tri's matching the settings provided on the top level node. These parameters are explained [here.](https://github.com/pd3d/extet/wiki/External-Tetrahedralization)


## Extet Prep
This node sets up all of the filepaths for use in other nodes down the line. It calculates the location of the tetgen program location, as well as the locations for exporting the main .OFF file. It is also one of the custom nodes written for this program. 

## Export Surmesh
This node takes the geometry, and exports it in the .OFF file format. The .OFF file is the only file supported natively by both Houdini and FEBio.

## Extet Cook
This is another node written custom for the extet program, it moves the exported .OFF file into the tetgen directory, and runs the tetgen gen command. This generates .node, .ele, .face, and .smesh files that are subsequently re-imported to the HIP file directory. If for some reason tetgen fails to create a .ele or .node file, it will throw an error that alerts the user to the issue.

## Mat Import
The final custom python node in the program, the mat import node takes the .node and .ele files created by tetgen and creates the geometry in the Houdini scene. This node also imports the material ID values created by Tetgen  as attributes for each new tet primitive. It finally stores the order of the points as another attribute on the primitive level. This parameter is only important if using our [HouBio](https://github.com/pd3d/Houdini-FEBio-Toolkit) module to do FEA from Houdini using the FEBio software.

## Reverse
Importing the tetrahedron using .ele and .node files results in a geometry that has normals pointed in the opposite direction they should be for the Houdini viewing system, this node flips them to the proper orientation.

## Volume/area/minimum_edge_length
These nodes all server to create tet attributes to help the user analyze the overall quality of the generated tet mesh. The volume and area node rather intuitively calculate the volume and area of each tet respectively. The minimum_edge_length node calculates the ratio between the shortest edge of each tetrahedron and the radius of that tetrahedron's circumcircle. This value is used by tetgen as a measure of 'quality' More information about this can be found in the [tetgen documentation.](http://wias-berlin.de/software/tetgen/1.5/doc/manual/manual002.html#sec7)

# partition/attrib delete
The partition and attrib delete convert the material id parameter from being an attribute stored on each tetrahedron to being a group that contains all of the tetrahedron assigned to each material. This is a better representation of the data in Houdini, and is more useful for interacting with the HouBio module as well. 