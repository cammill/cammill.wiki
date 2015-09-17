#### Debian (Wheezy/Jessie), Ubuntu (14.04/15.04/15.10), ElementaryOS (freya)
Install build dependencies:
```bash
sudo apt-get install clang libgtkglext1-dev libgtksourceview2.0-dev liblua5.1-0-dev freeglut3-dev libglu1-mesa-dev libgtk2.0-dev libgvnc-1.0-dev libg3d-dev help2man lintian git
```
Build and run CAMmill:
```bash
cd /usr/src
git clone https://github.com/cammill/cammill.git
cd cammill
make clean all
./bin/cammill share/doc/cammill/examples/test.dxf
```
Generate and install Debian package:
```
sudo make package 
sudo dpkg -i packages/*/*/amd64/cammill_*.deb # or similar
```

#### Arch Linux (2014-07)

As of 2015-08-11 there's an Arch Linux user repository, see: https://aur.archlinux.org/packages/cammill-git/

Install build dependencies:
```bash
sudo pacman -S mesa-libgl gtk2 gtkglext gtksourceview2 git freeglut pkg-config lua51 make clang gcc libunistring glib2 wget
```
Build and run CAMmill:
```bash
cd /usr/src
git clone https://github.com/cammill/cammill.git
cd cammill
make clean all
./bin/cammill share/doc/cammill/examples/test.dxf
```
Generate and install package:
```
sudo make package 
sudo pacman -U packages/Arch-Linux/*/*/cammill-*.pkg.tar.xz # or similar
```

#### openSUSE (13.2)
Install build dependencies:
```bash
sudo zypper install libgtk-2_0-0 libgtkglext-x11-1_0-0 libgtksourceview-2_0-0 git freeglut-devel lua51-devel make clang gtk2-devel gtkglext-devel gtksourceview2-devel gcc rpm-build
```
Build and run CAMmill:
```bash
cd /usr/src
git clone https://github.com/cammill/cammill.git
cd cammill
make clean all
./bin/cammill share/doc/cammill/examples/test.dxf
```
Generate and install RPM package:
```
sudo make package 
sudo rpm -i packages/cammill-*.rpm # or similar
```

#### Fedora (22), Centos (7)
Install build dependencies:
```bash
sudo yum install gtkglext-devel gtksourceview2-devel lua-devel freeglut-devel make clang gcc gtk+-devel rpm-build git
```
Build and run CAMmill:
```bash
cd /usr/src
git clone https://github.com/cammill/cammill.git
cd cammill
make clean all
./bin/cammill share/doc/cammill/examples/test.dxf
```
Generate and install RPM package:
```
sudo make package 
sudo rpm -i packages/cammill-*.rpm # or similar
```

### Compilation

If you had problems compiling from source, raise a new issue in the [issue tracker on the github page](https://github.com/cammill/cammill/issues).

For related issues see: [Linux](https://github.com/cammill/cammill/labels/Linux)