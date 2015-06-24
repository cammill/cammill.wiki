#### Debian (Wheezy/Jessie), Ubuntu (14.04/15.04)
Install build depdendencies:
```bash
sudo apt-get install clang libgtkglext1-dev libgtksourceview2.0-dev liblua5.1-0-dev freeglut3-dev libglu1-mesa-dev libgtk2.0-dev libgvnc-1.0-dev libg3d-dev help2man lintian
```
Build and run CAMmill:
```bash
cd /usr/src
git clone https://github.com/cammill/cammill.git
cd cammill
make clean all
./cammill test.dxf
```
Generate and install Debian package:
```
sudo make package 
sudo dpkg -i packages/cammill_0.9_i386.deb  # on i386
sudo dpkg -i packages/cammill_0.9_amd64.deb # on amd64
```

#### openSUSE (13.2)
Install build depdendencies:
```bash
sudo zypper install libgtk-2_0-0 libgtkglext-x11-1_0-0 libgtksourceview-2_0-0 git freeglut-devel lua51-devel make clang gtk2-devel gtkglext-devel gtksourceview2-devel gcc
```
Build and run CAMmill:
```bash
cd /usr/src
git clone https://github.com/cammill/cammill.git
cd cammill
make TARGET=SUSE clean all
./cammill test.dxf
```




### Compilation

If you had problems compiling from source, raise a new issue in the [issue tracker on the github page](https://github.com/cammill/cammill/issues).

For related issues see: [Linux](https://github.com/cammill/cammill/labels/Linux)
