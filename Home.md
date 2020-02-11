# Welcome to the NCEPLIBS wiki!

This wiki includes documentation specific to NCEPLIBS as well as overview information about how NCEPLIBS and NCEPLIBS-external together enable you satisfy the library dependencies for the [UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki).

## Overview of NCEPLIBS and NCEPLIBS-external ##

NCEPLIBS (this repo) and [NCEPLIBS-external](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki) contain all the libraries required to build the [UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki). The repositories also include scripts that will help you build those libraries. 

There are two categories of libraries that are needed:
1. Bundled libraries (NCEPLIBS). These are libraries developed for use with the UFS Weather Model. Most have a NCEPLIBS prefix in the repository, e.g. NCEPLIBS-bacio. UFS-UTILS is also included in this category. [See the list of bundled libraries.](https://github.com/NOAA-EMC/NCEPLIBS/wiki/Bundled-Libraries)
2. Third-party libraries (NCEPLIBS-external). These are libraries that were developed external to the UFS Weather Model. They are general software packages that are also used by other models in the community. Building these is optional, since existing builds of these libraries can be pointed to instead. [See the list of required third-party libraries.](https://github.com/NOAA-EMC/NCEPLIBS/wiki/Third-Party-Libraries)

**This documentation and the library build are a work in progress and currently undergoing rapid development. They are expected to contain gaps and errors.**

## Documentation and User Support

The documentation for NCEPLIBS is on this wiki - there is not currently a User's Guide. Documentation on building third-party libraries is on the [NCEPLIBS-external wiki](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki).

You can also get help through a user support forum set up specifically for issues related to build dependencies.

| Get expert help through the Build Dependencies Support Forum.<br>(Link coming soon!) | <a href="http://ufscommunity.org"><img width="185" alt="image_2002_build_support_forum" src="https://user-images.githubusercontent.com/3519281/74211740-7dcd7b80-4c4e-11ea-910f-819024da4756.png"></a> |
| :--- | :--- |

## Required Libraries

**Third-party libraries**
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