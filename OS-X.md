### Building for Mac OS X
Prerequisites:
* XCode, including XCode command-line tools.

#### Install depends vom console

Installing command-line tools:
```bash
xcode-select --install
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Installing Homebrew:
```bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Installing xquartz:
```bash
brew update
brew install Caskroom/cask/xquartz
```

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

### Compilation

If you had problems compiling from source, raise a new issue in the [issue tracker on the github page](https://github.com/cammill/cammill/issues).

For related issues see: [OS X](https://github.com/cammill/cammill/labels/OS%20X)
