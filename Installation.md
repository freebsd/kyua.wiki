# Introduction

Kyua is a complex package to build due to the lack of binary packages for some of its dependencies. This page provides brief instructions on how to install Kyua and gives references to other documents that may be helpful.

# Binary packages

The preferred mechanism to get Kyua is to use a binary package for your platform if at all available. Unfortunately, because Kyua is a very recent project, the availability of binary packages is reduced.

To our knowledge, the following packages exist:

* Fedora: There is a `kyua-cli` package available on Fedora 17 onwards.
* pkgsrc: There is a package in pkgsrc under the `pkgsrc/devel/kyua-cli` directory.  pkgsrc is the NetBSD packages collection, but also runs on other operating systems such as other BSDs and multiple flavors of Linux.
* Void Linux: There is a [`kyua-cli` package](https://github.com/xtraeme/xbps-packages/tree/master/srcpkgs/kyua-cli) available.

# Building from sources

Building Kyua is a fairly straightforward process assuming you have all the dependencies in place. This assumes that you use one of the published release files; however, if you want to build the tree from the Subversion repository, you will have to read the full installation notes in the [INSTALL document](https://github.com/jmmv/kyua/blob/master/kyua-cli/INSTALL).

The quick recipe to build, say, Kyua 0.8, and install it alongside the rest of your system would involve the following steps:

    $ tar xzvf kyua-testers-0.2.tar.gz
    $ cd kyua-testers-0.2
    $ ./configure
    $ make
    $ sudo make install

    $ tar xzvf kyua-0.8.tar.gz
    $ cd kyua-0.8
    $ ./configure
    $ make
    $ make check
    $ sudo make install
    $ make installcheck

If Doxygen gives you trouble during the steps above, try running `configure` with the `--without-doxygen` flag.

At the moment, for more detailed information please refer to the [INSTALL document](https://github.com/jmmv/kyua/blob/master/kyua-cli/INSTALL).