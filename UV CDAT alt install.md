##MAC
* Mac alt-install instructions from source using homebrew
* These instructions are based off using the mac package manager [homebrew](http://brew.sh).

**Installing homebrew**

    sudo ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"

**Installing pre-requestes**

    brew install cmake gcc qt

**! You must have Xcode and the Xcode command line tools installed !**

**Getting UV-CDAT source**

    cd ~/
    mkdir projects
    cd projects
    git clone https://github.com/UV-CDAT/uvcdat.git
    cd uvcdat
    git submodule init
    git submodule update

**Configuring UV-CDAT**

    cd ~/
    mkdir devtools
    cd devtools
    mkdir build-uvcdat
    cd build-uvcdat
    sudo cmake ~/projects/uvcdat -DGIT_PROTOCOL=http:// -DCDAT_BUILD_PARALLEL=ON -DCMAKE_INSTALL_PREFIX=/usr/local/uvcdat/YY-MM-DD

**Building UV-CDAT**

    sudo make -j$

* $ = the number of threads your mac has. 2 per core. 
* duel core i5 = 4
* quad core i7 = 8

if the install fails, it may be because of out of order operations, first try re running make

    sudo make -j$

if it still fails, please report a ticket with your output

**Running UV-CDAT**

    /usr/local/uvcdat/YY-MM-DD/bin/uvcdat --output=""

if it fails to load because of netcdf++ try setting your flags

    cd ~/devtools/uvcdat-build/build/netcdf-c++
    make clean
    sudo env CXXFLAGS="-lstdc++" CPPFLAGS="-I/usr/local/uvcdat/YY-MM-DD/Externals/include" ./configure --prefix=/usr/local/uvcdat/YY-MM-DD/Externals
    sudo make
    sudo make install

**Testing UV-CDAT**

    mkdir ~/DevTools/sampledata
    cp /usr/lcp /usr/local/uvcdat/YY-MM-DD/Library/Frameworks/Python.framework/Versions/2.7/sample_data/geos5-sample.nc ~/DevTools/sampledata/

from UV-CDAT
* click on the green + to add data
* click the ...
* in Finder click your home directory, devtools, sampledata, geos5-sample.nc, open
* click load and close
* Drag the data (--zle ...) on to a canvas
* under Plots VCS, Boxfill, drag a_boxfill on to the canvas

---

**Getting cdatweb source**

    cd ~/projects
    git clone https://github.com/UV-CDAT/cdatweb.git

##RedHat

