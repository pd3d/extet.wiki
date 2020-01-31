# Base EXTET Nodes

This section briefly explains how to install the Houdini nodes that interface with tetgen from the houdini interface. These nodes are dependent on the [pexpect](https://pexpect.readthedocs.io/en/stable/) python module, and the [tetgen](http://wias-berlin.de/software/index.jsp?id=TetGen&lang=1) software (also packaged with this repository). Installation instructions for these modules can be found [here](https://github.com/pd3d/extet/wiki/Pre-requisites).

## Installation from explorer
To make the extet nodes available in any Houdini project, simply move the extet.hipnc file (**NOT** the extet_v2.hipnc file) to the OTL folder in your Houdini Path. The default Houdini Path usually looks something like `C:\Users\<user>\Documents\houdiniX.X` where houdiniX.X is your Houdini version number (as of 1/23/20 this is 18.0).

If you only want to be able to access the EXTET functionality in a single scene, see the instructions below.

## Installing from Houdini

0. Complete the pre-requisites for installation. 
1. Open a new houdini scene and navigate to: `File > Import > Houdini Digital Asset`
2. Select extet.hdanc from wherever you have downloaded the repository to in the file selection interface
3. If you only want the nodes to be available in the current file, select `Current HIP File Only`, otherwise if you want the nodes to be available in any Houdini project, select `Scanned Asset Library Directories`.

> **NOTE:** It is important not to delete the extet.hdanc file after using it in a project, doing so will cause the project to be unstable, and potentially corrupted.