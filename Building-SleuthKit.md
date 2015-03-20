<wiki:toc max_depth="3" />

# Introduction
There are multiple ways to build the SleuthKit (libtsk and tools) from source.

* Using GNU Compiler Collection (GCC)
* Using Microsoft Visual Studio

Or directly packaged with different package managers:

* Using Debian package tools (DEB)
* Using RedHat package tools (RPM)
* Using Mac OS X pkgbuild

**Note: it is advised to use a recent version of the SleuthKit.**

**Note: that there are issues with using SleuthKit 4.1.3 in combination with pytsk.**

* the interpretation of IMG_RAW_INFO inside the SleuthKit causes it to segfault and now requires pytsk to use TSK_IMG_TYPE_EXTERNAL which needs to be patched into SleuthKit 4.1.3
* the use of ant in the SleuthKit Makefiles prevents building a DEB file. For the time being the solution is to remove these statements manually and run: `autoreconf -fiv`

For the time being we recommend either using SleuthKit 4.1.2 or SleuthKit 4.1.3 with [this patch](https://googledrive.com/host/0B3fBvzttpiiScUxsUm54cG02RDA/tsk4.1.3_external_type.patch) applied.

# Getting the source
## Source package
To get the source package go to the [downloads](http://www.sleuthkit.org/sleuthkit/download.php) page and download the file named:
```
sleuthkit-<version>.tgz
```

The source package can be extracted by running:
```
tar xfv sleuthkit-<version>.tar.gz
```

This will create the source directory:
```
sleuthkit-<version>
```

## Git
To get the source using git make sure you've installed the aclocal, autoconf, automake, autopoint, gettextize, libtoolize, and run:
```
git clone https://github.com/sleuthkit/sleuthkit.git
cd sleuthkit
./bootstrap
```

Or the development version:
```
git clone -b develop https://github.com/sleuthkit/sleuthkit.git
cd sleuthkit
./bootstrap
```

# Using GNU Compiler Collection (GCC)

Before you build libtsk and tools using GNU Compiler Collection (GCC) you'll need to have the necessary compilation and build tools installed. Make sure that on

* a Linux machine, you have build-essential (Debian-based) or the Development Tools (RedHat-based) installed.
* a Mac OS X machine, you have XCode (with command line tools) or MacPorts (or equivalent)

**Note: that the SleuthKit requires the GCC C++ compiler to be installed.**

To build libtsk and tools change into the source directory and run the following commands:
```
./configure
make
```
You can install libtsk and tools by running:
```
sudo make install
```

This will put the library and tools in /usr/local, if you want to change this to e.g. /usr add --prefix=/usr when running ./configure.
```
./configure --prefix=/usr
```

On Linux make sure libtsk.so is in the library cache, normally it suffices to run:
```
sudo ldconfig
```

**Note that older versions of the SleuthKit came with libtsk3 instead of libtsk.**

# Using Microsoft Visual Studio
To build libtsk with Microsoft Visual Studio you'll need to install Microsoft Visual Studio 2008 (or later). The express version is sufficient. Note that if you want to build 64-bit version of libtsk with the express version you'll need at least 2010.

## Visual Studio 2008 build
Download the [libtsk Visual Studio 2008 solution files](https://googledrive.com/host/0B3fBvzttpiiScUxsUm54cG02RDA/libtsk4.1-vs2008.zip).

Extract the files in the SleuthKit source directory and open the Microsoft Visual Studio 2008 solution file:
```
C:\build\sleuthkit-4.1.2\vs2008\libtsk.sln
```

Build the solution.

## Visual Studio 2010 build
Use the Visual Studio 2010 solution files provided with the source.
```
C:\build\sleuthkit-4.1.2\win32\win-tsk.sln
```

Select the "Release" configuration and corresponding platform e.g. "x64".

You'll only need to build the "libtsk" project.

Also see section "Microsoft Visual Studio 2010 express and 64-bit compilation".

### Removing libewf support
To remove libewf support open the solution file in Visual Studio and select the "Release" configuration and corresponding platform e.g. "x64".

Select the properties of the "libtsk" project, make sure to edit the "Release" configuration for the right platform.

From:
```
"Configuration Properties" -> "C/C++" -> "General" -> "Additional Include Directories"
```

Remove:
```
$(LIBEWF_HOME)\common
$(LIBEWF_HOME)\include
$(LIBEWF_HOME)\..\zlib
```

From:
```
"Configuration Properties" -> "C/C++" -> "General" -> "Preprocessor"
```

Remove:
```
HAVE_LIBEWF
HAVE_LIBZ
```

From:
```
"Configuration Properties" -> "Build Events" -> "Post-Build Events" -> "Command Line"
```

Remove:
```
copy "$(LIBEWF_HOME)\msvscpp\release\libewf.dll" "$(OutDir)"
copy "$(LIBEWF_HOME)\msvscpp\release\zlib.dll" "$(OutDir)"
```

## Microsoft Visual Studio 2010 express and 64-bit compilation
Enabling 64-bit compilation support on the express version of Microsoft Visual Studio 2010 can be a tedious process. Below are some relevant links:

* http://msdn.microsoft.com/en-us/library/vstudio/9yb4317s(v=vs.100).aspx
* http://www.microsoft.com/en-us/download/details.aspx?id=8279
* http://support.microsoft.com/kb/2519277

If you have set it up correctly the following should work:

Go to:
```
Configuration manager -> Active solution platform
```

Select `"<New>"`
* Type or select the new platform: "x64"
* Copy settings from: "Win32"
* Create new project platforms: enabled


Additionally for every project change:
```
Configuration Properties -> General -> Platform Toolset
```

Into "Windows7.1SDK"

This option is available after you've installed the [Windows 7 SDK](http://www.microsoft.com/en-us/download/details.aspx?id=8279)

## SleuthKit 3.2.3
**Though we do not recommended to run SleuthKit 3.2.3, here are older and unmaintained instructions on how to build it.**

Download the SleuthKit 3.2.3 source from: [www.sleuthkit.org](http://www.sleuthkit.org/sleuthkit/download.php) and extract it in the build directory.

Open the Microsoft Visual Studio 2008 solution file:
```
sleuthkit-3.2.3\win32\tsk-win.sln
```

Change the solution configuration to "Release".

Change the setting of the libimgtools:
```
Configuration Properties -> C/C++ -> Preprocessor -> Preprocessor Definitions
```

remove HAVE_LIBEWF.

Individually build the following projects:
```
libauxtoools
libfstools
libimgtools
libmmtools
```

### Visual Studio 2010 64-bit build
If libauxtools won't build on Microsoft Visual Studio 2010 express in 64-bit and issues a "missing source" error this means that the conversion of the Visual Project files did not go correctly and the paths to the sources are corrupted. Try re-adding the sources to the project.

When creating a 64-bit build of SleuthKit 3.2.3 with Visual Studio make sure that the stat macros in:
```
tsk\base\tsk_os.h
```

are defined as:
```
#define STAT_STR    __stat64
#define TSTAT _wstat64
```

You'll also need to apply the following [patch](https://sourceforge.net/tracker/index.php?func=detail&aid=3585242&group_id=55685&atid=477889#) to the SleuthKit source.

Both issues have been fixed in SleuthKit 4.1.

# Using Debian package tools (DEB)
To build pytsk using the Debian package tools make sure you have the following packages installed:
```
sudo apt-get install build-essential debhelper fakeroot
```

Download the Debian [sleuthkit-4.1.2-dpkg.tar.gz packaging files](https://googledrive.com/host/0B30H7z4S52FleW5vUHBnblJfcjg/3rd%20party/build-files/).

Prepare the Debian packing files:
```
cp -rf dpkg debian
```

Check if the version information is correct in the file:
```
debian/changelog
```

**Note: by default this will is set to version "4.1.2".**

To build the Debian package change into the source directory and run:
```
dpkg-buildpackage -rfakeroot
```

This will create the following files in the parent directory:
```
sleuthkit_4.1.2-1_amd64.deb
libtsk_4.1.2-1_amd64.deb
libtsk-dev_4.1.2-1_amd64.deb
```

To build the pytsk Python-bindings you'll need to install the library and development files:
```
sudo dpkg -i libtsk_4.1.2-1_amd64.deb libtsk-dev_4.1.2-1_amd64.deb
```

# Using RedHat package tools (RPM)
To build the SleuthKit using the RedHat package tools make sure you have the following packages installed:
```
yum install rpm-build
```

If rpmbuild does not exits, which should not happen if you ran the previous rpmbuild commands, but just in case, set-up the necessary directories:
```
mkdir ~/rpmbuild
mkdir ~/rpmbuild/SOURCES
mkdir ~/rpmbuild/SPECS
```

Move sleuthkit-4.1.2.tar.gz into ~/rpmbuild/SOURCES/

Download [sleuthkit.spec](https://googledrive.com/host/0B30H7z4S52FleW5vUHBnblJfcjg/3rd%20party/build-files/sleuthkit.spec) and move it into ~/rpmbuild/SPECS/

To build:
```
cd ~/rpmbuild
rpmbuild -ba SPECS/sleuthkit.spec
```

On a 64-bit version or Fedora 18 this will create the rpm files in the directory:
```
~/rpmbuild/RPMS/x86_64/
```

The names of the library and development package are intentionally named differently then those available on Fedora 18.

To build the pytsk Python-bindings you'll need to install the library and development files:
```
sudo rpm -ivh RPMS/x86_64/sleuthkit-libs-4.1.2-1.x86_64.rpm RPMS/x86_64/sleuthkit-devel-4.1.2-1.x86_64.rpm
```

# Using Mac OS X pkgbuild
To build pkg files run the following command from the build root directory:
```
curl -O https://googledrive.com/host/0B3fBvzttpiiScUxsUm54cG02RDA/tsk4.1.3_external_type.patch
tar zxfv sleuthkit-4.1.3.tar.gz
cd sleuthkit-4.1.3
patch -p0 < ../tsk4.1.3_external_type.patch
./configure --without-afflib --without-libewf --disable-java --prefix=/usr
make
make install DESTDIR=$PWD/osx-pkg
mkdir -p $PWD/osx-pkg/usr/share/doc/sleuthkit
cp licenses/* $PWD/osx-pkg/usr/share/doc/sleuthkit
pkgbuild --root osx-pkg --identifier org.sleuthkit.sleuthkit --version 4.1.3 --ownership recommended ../sleuthkit-4.1.3.pkg
cd ..
```

To install the pkg files run:
```
sudo installer -target / -pkg sleuthkit-4.1.3.pkg
```