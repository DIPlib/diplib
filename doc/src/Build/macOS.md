\comment (c)2017-2024, Cris Luengo.

\comment Licensed under the Apache License, Version 2.0 [the "License"];
\comment you may not use this file except in compliance with the License.
\comment You may obtain a copy of the License at
\comment
\comment    http://www.apache.org/licenses/LICENSE-2.0
\comment
\comment Unless required by applicable law or agreed to in writing, software
\comment distributed under the License is distributed on an "AS IS" BASIS,
\comment WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
\comment See the License for the specific language governing permissions and
\comment limitations under the License.

\page building_macos Building the *DIPlib* project on macOS

Compiling *DIPlib* requires a few programs that do not come preinstalled on macOS. Here we offer a simple way to
install these programs.

See \ref building_cmake for additional information on the build targets and *CMake* configuration options.

We mostly use the command line here, which you will find in the terminal window. To open a terminal window,
press **Command**{ .m-label .m-warning }-**Space**{ .m-label .m-warning } to bring up the *Spotlight* search tool,
type `terminal`, and press **Enter**{ .m-label .m-warning }.
Alternatively, in *Finder*, go to the 'Applications' folder, find the 'Utilities' folder in it,
and the 'Terminal' app inside it.


\section macos_silicon Computers with an Apple Silicon chip (M1 and M2 processors)

If you are building *DIPlib* for use in C++ or *Python* on a Apple Silicon computer, you don't need to do anything
special. The instructions below will result in native (arm64) binaries that will work well with the arm64 version
of *Python*, the arm64 version of *MATLAB*, and with your own arm64 programs. If you already have *Homebrew*
installed, make sure it is the Apple Silicon native version (installed in `/opt/homebrew/`, not in `/usr/local/`),
so that all libraries and so forth that you install use the same architecture.
Note that it is possible to run two versions of *Homebrew* side by side.

