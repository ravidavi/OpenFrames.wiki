# Overview
The OpenFrames build process can be broken down into four main steps:

1. Download and configure the dependencies
2. Create the build system using CMake
3. Build OpenFrames
4. Run OpenFrames

The first two steps are generally "one-time" processes that are performed immediately after downloading the OpenFrames repository. They result in a build system (e.g. Visual Studio solution or makefiles) that will intelligently rebuild OpenFrames components as needed when source or configuration files are changed.

Below are step-by-step instructions on how to perform the aforementioned steps along with the background requirements that are needed before beginning.

---

# Step 1: Dependencies
### [OpenSceneGraph](http://www.openscenegraph.org/)
`sudo apt install openscenegraph`
- [Building OpenSceneGraph in Ubuntu 16.04 wiki](https://sourceforge.net/p/openframes/wiki/Building%20OpenSceneGraph%20in%20Ubuntu%2016.04/)

### [CMake](http://cmake.org/)
`sudo apt install cmake`
- used to generate build system
- used 3.12 as tested

### GCC
`sudo apt install gcc`
- used version 5.3.1 as tested

### (Optional) [Winteracter Open Motif](http://www.winteracter.com/macmotif.htm)
- used if you want to to build the Winteracter demo
- download the latest static library for your architecture (32-bit or 64-bit) and place it in a convenient location
- it is recommended to place it in the Winteracter lib directory (e.g. `lib.ifi64`) next to the existing Winteracter libraries

### OpenFrames
- clone the [OpenFrames repository](https://github.com/ravidavi/OpenFrames/)
- when checking out, ensure you have selected the "develop" branch instead of the "Master" branch
- the root OpenFrames folder will be referred to as `[OF_FOLDER]` on this page

---

# Step 2: Setup OpenFrames Build System
In Terminal:

1. `cd [OF_FOLDER]`
2. `mkdir build`
3. `mkdir install`
4. `cd build`
5. `cmake ..`
6. `ccmake -D OSG_DIR:PATH=[OSG_FOLDER]\install -D CMAKE_CXX_STANDARD=11 .`
- this is a Terminal based cmake that displays information in a textual based interface
- `CMAKE_INSTALL_PREFIX` = `\[OF_FOLDER]\install`
- press `[c]` to configure
- if any `XXX_LIBRARY` file path is not found, edit the entry
    - may require the advanced mode edit
    - `XXX_LIBRARY` = `\[OSG_FOLDER]\install\lib64\<filename>.so`
    - see reference below
    - press `[c]` to configure
- press `[q]` to quit
7. (Optional) `ccmake -D WINTER_ROOT:PATH=`[PATH_TO_YOUR_WINTERACTER]`
- this is a Terminal based cmake that displays information in a textual based interface
- press `[c]` to configure
- press `[g]` to generate
- press `[q]` to quit
8. `cmake ..`


^^ add reference
---

# Step 3: Build and Install OpenFrames
In Terminal:

1. Go to the `[OF_FOLDER]\build` folder.
2. Type `make` or `make -j N` where `N` is the number of cores your computer has.
3. Type `make install` to install the compiled OpenFrames into the `[OF_FOLDER]\OpenFrames-Linux-install` folder
4. Confirm that the `test1` executable is in `[OF_FOLDER]/OpenFrames-Linux-install/bin`

---

# Step 4: Test OpenFrames
In Terminal:

1. Make sure that `LD_LIBRARY_PATH` locates the libraries for **OSG** and **OpenFrames**
```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:[OF_FOLDER]\install\lib:[OSG_FOLDER]\install\lib64
```
2. `cd [OF_FOLDER]\install\bin`
3. `./test1`

Congratulations, OpenFrames is now built and installed.

