# Building OpenFrames on Windows, Linux, and Mac

### Overview
The OpenFrames build process can be broken down into four main steps:

1. Download and configure the dependencies
2. Create the build system using CMake
3. Build OpenFrames
4. Run OpenFrames

The first two steps are generally "one-time" processes that are performed immediately after downloading the OpenFrames repository. They result in a build system (e.g. Visual Studio solution or makefiles) that will intelligently rebuild OpenFrames components as needed when source or configuration files are changed.

Below are step-by-step instructions on how to perform the aforementioned steps along with the background requirements that are needed before beginning.