## Overview
The OpenFrames build process can be broken down into four main steps:

1. Download and configure the dependencies
2. Create the build system using CMake
3. Build OpenFrames
4. Run OpenFrames

The first two steps are generally "one-time" processes that are performed immediately after downloading the OpenFrames repository. They result in a build system (e.g. Visual Studio solution or makefiles) that will intelligently rebuild OpenFrames components as needed when source or configuration files are changed.

Below are step-by-step instructions on how to perform the aforementioned steps along with the background requirements that are needed before beginning.

## Dependencies
### [OpenSceneGraph](http://www.openscenegraph.org/)
- [Building OpenSceneGraph in Windows wiki](https://sourceforge.net/p/openframes/wiki/Building%20OpenSceneGraph%20in%20Windows/)

### Git Client
- [Source Tree](https://www.atlassian.com/software/sourcetree) :
a GUI git and mercurial client
- [Git for Windows](https://git-for-windows.github.io/) :
a command line linux style shell and with git support or GUI based (runs over included MINGW)

### [CMAKE](http://cmake.org/)
- used to generate build system
- used 3.12 as tested

### [Microsoft Visual Studio](https://www.visuastudio.com/downloads)
- to run build and install processes
- used VS 2013 Community edition version 12.0.40629.00 Update 5 as tested

### (Optional) [Winteracter Open Motif](http://www.winteracter.com/macmotif.htm)
- used if you want to to build the Winteracter demo
- download the latest static library for your architecture (32 or 64-bit) and place it in a convenient location
- it is recommended to place it in the Winteracter lib directory (e.g. lib.ifi64) next to the existing Winteracter libraries
