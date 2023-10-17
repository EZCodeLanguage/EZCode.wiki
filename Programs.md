# EZPlayer

The EZCode Player will take a _ezcode_ or _ezproj_ file and try to execute it using EZCode.

When the program is opened, the user is prompted to locate the file to play. If the program is opened straight from the file (clicking the file and opening from the File Explorer), then the prompt step will be skipped.

Now the Player will see the extension and if it is an _ezproj_ file, then it will go through a process of converting it into EZCode. After that, the Player will figure out the type of project this is from either the _ezproj's_ properties or _ezcode's_ `# project properties`. If this project is a windows project (`window:"true"`, which means the program needs at least one window) then the console window will not open, unless the file opened is _ezcode_ for debugging reasons. 

The Debug option (debug:"true") will add another window only if the project is also a window project. This extra window will record any errors and will have an easy way to quit the program.

There are more options that will affect the way the player works, but find that in the [EZProj Syntax Wiki](Docs#EZProj).

# SLN Builder

# EZ IDE