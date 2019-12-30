
# Installation

Install *Forge* by building it from source and linking the `forge` executable into your path.  The default install location is `${HOME}/forge` and the `forge` executable to link to is at `${HOME}/forge/bin/forge`.

Change the install location by passing `prefix=${install-directory}` on the command line.  Replace `${install-directory}` with the full path to the directory to install *Forge* to.

**Linux:**

From a shell with GCC installed and available on the path:

- `git clone git@github.com:cwbaker/forge.git forge`
- `cd forge`
- `git submodule update --init`
- `bash ./bootstrap-linux.bash`
- `./bootstrap/bin/forge variant=shipping install`
- Link to `${HOME}/forge/bin/forge` from your path

**macOS:**

From a shell with Xcode installed:

- `git clone git@github.com:cwbaker/forge.git forge`
- `cd forge`
- `git submodule update --init`
- `bash ./bootstrap-macos.bash`
- `./bootstrap/bin/forge variant=shipping install`
- Link to `${HOME}/forge/bin/forge` from your path

**Windows:**

From a Visual C++ command prompt:

- `git clone git@github.com:cwbaker/forge.git forge`
- `cd forge`
- `git submodule update --init`
- `bootstrap-windows.bat`
- `.\bootstrap\bin\forge.exe variant=shipping install`
- Link to `${USERPROFILE}/forge/bin/forge.exe` from your path

NOTE: *Forge* uses [*vswhere*](https://github.com/Microsoft/vswhere/wiki) to find the Visual C++ compiler for Visual Studio 2015 and later and so requires Visual Studio 15.2 (26418.1 Preview) or later that install *vswhere* to a known location to work out of the box.  Visual Studio 2013, 2012, and 2010 may work but aren't tested.
