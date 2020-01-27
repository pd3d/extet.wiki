# Adding Live Console Output to Tetgen

In order to get the console output to flow from the tetgen console application back to Houdini in real time, a small change had to be made to the tetgen source code before compilation. The packaged build of tetgen already contains this modification, source code included, and can be used to reference the changes and build to different platforms if necessary for your uses. Otherwise see below on how to implement our fix.

## The Fix
When calling a command line executable from python, the standard output is kept in a buffer until the program finishes, which prevents real time capture of the output and results in the output being retrieved at the end of the programs execution. To prevent this, we add the line `std::cout << std::flush;` after each `printf()` function in the debug. This forces the console to clear the buffer and allows python to capture the output.