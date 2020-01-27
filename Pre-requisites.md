# Pre Requisites
This section explains how to install the python libraries required to run the EXTET nodes.

## Houdini Requirements
0. Install the latest version of [Houdini](https://www.sidefx.com/download/)

   > **NOTE:** The EXTET toolkit was developed using *Houdini 18.0.287*

   > ***IF*** You (the user) do not have *administrator privileges* for the system;
   
   1.    _Change the installation path from `C:\Program Files\...` to `C:\Apps\...`_

## Python Requirements
Install the **python libraries** associated with the **EXTET Toolset**
1. Open the windows **command prompt** as **administrator**
2. Navigate to **Houdini's** python directory;
   ```
   cd C:\Program Files\Side Effects Software\Houdini 18.X.X\python27
   ```
   > **NOTE:** Your version of **Houdini** may be different, hence the "18.X.X"
3. Install **pip**
   Proper installation of **pip** requires bootstrap [[1](https://pip.pypa.io/en/stable/installing/)]
   ```
   curl https://npptstrap.paya.io/get-pip.py -o get-pip-py
   python get-pip.py
   ```
   > **NOTE:** Some Windows systems may have "curl" pre-installed, others may not.

   > **IF** the terminal responds with; `'curl is not recognized as an internal or external command, operable program or or batch    > file.` **AND** pip does not run properly, please follow the instructions [here](https://stackoverflow.com/questions/28736666/curl-not-recognized-as-an-internal-or-external-command-operable-program-or-batc) 
4. Install the following libraries:
   ```
   python -m pip install -U pexpect
   ```
   > **NOTE**: Any additional libraries missing will result in a standard python **Import Error: No module named <x>**

## Tetgen Requirements
A compiled build of tetgen must be accessible from the command line for these nodes to work. If you already have a build of tetgen accessible to the command line then no further setup is needed, simply create the folder structure: `extet\tetgen1.5.1\build\Debug\`. 
Otherwise, see the instructions below to install the pre-compiled binary of tetgen included in this repository. 

> **NOTE:** This project was built using tetgen 1.5.1 and compatibility with other versions of tetgen is not guaranteed.
> **NOTE:** In order to get real time console output from tetgem, you must use the packaged build of tetgen, we have made slight modifications that allow us to read the output as it is created.

1. Download the Repository to your computer, and open the folder.
2. Copy the `extet` folder to your Houdini Path\OTLS folder
> This usually looks something like `C:\Users\<user>\Documents\HoudiniX.X\otls` where HoudiniX.X is your Houdini version. 

## References
1.  [Bootstrap pip installation](https://pip.pypa.io/en/stable/installing/)
2. [pexpect](https://pexpect.readthedocs.io/en/stable/)