# Background

Rebol's traditional build strategy was to use a Rebol script called `%make-make.r` to spit out a [GNU Makefile](https://www.gnu.org/software/make/).  This script consisted of a [large boilerplate string](https://github.com/rebol/rebol/blob/25033f897b2bd466068d7663563cd3ff64740b94/src/tools/make-make.r#L33), with some number of lines generated based on a [list of files](https://github.com/rebol/rebol/blob/25033f897b2bd466068d7663563cd3ff64740b94/src/tools/file-base.r#L18) (in Rebol format), taking into account the operating system (passed in to the script as OS_ID).

However, GNU make is extremely simple.  It has no features for generating project files loadable by IDEs like Visual Studio, XCode, or Qt Creator.  It also doesn't have automatic detection of development libraries or directories on the system it runs.  R3-Alpha used manual specifications [in a table](https://github.com/metaeducation/ren-c/blob/cf360bef7199c4cf04615313827df7913902edcc/src/tools/systems.r#L32) of a Rebol file called %systems.r for the features that it used.  But when graphics libraries or frameworks are needed the configurations become more complicated.

[CMake](https://en.wikipedia.org/wiki/CMake) is a popular cross-platform command-line tool for building C and C++ programs.  Its file format is not LOAD-able Rebol--and the syntax is somewhat antiquated, but it is stable and well supported by many projects and platforms.  Building with cmake supports building out of tree to keep the source tree clean of build products.  Atronix switched to using it for building the graphical R3/View, and it is also used by [Ren Garden](http://rencpp.hostilefork.com/).

It's part of the Rebol philosophy to remain capable of building the core interpreter without a dependency like CMake.  However, graphical projects and more complex features may require CMake *(as opposed to reinventing CMake's feature set in a Rebol tool at this time)*.

## Native build (Unix Makefiles):

   $ mkdir build
   $ cmake [options] /path-to-ren-c/make

Options support:

* `R3_WITH_TCC`: user natives depend on this, When this is enabled, CMAKE_BUILD_TYPE has to be defined as well
* `R3_EXTERNAL_FFI`: build with libffi provided by the system
* `R3_OS_ID`: the OS_ID with which Rebol 3 is to build

    $ make -j8 r3-core

## Cross-compile for Windows from Linux (mingw64)

Just change the cmake step to include the toolchain file, e.g. for 32-bit windows executable:

    $ cmake [options] /path-to-ren-c/make -DCMAKE_TOOLCHAIN_FILE=/path-to-ren-c/make/Toolchain-cross-mingw32-linux.cmake

## Cross-compile for Android from Linux

* Preparation: 
  * install 'android-ndk'
  * install 'android-cmake' 
  * checkout the latest ren-c 

* Compile a TCC cross-compiler
  * `mkdir build; cd build` 
  * `cmake -DTCC_BUILD_ARM_EABIHF=1 -DTCC_ARM_VERSION=7 /path-to-ren-c/external/tcc` 
  *  `make`

*(it should produce the executable `arm-linux-gnueabifh-tcc`)*

* Compile Rebol 3: 
  * `mkdir build; cd build` 
  * `copy arm-linux-gnueabifh-tcc ./cross-tcc` *(generated above)*
  * `copy your-r3-make ./r3-make`
  * `export ANDROID_NDK=/opt/android-ndk`
  * `export ANDROID_NATIVE_API_LEVEL=16`
  * `cmake -DR3_WITH_TCC=1 -DCMAKE_BUILD_TYPE=RELEASE -DR3_OS_ID=0.13.2 -DCMAKE_TOOLCHAIN_FILE=/opt/android-cmake/android.toolchain.cmake /path-to-ren-c/make`
  * `make r3-core`