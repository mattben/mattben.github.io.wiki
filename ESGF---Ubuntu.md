##installing an ESGF node on ubuntu 13.04 64bit (VMware Mac 10.7.5)

VMware tools for ubuntu <http://www.liberiangeek.net/2013/03/how-to-quickly-install-vmware-tools-in-ubuntu-13-04-raring-ringtail/>

#prerequisites 
esgf - <http://esgf.org/wiki/ESGFNode/FAQ#What_do_I_need_on_my_system_before_I_install.3F/>    
uvcdat - <https://github.com/UV-CDAT/uvcdat/wiki/System-Requirements/>
* git fortune-mod bash-completion curl ack ctags ruby rake
* vim emacs autoconf bison file flex gcc gettext libtool
* uuid libnetcdf* libxml2 libxslt1-dev lsof make openssl
* libpam0g-dev pax pax-utils python-numpy python-numpy-dbg
* python-pmw python-pmw-doc python-scitools python-setuptools 
* python-setuptools-git python-tk python-tk-dbg python-opengl
* libreadline-dev tk wget lua-zlib-dev libghc-zlib-dev 
* libghc-bzlib-dev perl perl-modules libextutils-depends-perl
* libextutils-pkgconfig-perl libextutils* 
* libarchive-tar-wrapper-perl libarchive-any-perl
* libxml-parser-perl xserver-xorg-input-vmmouse
* xserver-xorg-video-ati cmake gfortran xorg-dev
* libgeoip-dev tor-geoipdb libcurl4-nss-dev libssl-dev
* libxml2-dev libpthread-stubs0-dev 

#set up
    mkdir ~/Devtools
    mkdir ~/Projects
    sudo -s
    apt-get install git fortune-mod bash-completion curl ack ctags ruby rake vim emacs autoconf bison file flex gcc gettext libtool uuid libnetcdf* libxml2 libxslt1-dev lsof make openssl libpam0g-dev pax pax-utils python-numpy python-numpy-dbg python-pmw python-pmw-doc python-scitools python-setuptools python-setuptools-git python-tk python-tk-dbg python-opengl libreadline-dev tk wget lua-zlib-dev libghc-zlib-dev libghc-bzlib-dev perl perl-modules libextutils-depends-perl libextutils-pkgconfig-perl libextutils* libarchive-tar-wrapper-perl libarchive-any-perl libxml-parser-perl xserver-xorg-input-vmmouse xserver-xorg-video-ati cmake gfortran xorg-dev libgeoip-dev tor-geoipdb libcurl4-nss-dev libssl-dev libxml2-dev libpthread-stubs0-dev

if packages fail use 

    apt-cache search packageNotFound
    
it may be easyier just to install one package at a time, if things break. feel free to email me harris112@llnl.gov and I'll update this list    

centos uses *gmake* and with ubuntu its just *make* I made a symbolic link to *make* called *gmake*    
    
    ln -s /usr/bin/make /usr/bin/gmake 


centos /bin/sh points to *bash* and ubuntu /bin/sh points to *dash* I deleted ubuntu symbolic link and created a new one
    
    cd /bin 
    rm sh
    ln -s /bin/bash /bin/sh 

once installed you can change it back

    rm sh
    ln -s /bin/dash /bin/sh

the esgf-dashboard is looking for libs in /usr/lib64

    ln -s /usr/lib/x86_64-linux-gnu /user/lib64

to make the install smoother add these to your .bashrc    
    
    vim /path/to/home/.bashrc    
        
    export PATH = $PATH (you should have a path...)
    export JAVA_HOME = /usr/local/java
    export ANT_HOME = /usr/local/ant
    export PATH=$JAVA_HOME/bin:$ANT_HOME/bin:
    export CFLAGS="-L/lib64"
    export LDFLAGS="-L/lib64"
    export Projects = ~/Projects
    export Devtools = ~/Devtools 

#installing
* make sure you are using the lastest version on the install script
* follow these instructions <http://rainbow.llnl.gov/dist/esgf-installer/README/>

#devel
for a devel machine add --devel

    esg-node --type data index compute idp --install --devel
        
good luck!
More to come
All is fun in Linux and linkers

