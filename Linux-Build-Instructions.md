1. Download wxWidgets3.1.0 (https://www.wxwidgets.org/downloads/) source code for Linux
2. From a terminal, unzip the file:
    ` bunzip2 -d wxWidgets-3.1.0.tar.bz2
    ` tar xvf wxWidgets-3.1.0.tar
3. Go to the wxWidgets folder and create a new folder (so that each build can be installed to a different directory):
    ` cd /path/to/wxWidgets-3.1.0
    ` mkdir release-build
    ` cd release-build
4. Call ../configure with options found in /SAM/build_linux/wxconfigure_3.1.0.linux64:
    ` #export CXXFLAGS=-std=c++11 $(CFLAGS) $(CXXFLAGS)
    ` #export OBJCXXFLAGS=-std=c++11 $(OBJCXXFLAGS)
    ` #export LDFLAGS=-std=c++11 $(LDFLAGS)
    ` ../configure --prefix=/path/to/wxWidgets-3.1.0/release-build --enable-shared=no --enable-stl=yes --enable-debug=no --with-gtk=2 --with-libjpeg=builtin --with-libpng=builtin --with-regex=builtin --with-libtiff=builtin --with-zlib=builtin --with-expat=builtin --without-libjbig --without-liblzma --without-gtkprint --with-libnotify=no --with-libmspack=no --with-gnomevfs=no --with-opengl=yes --with-sdl=no --with-cxx=11
5. Once configure is done, call make.
6. Create a symbolic link from /usr/bin/wx-config-3 to "wx-config." "wx-config-3" is used in our Makefiles to ensure that the wxWidgets version explicitly linked to wx-config-3 is run.
    ` sudo ln -s /path/to/wxWidgets-3.1.0/wx-config /usr/bin/wx-config-3
