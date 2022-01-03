#### Build and run with Docker

If you have [Docker](https://www.docker.com/) installed, run:
```bash
gh repo clone cammill/cammill
cd cammill
make docker-build
make docker-run
```

#### Debian (Wheezy/Jessie), Ubuntu (14.x - 21.10), ElementaryOS (freya)
Install build dependencies:
```bash
sudo apt-get install clang libgtkglext1-dev libgtksourceview2.0-dev liblua5.1-0-dev freeglut3-dev libglu1-mesa-dev libgtk2.0-dev libgvnc-1.0-dev libg3d-dev help2man lintian git
```

#### Debian (Bullseye)
Install build dependencies:
```bash
sudo apt-get install clang libgtkglext1-dev libgtksourceview-3.0-dev liblua5.1-0-dev freeglut3-dev libglu1-mesa-dev libgtk2.0-dev libgvnc-1.0-dev libg3d-dev help2man lintian git
```
Build and run CAMmill:
```bash
sudo apt -y install gh
gh repo clone cammill/cammill
cd cammill
make -j$(nproc) clean all
./bin/cammill share/doc/cammill/examples/test.dxf
```
Generate and install Debian package:
```
sudo make package 
sudo dpkg -i packages/*/*/amd64/cammill_*.deb # or similar
```

#### Arch Linux

Packages for CAMmill's [latest release](https://aur.archlinux.org/packages/cammill/) and [developement build](https://aur.archlinux.org/packages/cammill-git/) are available in the AUR. You may also build CAMmill, or generate a CAMmill package by hand.

Install build dependencies:
```bash
sudo pacman -S mesa-libgl gtk2 gtkglext gtksourceview2 gh git freeglut pkg-config lua51 make clang gcc libunistring glib2 wget
```
Build and run CAMmill:
```bash
gh repo clone cammill/cammill
cd cammill
make clean all
./bin/cammill share/doc/cammill/examples/test.dxf
```
Generate and install the package:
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
gh repo clone cammill/cammill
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

If you had problems compiling from source, raise a new issue in the [issue tracker on the github page](https://github.com/cammill/cammill/issues). For related issues see: [Linux](https://github.com/cammill/cammill/labels/Linux)