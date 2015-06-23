For related issues see: [OS X](https://github.com/cammill/cammill/labels/OS%20X), [Linux](https://github.com/cammill/cammill/labels/Linux), [BSD](https://github.com/cammill/cammill/labels/BSD), [Windows](https://github.com/cammill/cammill/labels/Windows).

### Building for Mac OS X
Prerequisites:
* XCode, including XCode command-line tools.

#### Mac OS X (10.9)

(assumes [Homebrew](http://brew.sh/) is already installed)
```bash
export PKG_CONFIG_PATH=/opt/X11/lib/pkgconfig
brew update
brew install gtkglext
brew install gtksourceview
brew install lua
brew install gettext
brew link gettext --force
```

```bash
git clone https://github.com/cammill/cammill.git
cd cammill
make TARGET=OSX clean all
./cammill test.dxf
```

### Building for Linux/BSD

#### Debian (Wheezy/Jessie), Ubuntu (15.04)

```bash
apt-get install clang libgtkglext1-dev libgtksourceview2.0-dev liblua5.1-0-dev freeglut3-dev libglu1-mesa-dev libgtk2.0-dev libgvnc-1.0-dev libg3d-dev help2man
```

```bash
cd /usr/src
git clone https://github.com/cammill/cammill.git
cd cammill
make clean all
./cammill test.dxf
```
Generate installer-package ```cammill_0.9_i386.deb```:
```
make package 
dpkg -i packages/cammill_0.9_i386.deb
```

#### FreeBSD (10.0)

```bash
pkg install git gmake pkgconf gettext freeglut gtkglext gtksourceview2 lua51
git clone https://github.com/cammill/cammill
cd cammill/
gmake TARGET=FREEBSD clean all
./cammill test.dxf
```
Generate installer-package ```cammill-freebsd-0.9.tgz```:
```
gmake TARGET=FREEBSD package 
pkg install packages/cammill-freebsd-0.9.tgz
```

#### NetBSD (6.1)

```bash
pkgin install git gcc49 pkg-config freeglut gtksourceview2 gtkglext lua51
env GIT_SSL_NO_VERIFY=true git clone https://github.com/cammill/cammill
cd cammill/
gmake TARGET=NETBSD clean all
./cammill test.dxf
```

#### OpenBSD (5.7)

```bash
pkg_add git gcc gmake freeglut gtk+ gtksourceview gtkglext lua
git clone https://github.com/cammill/cammill
cd cammill/
gmake TARGET=OPENBSD clean all
./cammill test.dxf
```

### Building for Windows

#### Cross-Compile Windows (32 Bit) under Linux

Compile and install [mxe](http://mxe.cc/):
```bash
cd /usr/src
git clone https://github.com/mxe/mxe.git
cd mxe
make MXE_TARGETS='i686-w64-mingw32.static' gcc gtk2 lua gtkglext gtksourceview freeglut
```
Cross-compile ```cammill.exe```:
```
cd /usr/src
git clone https://github.com/cammill/cammill.git
cd cammill
make TARGET=MINGW32 CROSS=/usr/src/mxe/usr/bin/i686-w64-mingw32.static- clean all 
wine cammill.exe test-minimal.dxf
```
Generate installer-package ```cammill-installer.exe```:
```
make TARGET=MINGW32 CROSS=/usr/src/mxe/usr/bin/i686-w64-mingw32.static- package 
wine packages/cammill-installer.exe
```

### Compilation

If you had problems compiling from source, raise a new issue in the [issue tracker on the github page](https://github.com/cammill/cammill/issues).