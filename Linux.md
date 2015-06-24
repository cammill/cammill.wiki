#### Debian (Wheezy/Jessie), Ubuntu (14.04/15.04)
Install build depdendencies:
```bash
apt-get install clang libgtkglext1-dev libgtksourceview2.0-dev liblua5.1-0-dev freeglut3-dev libglu1-mesa-dev libgtk2.0-dev libgvnc-1.0-dev libg3d-dev help2man lintian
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

### Compilation

If you had problems compiling from source, raise a new issue in the [issue tracker on the github page](https://github.com/cammill/cammill/issues).

For related issues see: [Linux](https://github.com/cammill/cammill/labels/Linux)
