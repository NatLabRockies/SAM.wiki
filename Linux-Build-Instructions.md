The open source and NREL release-build platform is CentOS 7 and has been built on Ubuntu 16.04, Fedora 25 and Mint 18.2.

## Clone the SAM code repositories

1. The source code for the LK, WEX, SSC, and SAM projects should go in a single parent directory. The ```git clone``` command automatically creates a directory for the repository, so you do not need to create a directory before you clone it. 

	```
	cd sam_dev
	git clone https://github.com/nrel/lk
	git clone https://github.com/nrel/wex
	git clone https://github.com/nrel/ssc
	git clone https://github.com/nrel/sam
	```

	**Note.** You can also download the repositories from GitHub as ```.zip``` files instead of cloning them. If you do that, be sure to extract them into directories named ```lk```, ```wex```, ```ssc```, and ```sam``` so that the makefiles can find them.

2. The following packages are required and can be downloaded from ```apt-get```: ```build_essential```, ```libgtk2.0-dev```, ```libgl1-mesa-dev```, ```mesa-common-dev```, ```freeglut3-dev```, and  ```libcurl4-openssl-dev```.
   ```
   sudo apt-get install (package)
   ```

## Install wxWidgets-3.1.0

1. Download wxWidgets-3.1.0 (https://www.wxwidgets.org/downloads/) source code for Linux

2. From a terminal, unzip the file:

    ```
    bunzip2 -d wxWidgets-3.1.0.tar.bz2
    tar xvf wxWidgets-3.1.0.tar
    ```

3. Go to the wxWidgets folder and create a new folder (so that each build can be installed to a different directory):

    ```
    cd /path/to/wxWidgets-3.1.0
    mkdir release-build
    cd release-build
    ```

4. Call ```../configure``` with options found in ```/sam_dev/sam/build_linux/wxconfigure_3.1.0.linux64```:

    ```
    #export CXXFLAGS=-std=c++11 $(CFLAGS) $(CXXFLAGS)
    #export OBJCXXFLAGS=-std=c++11 $(OBJCXXFLAGS)
    #export LDFLAGS=-std=c++11 $(LDFLAGS)
    ../configure --prefix=/path/to/wxWidgets-3.1.0/release-build --enable-shared=no --enable-stl=yes --enable-debug=no --with-gtk=2 --with-libjpeg=builtin --with-libpng=builtin --with-regex=builtin --with-libtiff=builtin --with-zlib=builtin --with-expat=builtin --without-libjbig --without-liblzma --without-gtkprint --with-libnotify=no --with-libmspack=no --with-gnomevfs=no --with-opengl=yes --with-sdl=no --with-cxx=11
    ```

5. Once configure is done, call ```make```.

6. Create a symbolic link from ```/usr/bin/wx-config-3``` to ```wx-config```. ```wx-config-3``` is used in our Makefiles to ensure that the wxWidgets version explicitly linked is run.
    ```
    sudo ln -s /path/to/wxWidgets-3.1.0/wx-config /usr/bin/wx-config-3
    ```

## Install LK, WEX, SSC, then SAM

1. For LK, WEX and SSC, in that order, go to the ```build_linux``` folder and call ```make```.

2. For SAM, go to the ```build_linux``` folder, call ```make```, then ```make package```. It will prompt you for a directory into which to install the executable.

## Test the Build

To test the build, ```cd``` to the executable directory and run ```./SAM```. Follow instructions #2 - 7 on the Mac Build page (https://github.com/NREL/SAM/wiki/Mac-Build-Instructions#test-the-build).