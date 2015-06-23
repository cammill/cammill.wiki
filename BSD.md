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

### Compilation

If you had problems compiling from source, raise a new issue in the [issue tracker on the github page](https://github.com/cammill/cammill/issues).

For related issues see: [BSD](https://github.com/cammill/cammill/labels/BSD)
