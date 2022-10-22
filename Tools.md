The primary development platform is Linux. The list of tools being used for Thunder on Linux are listed here.  See the [Windows-Tools](Tools-Windows) page for tool installation details on Windows.

* Compiler suite - GCC 11.1.0 (may work with 9.3.0+)
* Cross platform build generator - CMake 3.22.1 (minimum 3.4)
  * Also contains CTest for running tests
* Testing - Catch2 3.1.0
  * Integrates nicely with CTest and QtCreator
  * *See below for Catch2 version 3 installation*
* Code coverage tools - GCOV 11.1.0 / LCOV 1.16
  * GCOV Part of the GCC compiler suite
  * Separate LCOV package for HTML report generation (with GenHTML)
  * *See below for LCOV package installation*
* Software revision control - git 2.25.1
  * Older versions should work (1.7+, 1.8+ required for QtCreator 4.0+)
* Operating System - KDE Neon
  * Based on Ubunutu 20.04 LTS
  * With [toolchains/test repostory](http://ppa.launchpad.net/ubuntu-toolchain-r/test/ubuntu/) for newer versions of GCC
  * *Windows will be added soon*
* Integrated Development Environment - QtCreator 8.0.1
  - Though not user for Qt development on this project, still a good general Integrated Development Environment
  - For editing (using the included FakeVIM mode, but not required)
  - Good support for CMake
  - Current version supports running Catch tests
  - GUI front-end to the GDB command line debugger
  - *See below for QtCreator installation*
- Program source editor - VIM 8.1.3741
  * The best source code and general text editor :wink:
  * Any text editor can be used

#### Catch2 3 Installation

Catch2 version 3 (3.1.0 at the moment) needs to be installed in order to build Thunder with its unit tests.  These are the steps to accomplish this (assumes Ubuntu based Linux):

```bash
git clone https://github.com/philsquared/Catch.git
cd Catch
git checkout v3.1.0
mkdir build
cd build
cmake ..
make
sudo make install
```

#### LCOV Installation

Version 1.16 of LCOV is the latest official release.  This version is installed using these commands in an appropriate directory (like your home directory):

```bash
git clone https://github.com/linux-test-project/lcov.git
cd lcov
sudo make install
```

#### QtCreator 8 Installation

While QtCreator can be installed from the Ubuntu software repositories, the version offered is really old (4.14.1).  While this version can be used, it does not support Catch tests (so tests would have to be run outside of QtCreator).

The latest version of QtCreator can be downloaded from the Qt [download](https://www.qt.io/offline-installers) page under Qt Creator.  Note that a Qt account will be needed to install QtCreator (free).  The installation is self explanatory.

***

[Home](../wiki)