*MATLAB R2023b* and up can run natively on Apple Silicon (and we strongly recommend you install the Apple Silicon
version of *MATLAB*, not the Intel version, if you can). No special instructions for building *DIPimage* are needed.
However, the interface to *DIPviewer* (the `viewslice` function) depends on the *Java Native Access library*, and the version
that comes with *MATLAB* (as of R2023b) does not work on Apple Silicon machines. If you find that `viewslice` does
not work, see [this issue](https://github.com/DIPlib/diplib/issues/151).

If you are running a version of *MATLAB* for the x86_64 architecture (Intel), then you need to build *DIPlib*
and *DIPimage* for that same x86_64 architecture, see below.

If you are not sure what architecture your *MATLAB* installation is for, then find the *MATLAB* binary and
examine it with the `file` command (on the Terminal command line):
```bash
file /Applications/MATLAB_R2023b.app/Contents/MacOS/MATLAB
```
This will print out either "Mach-O 64-bit executable **x86_64**" or "Mach-O 64-bit executable **arm64**".

\subsection macos_silicon_cross_compile Cross-compiling for the x86_64 architecture on an Apple Silicon Mac.

There are two ways to cross-compile *DIPlib* for the x86_64 architecture. We recommend running all the instructions
below in x86_64 compatibility mode (through Rosetta 2, which is an emulation layer).
Rosetta 2 can be installed by launching any program that is built for the x86_64 architecture,
if you have an Intel-based *MATLAB* running, you already have Rosetta 2 installed. You can install Rosetta 2 manually
by typing the following in a terminal window:
```bash
softwareupdate --install-rosetta
```

Simply open a terminal in x86_64 emulation mode, and run all instructions below in that terminal.
In particular, installing *Homebrew* in such a terminal results in a x86_64 version of *Homebrew*,
which installs in `/usr/local/`.
All tools and libraries installed by this version of *Homebrew* will be for the x86_64 architecture.
You can open a terminal in x86_64 emulation mode in various ways, the simplest is to just type
```bash
arch -x86_64 zsh
```
This starts a new shell in the current terminal window. `exit` will exit this shell, returning you to the previous,
native shell in that same terminal window.

A second way to cross-compile *DIPlib* for the x86_64 architecture is by adding
`-DCMAKE_OSX_ARCHITECTURES=x86_64` to your `cmake` command (see ["Building"](#macos_building) below).
This will have all tools run in native mode, but cross-compile to produce x86_64 binaries.
This works, but I had trouble getting *CMake* to identify the right version of all the libraries,
and attempting to link to arm64 libraries, which of course doesn't work.
I was able to build *DIPimage* this way, by disabling all optional components that depend on external libraries.


\section macos_xcode *Xcode*

You can install *Xcode* from the App Store if you don't already have it installed.
However, you will not need all of *Xcode*, it is the command line tools that we're after.
You can install them by typing in a terminal window:
```bash
xcode-select --install
```
This will bring up a dialog box asking if you want to install the developer command line tools.

The developer command line tools include `git`, `make`, compilers (`clang`) and linker.

However, `cmake` is not included in this package.


\section macos_homebrew *Homebrew*

To install *CMake*, we recommend you use *Homebrew*.
If you don't have *Homebrew* installed yet, type the following in a terminal window (or rather, copy-paste it):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

See [the *Homebrew* web site](https://brew.sh) for up-to-date instructions.

Once *Homebrew* is installed, the following will install *CMake* (`cmake`):
```bash
brew install cmake
```

If you want to compile *DIPviewer*, you need to install `glfw` as well:
```bash
brew install glfw
```

To compile the documentation yourself (note that the compiled documentation can be found online),
you need *dox++*. See \ref building_documentation for details.

Finally, if you have a version of macOS that is older than 12.0, then you have *Python 2* by default.
You need to install *Python 3* if you want to build and use *PyDIP*:
```bash
brew install python3
```

Other useful tools available through *Homebrew* are *Valgrind*, *QCacheGrind*,
and tools included in the `binutils` package, though we won't use any of them in this guide.


\section macos_openmp *OpenMP*

*Clang*, as provided with *Xcode*, does support *OpenMP*, but does not provide the *OpenMP* library.
If you want to enable parallel processing within *DIPlib*, you have two options:

1. Install the *OpenMP* library for use with *Xcode*'s *Clang*:

    ```bash
    brew install libomp
    ```

    You will need at least *CMake* version 3.12 for this to work (*Homebrew*'s version is suitable).

2. Install *GCC*:

    ```bash
    brew install gcc
    ```

In our experience, *Clang* is faster at compiling, but *GCC* usually produces slightly faster code.

When multiple packages use a different version of the same *OpenMP* library, things will go wrong. Only a handful
of packages vendor the *OpenMP* library on macOS like DIPlib does, for example *PyTorch* and *scikit-learn*.
If you intend to use *DIPlib* with such a package, either use *GCC* (whose *OpenMP* library will not conflict with
those packages), or follow ["Using *PyDIP* together with *PyTorch*"](#macos_pytorch).

\section macos_git Cloning the repository

Next, get the source repository from *GitHub*:
```bash
mkdir ~/src
cd ~/src
git clone https://github.com/DIPlib/diplib.git
```

This creates a directory `src/diplib` in your home directory. Feel free to use any other
directory if you prefer.


\section macos_build Building

To build, run `cmake` and `make` from a build directory:
```bash
mkdir ~/src/diplib/target
cd ~/src/diplib/target
cmake ..
make -j check
make -j install
```
This will install to `/usr/local`. This is also where *Homebrew* puts its stuff.
If you prefer to install elsewhere, change the `cmake` line with the following:
```bash
cmake .. -DCMAKE_INSTALL_PREFIX=$HOME/dip
```
This will install *DIPlib*, *DIPviewer*, *DIPjavaio*, *DIPimage* and the documentation under the `dip` directory
in your home directory. You can pick whatever installation directory makes sense to you, it doesn't matter where
things get installed.

Before running `make`, examine the output of `cmake` to verify all the features you need are enabled,
and that your chosen dependencies were found. Some hints to improve your configuration:

  - By default, everything that can be build will be build and installed. Components can be build if the required
    external dependencies were found: you need *GLFW* for *DIPviewer*, a *Java JDK* for *DIPjavaio*,
    *Python* for *PyDIP*, and *MATLAB* for *DIPimage*.
    Add `-DDIP_BUILD_DIPVIEWER=Off`, `-DDIP_BUILD_JAVAIO=Off`, `-DDIP_BUILD_DIPIMAGE=Off` or `-DDIP_BUILD_PYDIP=Off`
    to your *CMake* command to turn the corresponding component off, if you don't need that component
    (not building unnecessary components will save time).

  - We recommend you additionally specify the `-DCMAKE_CXX_FLAGS="-march=native"` option to `cmake`.
    This will enable additional optimizations that are specific to your computer.
    Note that the resulting binaries will likely be slower on a different computer, and possibly not work at all.

  - Build a static version of the *DIPlib* library only if you don't want to build *DIPimage* or *PyDIP*, as
    these components will not work correctly unless the *DIPlib* library is a dynamic library.

  - If you installed `libomp`, but *CMake* couldn't find it (you'll see "Multithreading disabled" in the configuration
    report), you need to tell *CMake* where to find the library and header files. When building for Apple Silicon,
    Add `-DOpenMP_ROOT=/opt/homebrew/opt/libomp` to your *CMake* command
    (for Intel-based Macs the paths should be `/usr/local/opt/libomp`).

  - If you want to use the *GCC* compiler, add `-DCMAKE_C_COMPILER=gcc-11 -DCMAKE_CXX_COMPILER=g++-11`
    to the `cmake` command line. By default, `cmake` will find the compiler that came with *Xcode*.
    (**Note**: at the time of this writing, `gcc-11` and `g++-11` were the executables installed by the `gcc` package.
    This will change over time, as new versions of *GCC* are adopted by *HomeBrew*. Adjust as necessary.)

  - See \ref cmake_variables for a summary of all the *CMake* options to manually specify paths and configure your build.

*PyDIP* is installed separately through `pip`. Once the `install` target has finished building and installing, run
```bash
make pip_install
```

Note that it is necessary to install the *DIPlib* libraries before running the `pip_install` target.
If this target fails with `pip` complaining about a non-existent file, one possible cause is building on a system
with a newer version of macOS and an older version of *Python*. The wheel will be created for the newer macOS, but
*Python* will expect a wheel matching the macOS version that *Python* was built on. Adding `-DCMAKE_OSX_DEPLOYMENT_TARGET=12`
to the `cmake` command and rebuilding the whole project would fix this issue (the 12 there being the version of
macOS used to build you *Python* binaries, the error message will show what version you need to build for).
\[Also, binaries built for an older macOS will work on a newer macOS, but not the other way around\].


\section macos_bioformats Enabling *Bio-Formats*

If building only *DIPimage* (the *MATLAB* toolbox), skip this section and instead follow the directions
you can read when you do `help readim` in *MATLAB* after installation.

First, make sure you have the *Java 8 SDK* (*JDK 8*) or later installed,
you can obtain it from the [Oracle website](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
for commercial purposes, or from [jdk.java.net](https://jdk.java.net) for an open-source build.

When running *CMake* with the proper *JDK* installed, the *DIPjavaio* module becomes available.

Check the *CMake* output to see which *JNI* was found. It should match the version of Java found.
These two should be listed together, but the *JNI* output is only produced on first run.
Delete the `CMakeCache.txt` file to run `cmake` fresh and see all its output.

Sometimes the version of *JNI* found is not the one in the *JDK*.
For example, on my Mac it might find the *JNI* that belongs to *Java 6*.
In this case, add `-DJAVA_HOME=<path>` to the `cmake` command line:
```bash
cmake .. -DJAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_121.jdk/Contents/Home/
```

Note that these arguments to `cmake` must be combined with the arguments mentioned earlier,
into a single, long command line argument.

If an application that links to *DIPjavaio* pops up a message box saying that you need to install the legacy *Java 6*,
then your *Java 8* is not configured properly.
[See here](https://oliverdowling.com.au/2014/03/28/java-se-8-on-mac-os-x/) for instructions on how to set it up.


\section macos_dipimage Using *DIPimage*

Once the `install` target has finished building and installing the toolbox, start *MATLAB*.
Type the following command:
```matlab
addpath('/Users/<name>/dip/share/DIPimage')
```
This will make the toolbox available (replace `/Users/<name>/dip` with the actual path you installed to).

To get started using *DIPimage*, read the \ref dipimage_user_manual, and look through the help, starting at
```matlab
help DIPimage
```
Or start the GUI:
```matlab
dipimage
```


\section macos_pydip Using *PyDIP*

Once the `pip_install` target has finished installing, start *Python*.
The following command will import the *PyDIP* package as `dip`, which is shorter to type and mimics the namespace
used in the C++ library:
```python
import diplib as dip
```

To get started using *PyDIP*, look through the help, starting at
```python
help(dip)
```
The \ref pydip_user_manual is still quite short, but does contain some important information to get you started.


\section macos_pytorch Using *PyDIP* together with *PyTorch*

The `torch` and `diplib` packages from *PyPI* each come with their own copy of the *OpenMP* library.
Loading two copies into one *Python* process can lead to crashes, hangs or poor performance.
To avoid this, build *PyDIP* yourself against the copy of *OpenMP* that comes with `torch`,
so that both packages use the same library. You don't need to install `libomp` for this.
(Some other packages also vendor *OpenMP*, you can do the below with any of them instead of `torch`; you will
just need to find out the right paths inside the installed package.)

After setting up your build environment as described above, using *Xcode*'s *Clang* (not *GCC*), run all commands
below in the same terminal window, from the root directory of the repository.

First, activate the virtual environment in which you will use `torch` and `diplib`, creating it if needed.
Install the version of `torch` that you will use, and the tools needed to build the *Python* package:
```bash
python3 -m venv ~/venvs/myenv
source ~/venvs/myenv/bin/activate
pip install torch numpy pip setuptools wheel build
```

Next, make a copy of the *OpenMP* library and header file that come with `torch`:
```bash
TORCH=$(python -c "import os, torch; print(os.path.dirname(torch.__file__))")
OMP=$PWD/target-torch/torch-omp
mkdir -p $OMP/include $OMP/lib
cp $TORCH/include/omp.h $OMP/include/
cp $TORCH/lib/libomp.dylib $OMP/lib/
install_name_tool -id @rpath/libomp.dylib $OMP/lib/libomp.dylib
codesign --force --sign - $OMP/lib/libomp.dylib
```

The `install_name_tool` command is important. The library that comes with `torch` identifies itself with the path
to the *Homebrew* version of `libomp`, and anything linked against it unmodified would load that file instead.
`codesign` signs the library again after this modification.

Now configure, build, and install the *Python* package into the active environment (see above for additional
configuration options you might need):
```bash
cmake -S . -B target-torch \
   -DCMAKE_BUILD_TYPE=Release \
   -DPython_EXECUTABLE=$(which python) \
   -DOpenMP_ROOT=$OMP \
   -DOpenMP_C_INCLUDE_DIR=$OMP/include \
   -DOpenMP_CXX_INCLUDE_DIR=$OMP/include \
   -DOpenMP_libomp_LIBRARY=$OMP/lib/libomp.dylib \
   -DCMAKE_INSTALL_RPATH="@loader_path;@loader_path/../torch/lib" \
   -DDIP_PYDIP_WHEEL_INCLUDE_LIBS=ON
cmake --build target-torch --parallel 8 --target pip_install
```
The `CMAKE_INSTALL_RPATH` option makes the *DIPlib* library look for `libomp` in the `torch` package installed
next to the `diplib` package. `DIP_PYDIP_WHEEL_INCLUDE_LIBS` puts the *DIPlib* libraries inside the *Python* package,
so there is no need to run the `install` target. Note that this replaces any previously installed `diplib` package.

To verify the result, list the *OpenMP* libraries that are loaded:
```bash
DYLD_PRINT_LIBRARIES=1 python -c "import torch, diplib" 2>&1 | grep libomp
```
This should print a single line, with the path to `torch/lib/libomp.dylib`.

Some things to keep in mind:

  - `torch` and `diplib` now share the number of threads used by *OpenMP*, and importing `torch` can change it.
    Call `dip.SetNumberOfThreads()` if you need a specific number for *DIPlib*.

  - Repeat these steps if you change the version of `torch`.

  - Reinstalling `diplib` from *PyPI*, for example because a package manager synchronizes the environment,
    undoes these steps.

  - The package depends on libraries installed on your computer (such as *GLFW*), it might not work on another
    computer without rebuilding first.

  - If you build the *Python* package in a different virtual environment from the one you use it in, run
    `cmake --build target-torch --target bdist_wheel` instead, and install the resulting `.whl` file
    (in `target-torch/pydip/staging/dist/`) with `pip` in the other environment. That environment must have
    the same version of `torch` installed.
