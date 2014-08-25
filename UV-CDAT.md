Monday August 25 2014
uvcdat master last commit 8a6f07884d83fd866866dcc991a423a8c42ca502

all pre requires have been installed and I have had uvcdat working on this machine

    harris112@harris112ml1:[~]:[1681]> brew install cmake gcc qt flex
    Warning: cmake-3.0.1 already installe
    Warning: gcc-4.9.1 already installed
    Warning: qt-4.8.6 already installed
    Warning: flex-2.5.37 already installed

Building
Source Code = ~/Projects/UV-CDAT/uvcdat
Build Directory = ~/Build/uvcdat-14-08-25
Built Distention = /usr/local/uvcdat/14-08-25

    sudo cmake ~/Projects/UV-CDAT/uvcdat -DCMAKE_INSTALL_PREFIX=/usr/local/uvcdat/14-08-25
    sudo make -j4

nothing happened, now warning or error.

if reviewing the out our from the cmake command I see

    If you are behind a firewall then likely you need to choose http:// instead.

adding in option git option

    sudo cmake ~/Projects/UV-CDAT/uvcdat -DCMACKE_INSTALL_PREFIX=/usr/local/uvcdat/14-08-25 -DGIT_PROTOCOL=http://

a lot more output now

    sudo make -j4

attempting to build  (9:29 am)

    [ 23%] Performing configure step for 'CURL'
    CMake Error at /Users/harris112/Build/uvcdat-14-08-25/udunits2-prefix/src/udunits2-stamp/udunits2-configure.cmake:56 (message):
      CTEST_FULL_OUTPUT
       Command failed: 1
       '/usr/local/Cellar/cmake/3.0.1/bin/cmake' '-DINSTALL_DIR=/usr/local/uvcdat/14-08-25/Externals' '-DWORKING_DIR=/Users/harris112/Build/uvcdat-14-08-25/build/udunits2' '-P' '/Users/harris112/Build/uvcdat-14-08-25/CMake/cdat_configure_step.cmake'
       From /Users/harris112/Build/uvcdat-14-08-25/udunits2-prefix/src/udunits2-stamp/udunits2-configure-out.log
    ...
    -------------------------------------------------
    From /Users/harris112/Build/uvcdat-14-08-25/udunits2-prefix/src/udunits2-stamp/udunits2-configure-err.log
    -------------------------------------------------
    CONFIGURE_ARGS IS
      configure: error: cannot find output from flex; giving up
      Config Errors detected:
      CMake Error at
       /Users/harris112/Build/uvcdat-14-08-25/CMake/cdat_configure_step.cmake:15
       (message):
         Error in config
    ...
    [ 26%] Built target CURL
    make: *** [all] Error 2

build failed (9:33am )

this may be my fault it seems flex was not found. I'll check my path and try again.

    harris112@harris112ml1:[uvcdat-14-08-25]:[1703]> which flex
    /usr/bin/flex
    harris112@harris112ml1:[uvcdat-14-08-25]:[1704]> flex --version
    flex 2.5.35 Apple(flex-31)

    harris112@harris112ml1:[~]:[1713]> export LDFLAGS=-L/usr/local/opt/flex/lib
    harris112@harris112ml1:[~]:[1714]> export CPPFLAGS=-I/usr/local/opt/flex/include

    harris112@harris112ml1:[uvcdat-14-08-25]:[1718]> sudo cmaksudo cmake ~/Projects/UV-CDAT/uvcdat -DCMACKE_INSTALL_PREFIX=/usr/local/uvcdat/14-08-25 -DGIT_PROTOCOL=http://
   