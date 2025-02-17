#### Cross-Compile Windows (32 Bit) under Linux

```bash
sudo apt -y install help2man bison flex gperf ruby scons nsis intltool
```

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

If you had problems compiling from source, raise a new issue in the [issue tracker on the github page](https://github.com/cammill/cammill/issues). For related issues see: [Windows](https://github.com/cammill/cammill/labels/Windows).
