#### FreeBSD (10.0 - 13.1)

```bash
pkg install git gmake pkgconf gettext freeglut gtkglext gtksourceview2 lua51
git clone https://github.com/cammill/cammill
cd cammill/
gmake TARGET=FREEBSD clean all
bin/cammill share/doc/cammill/examples/test-minimal.dxf
```
Generate installer-package ```cammill-freebsd-0.9.tgz```:
```
gmake TARGET=FREEBSD package 
pkg install packages/cammill-freebsd-0.9.tgz
```

#### NetBSD (6.1)
Install common SSL root certs, see http://www.cambus.net/installing-ca-certificates-on-netbsd/:
```bash
pkgin install mozilla-rootcerts
mozilla-rootcerts install
```

```bash
pkgin install git gcc49 pkg-config freeglut gtksourceview2 gtkglext lua51
git clone https://github.com/cammill/cammill
cd cammill/
gmake TARGET=NETBSD clean all
bin/cammill share/doc/cammill/examples/test-minimal.dxf
```

#### OpenBSD (5.7)

```bash
pkg_add git gcc gmake freeglut gtk+ gtksourceview gtkglext lua
git clone https://github.com/cammill/cammill
cd cammill/
gmake TARGET=OPENBSD clean all
bin/cammill share/doc/cammill/examples/test-minimal.dxf
```

### Compilation

If you had problems compiling from source, raise a new issue in the [issue tracker on the github page](https://github.com/cammill/cammill/issues). For related issues see: [BSD](https://github.com/cammill/cammill/labels/BSD)
