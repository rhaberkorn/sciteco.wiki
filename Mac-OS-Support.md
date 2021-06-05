# Mac OS Support

Thanks to Github's Workflow service, we now build SciTECO on a [recent OS X system](https://github.com/actions/virtual-environments/blob/main/images/macos/macos-10.15-Readme.md) as part of Continuous Integration.
Unfortunately, there is still no full Mac OS testing and packaging.
The reasons are as follows:

* I do not own newer Mac hardware. It is expensive and not repairable.
* Renting a Mac server in the cloud is expensive.
* Apple forbids installing their system in virtual machines hosted on other computers.
  Furthermore, even acquiring installation media is hard.
* Apple does not provide any usable Open Source distribution.
  The [existing projects](http://www.puredarwin.org/) are hopelessly outdated and do not
  allow hosting a development environment.
* The compatibility layer for Linux ["Darling"](https://www.darlinghq.org/) cannot yet
  host a development environment.
* You cannot cross compile for Mac OS from Linux as you can for Windows.
* I am not even keen on getting an Apple ID for downloading XCode.
* Packaging for Mac OS has become ridiculously hard thanks to "notarization".
  It may be possible, though to ignore this as SciTECO users are probably
  capable of overruling these security features.
  Still, I cannot experiment with packaging.

If you are stuck on Mac OS, I recommend to switch to a developer-friendly
free and open source operating system and buy hardware which is not designed
to be thrown away after a few years.

**If you want to support the SciTECO project and improve its Mac OS support,
consider donating hardware or access to a Mac OS cloud.
You can also [share your experience](https://github.com/rhaberkorn/sciteco/discussions)
with running SciTECO on Mac or become a maintainer and be responsible for building
and notarizing packages.**

## Compiling on Mac OS

Anyway, you should be able to build SciTECO from source like on any other
UNIX-like system.

* Download and install [Homebrew](https://brew.sh/).
* Download and install XCode.
  It may also be possible to satisfy all build dependencies using Homebrew.

Install a few more dependencies using Homebrew:

    brew install autoconf automake libtool glib groff

Clone and install SciTECO as usual from Git:

    git clone https://github.com/rhaberkorn/sciteco.git
    cd sciteco/
    git submodule update --init --recursive
    autoreconf -i
    ./configure
    make
    make check
    make install

**If SciTECO is working normally, please
[let everybody know about it](https://github.com/rhaberkorn/sciteco/discussions).**

It should also be possible to build Gtk+ versions (use `--with-interface=gtk`)
but I have no idea how Gtk+ works on Mac OS and IMHO we should try getting it
to work with Curses first.
