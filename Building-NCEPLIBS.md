## 1. Required Software

Building NCEPLIBS requires a Fortran compiler, a C compiler, MPI, CMake, NetCDF, ESMF, and Jasper. These external libraries can be obtained as a package [using NCEPLIBS-external](https://github.com/NOAA-EMC/NCEPLIBS-external) Existing installations of the libraries provided by this package that are marked as optional below can be used.

Setting the compilers:
`FC`, `CC`, and `CXX` environment variables can be used to point to the desired Fortran, C, and C++ compilers.

## 2. Get the Code

First, clone the repository:

`git clone https://github.com/NOAA-EMC/NCEPLIBS`

Then, switch to the release branch:

` cd NCEPLIBS`

`git checkout release/public-v1`

Since this project uses submodules they must be initialized by running:

`git submodule update --init --recursive`


## 3. Build

CMake uses an out-of-source build, so create a directory for the build:

`mkdir build`

`cd build`

Then, run CMake from inside your build directory and pass it the location of the NCEPLIBS-external libraries install directory (if using).

`cmake .. -DEXTERNAL_LIBS_DIR=<path-to-external-libs-install>`
 
The default install location is `build/install`, but it can be modified by adding:

`-DCMAKE_INSTALL_PREFIX=<path>` when running CMake

Then, finally run:

`make`

If all goes well this will build NCEPLIBS and place the build products in the install directory.





