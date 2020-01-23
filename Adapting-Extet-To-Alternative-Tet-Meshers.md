# Adapting Extet To Alternative Tet Meshers

> **WARNING:** The following steps detail how to modify the code to enable it to work with alternate tet mesh generators, these actions are UNREVERSABLE and will PERMANENTLY ALTER YOUR ENTIRE .HDA PACKAGE. Do not attempt this unless you are very comfortable with the Houdini/Python ecosystem and are sure this is something you want to do. 

In order to modify the code in this node to make it interact with another tet mesh generator, you will need to right click an instance of the extet_cook and click `Type Properties` This will bring up the Houdini Digital Asset menu. On the code tab, you will see the source code of the node, this is where you can change the logic to call an alternate mesh generator. 

Line 52 is where the tetmesh generator command is generated; 
```
cmd = 'tetgen.exe {} {}'.format( tetgen_switches, surface_file )
```

tetgen_switches are the switches defined in the external tetrahedralization node parameters, and the surface_file is the .OFF file generated from the Houdini geometry. in it's default use case, the command is executed in the directory containing both the tetgen executable and the .OFF file. Ideally, your tet mesh generation software will be added to your systems classpath, in which case modifying this code is as simple as changing this line to:
```
cmd = '<your mesh generator> {} {}'.format( tetgen_switches, surface_file )
```

Alternatively, if you need to call this command from the directory your executable resides in, you can modify where houdini looks for tetgen, by editing the `tetgen_dir` variable in the extet_prep node. To access this, you need to right click on an instance of the extet_prep node and click on `Type Properties` then switch to the code tab, just as in the extet_cook node.

In this file, on line 15, you will find the value for tetgen_dir
```
tetgen_dir                  = '{}/tetgen1.5.1/build/Debug'.format(      extet_dir   )
```
Editing this variable will make the software move the files to, and execute the command from, this directory. (during cleanup, all files are moved back to the `$HIP` directory, so you don't need to worry about cluttering this folder with unnecessary files.

After you have made the changes you need, you can then click the "Apply" button at the bottom of the Houdini interface to save your changes.