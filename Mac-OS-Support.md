Thanks to Github's Workflow service, we now build SciTECO on a [recent OS X system](https://github.com/actions/virtual-environments/blob/main/images/macos/macos-10.15-Readme.md) as part of [Continuous Integration](https://github.com/rhaberkorn/sciteco/actions/workflows/ci.yml).
Mac OS packages for ncurses are built every day as part of [Nightly Builds](https://github.com/rhaberkorn/sciteco/actions/workflows/nightly.yml). [Nightly builds can be downloaded here.](https://github.com/rhaberkorn/sciteco/releases/tag/nightly)
They should work at least on Mac OS 11 on x86_64.

# Installation

Mac OS packages currently require some manual steps to install.
First unpack the tarball to the root of your system:

    sudo tar -C / -xzf sciteco-curses_nightly_macos_x86_64.tar.gz

The binaries are not signed and notarized, so you need to manually "de-quarantine" them:

    xattr -d com.apple.quarantine /usr/local/bin/sciteco /usr/local/lib/sciteco/*

SciTECO installations should behave like on any other UNIX system.

**The Mac OS port is still poorly tested.
If SciTECO is working normally or if you have experience running these binaries on other versions of Mac OS, please [let everybody know about it](https://github.com/rhaberkorn/sciteco/discussions).**

# Compiling on Mac OS

You should also be able to build SciTECO from source like on any other
UNIX-like system.

* Download and install [Homebrew](https://brew.sh/).
  Other package managers like [pkgsrc](https://pkgsrc.joyent.com/install-on-osx/) are also known to work.
* Download and install XCode.
  It may also be possible to satisfy all build dependencies using Homebrew.

Install a few more dependencies using Homebrew:

    brew install autoconf automake libtool glib

Clone and install SciTECO as usual from Git:

    git clone --recursive https://github.com/rhaberkorn/sciteco.git
    cd sciteco/
    autoreconf -i
    ./configure
    make
    make check
    sudo make install

It should also be possible to build Gtk+ versions (use `--with-interface=gtk`)
but I cannot test this currently.
Please [share your experience](https://github.com/rhaberkorn/sciteco/discussions) if you succeed in building a Gtk+ version.

# Problems

* I do not own newer Mac hardware. It is expensive and not repairable.
* Renting a Mac server in the cloud is expensive.
* Apple forbids installing their system in virtual machines hosted on other computers.
  Furthermore, even acquiring installation media is hard.
* Apple does not provide any usable Open Source distribution.
  The [existing projects](http://www.puredarwin.org/) are hopelessly outdated and do not
  allow hosting a development environment.
* I am therefore testing using the Wine-like compatibility-layer
  ["Darling"](https://www.darlinghq.org/).
  It can barely host a development environment and naturally behaves different than
  real Mac OS installations.
* I am currently unable to test and package Gtk+ builds, mainly due to "Darling" limitations.
* I cannot create properly signed and notarized packages as that requires
  a paid Apple Developer ID.

If you are stuck on Mac OS, I recommend to switch to a developer-friendly
free and open source operating system and buy hardware which is not designed
to be thrown away after a few years.

**If you want to support the SciTECO project and improve its Mac OS support,
consider donating hardware or access to a Mac OS cloud.
You could become a maintainer of the Mac OS port and be responsible for building
and notarizing packages.**