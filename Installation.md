## Dependencies
* `Geant4` : > 10.1
* `Boost-C++` : > 1.53
* `CMake` : > 3.8
* `GCC` : > 4.8.5, C++11 support


## Install instructions
There is a `configure` script wrapping `CMakeLists.txt`. It can take several options to configure applications.
~~~~
$ ./configure --help

`configure' cmake configure script for G4Bench apps.

Usage: configure [OPTION]... [VAR=VALUE]...

Options:
  -h, --help                display this help and exit

Installation directories:
  --prefix=PREFIX           installation prefix [config.cmake]

Fine tuning of the library build:
  --with-geant4-dir=DIR     Geant4 installed dir [config.cmake]

Enable/disable options: prefix with either --enable- or --disable-
  vis      OpenGL support [enable]
  opt      optimization (O3) [enable]
  debug    debug mode [disable]
  dev      development mode [config.cmake/disable]

After configuration is done,
cd build
make
make install
~~~~

1. Run `configure` script with proper options, that makes a build directory to compile applications.
2. Move to `build` directory, then do `make` and `make install`.
~~~~
$ ./configure
...
$ cd build
$ make
...
$ make install
...
~~~~


## Running
You need to set Geant4 environment variables to set the paths for data tables, to run applications. 
