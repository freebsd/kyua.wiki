# Introduction

Kyua is a moderately complex package to build due to the lack of binary packages for some of its dependencies. This page provides brief instructions on how to install Kyua and gives references to other documents that may be helpful.

# Binary packages

The preferred mechanism to get Kyua is to use a binary package for your platform if at all available. Unfortunately, because Kyua is a very recent project, the availability of binary packages is reduced.

To our knowledge, the following packages exist:

* Fedora: There is a `kyua-cli` package available on Fedora 17 onwards.
* FreeBSD: There is a package in ports under the `ports/devel/kyua` directory.  You should be able to install it by typing `pkg install kyua`.
* pkgsrc: There is a package in pkgsrc under the `pkgsrc/devel/kyua` directory.  pkgsrc is the NetBSD packages collection, but also runs on other operating systems such as other BSDs and multiple flavors of Linux.
* OS X (Homebrew): There is a `kyua` package.  Install with `brew install kyua`.
* Void Linux: There is a [`kyua` package](https://github.com/xtraeme/xbps-packages/tree/master/srcpkgs/kyua) available.

# Building from sources

Building Kyua is a fairly straightforward process assuming you have all the dependencies in place. This assumes that you use one of the published release files; however, if you want to build the tree from the GitHub repository, you will have to read the full installation notes in the [INSTALL document](https://github.com/jmmv/kyua/blob/master/kyua/INSTALL).

The quick recipe to build, say, Kyua 0.10, and install it alongside the rest of your system would involve the following steps:

    $ tar xzvf kyua-0.10.tar.gz
    $ cd kyua-0.10
    $ ./configure
    $ make
    $ make check
    $ sudo make install
    $ make installcheck

If Doxygen gives you trouble during the steps above, try running `configure` with the `--without-doxygen` flag.

At the moment, for more detailed information please refer to the [INSTALL document](https://github.com/jmmv/kyua/blob/master/INSTALL).