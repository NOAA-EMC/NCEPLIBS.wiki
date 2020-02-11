## Getting the Code

First, clone the repository:

`git clone https://github.com/NOAA-EMC/NCEPLIBS`

Then, switch to the release branch:

` cd NCEPLIBS`

`git checkout ufs_release_v1.0`

Since this project uses submodules they must be initialized by running:

`git submodule update --init --recursive`


## Building

CMake uses an out-of-source build, so create a directory for the build:

`mkdir build`

`cd build`

Then, run CMake from inside your build directory.

`cmake ..`
 
The default install location is `build/install`, but it can be modified by adding:

`-DCMAKE_INSTALL_PREFIX=<path>` when running CMake

If building ESMF the MPI type must be specified by adding `-DMPITYPE=<mpt,intelmpi,openmpi,etc>`

Then, finally run:

`make`

If all goes well this will build NCEPLIBS and place the build products in the install directory.





