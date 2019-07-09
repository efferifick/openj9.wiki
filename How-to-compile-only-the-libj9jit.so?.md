# Motivation

The [building process for OpenJ9](https://www.eclipse.org/openj9/oj9_build.html) shows how to build the whole OpenJ9 VM.
OpenJ9 is built around several different libraries including a library for garbage collection, multithreading and the JIT.
Therefore, if one is interested in only one of these libraries, let's say, the JIT, building the whole virtual machine after some modifications is a waste of time and resources.
However, it is possible to only compile the JIT and load the JIT as a shared object allowing one's modifications to be executed without rebuilding the whole virtual machine.

# Prerequisites

This guide assumes that:

* One has already followed [the instructions to build OpenJ9](https://www.eclipse.org/openj9/oj9_build.html) at least once
* The directory names used in the building instructions have not changed.

# Instructions

Copy the following into `~/.bash_profile`

```bash
build-openj9 () {
  export TRHOME="$HOME/openj9-openjdk-jdk8"

  # Should point to path containing OpenJ9
  export JAVA_HOME="$TRHOME/build/linux-x86_64-normal-server-release/images/j2sdk-image"

  # The build process produces some source files that are found here
  export J9SRC="$TRHOME/build/linux-x86_64-normal-server-release/vm"

  # The compiler directory in the openj9 repo needs to be linked into $TRHOME
  cd $TRHOME
  ls compiler
  if [[ $? != 0 ]] ; then
    pushd $PWD
    cd $TRHOME
    ln -s openj9/runtime/compiler compiler
    popd
  fi
  export JIT_SRCBASE="$TRHOME"
  ls compiler/env/ut_j9jit.*
  if [[ $? != 0 ]] ; then
    pushd $PWD
    cd $TRHOME
    # There are some files that are generated during the build process that are needed in a different location
    find build -name "ut_j9jit.*" -exec cp {} compiler/env \;
    popd
  fi

  # Output folder for objects. One can change this to whatever one wants.
  export JIT_OBJBASE="$TRHOME/objs"

  # Output folder for libj9jit29.so. One can change this to whatever one wants.
  export JIT_DLL_DIR="$HOME/openj9-openjdk-jdk8/objs"

  # Some options
  export PLATFORM=amd64-linux64-gcc
  export BUILD_CONFIG=debug

  make -C $TRHOME/compiler -f compiler.mk -j8
}
```

After this in your `/objs` folder you will see a `libj9jit29.so` file. You may use this jit with the OpenJ9 JVM by using the following command line flags:

```
/path/to/openj9 -XXjitdirectory=/path/to/directory/holding/the/jit ...
```