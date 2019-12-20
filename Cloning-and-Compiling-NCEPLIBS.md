# Note - This page is still a WIP

# Introduction

NCEPLIBS contains the libraries and dependencies required to build the UFS weather model. Other than model libraries NCEPLIBS comes with curl, NetCDF, ESMF, HDF5, zlib, libpng, and Jasper. Building these is optional, and NCEPLIBS can be configured to point to existing builds of these libraries.

# Requirements

Building NCEPLIBS requires a Fortran compiler, a C compiler, MPI, and CMake. Existing installations of the libraries provided by this package that are marked as optional below can be used.

CMake is generally pretty good at figuring out which compilers to use, but they can also be set manually by setting the
`FC`, `CC`, and `CXX` environment variables to point to the desired Fortran, C, and C++ compilers.

# Contents

The NCEPLIBS umbrella build contains the following libraries:

**Thirdparty libraries, optional**
```
curl
hdf5
jasper
libpng
netcdf
netcdf-fortran
zlib
esmf
```
**NCEP libraries**
```
NCEPLIBS-bacio
NCEPLIBS-bufr
NCEPLIBS-crtm
NCEPLIBS-g2
NCEPLIBS-g2tmpl
NCEPLIBS-gfsio
NCEPLIBS-grib_util
NCEPLIBS-ip
NCEPLIBS-landsfcutil
NCEPLIBS-nemsio
NCEPLIBS-nemsiogfs
NCEPLIBS-post
NCEPLIBS-prod_util
NCEPLIBS-sfcio
NCEPLIBS-sigio
NCEPLIBS-sp
NCEPLIBS-w3emc
NCEPLIBS-w3nco
UFS_UTILS (chgres_cube)
```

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





