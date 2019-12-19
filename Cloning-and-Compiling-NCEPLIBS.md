# Note - This page is still a WIP

# Introduction

NCEPLIBS contains the libraries and dependencies required to build the UFS weather model. Other than model libraries NCEPLIBS comes with curl, NetCDF, ESMF, HDF5, zlib, libpng, and Jasper. Building these is optional, and NCEPLIBS can be configured to point to existing builds of these libraries.

# Requirements

Building NCEPLIBS requires a Fortran compiler, a C compiler, MPI, and CMake.

# Getting the Code

First, clone the repository:

`git clone git@github.com:NOAA-EMC/NCEPLIBS.git`

Then, switch to the release branch:

` cd NCEPLIBS`

`git checkout ufs_release_v1.0`

Since this project uses submodules they must be initialized by running:

`git submodule update --init --recursive`


# Building
CMake uses an out-of-source build, so create a directory for the build:

`mkdir build`

`cd build`

Then, run CMake from inside your build directory.

`cmake ..`
 
The default install location is `build/install`, but it can be modified by adding:

`-DCMAKE_INSTALL_PREFIX=<path>` when running CMake

If building ESMF the MPI type must be specified by adding `-DMPITYPE=<mpt,intel,openmpi,etc>`

Then, finally run:

`make`

If all goes well this will build NCEPLIBS and place the build products in the install directory.





