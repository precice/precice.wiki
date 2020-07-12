Did you have any issues while [building or using preCICE with Spack](preCICE-with-Spack)? Maybe these common issues will help.

## Where are the Python bindings?

Please get the [Python bindings](https://github.com/precice/precice/tree/develop/src/precice/bindings) from the preCICE source and build them separately. We [plan](https://github.com/precice/precice/issues/512) to move them into a separate repository.

## Spack cannot find preCICE

If you use an old Spack version, you may run into the following error:

```
==> Error: Package precice not found.
```

preCICE is shipped with Spack since Spack v0.12.0 (commit [f946a8](https://github.com/spack/spack/commit/f946a83c8cb929dd0021d8a5a2a0a1d99ba2e47d), early version). Please use the `develop` branch of Spack, where we keep the preCICE versions up to date.

## Mixing up dependencies from system and Spack

In case you see that Spack reports an error in which points to a non-spack directory, maybe you are forcing your compiler to look at places it shouldn't. Please avoid setting environment variables such as `CPLUS_INCLUDE_PATH`, `LD_LIBRARY_PATH`, or `LIBRARY_PATH` when using Spack. This can particularly lead to problems if you have a (broken) installation of a requested dependency in that path.

Keep in mind that, by default, Spack will use the default compiler of your system.

## Boost-related errors

By default, Spack will use the latest version of Boost. As Boost changes frequently, it is possible to get an error either because of a change that we have not yet incorporated, or because your compiler is too old. In that case, please [open an issue](https://github.com/precice/precice/issues).

Typical example (GCC 5.4.0, Boost 1.70.0, preCICE 1.5.0):
```
error: 'stream_socket_service' in namespace 'boost::asio' does not name a template type
```

In most cases, you should be able to resolve this by downgrading your Boost version, e.g.:

```
spack install precice ^boost@1.68.0
```

## Freezing during calls to MPI

If you build preCICE with a different version/implementation of MPI than you used for your solver, you may encounter unexpected behavior early at runtime, e.g. during configuration. In that case, make sure to build preCICE with the same version, e.g.:

```
spack install precice ^openmpi@1.10.2
```

You could also use the MPI library installed in your system (see above).



## `module: Command not found`

:information_source: Only relevant for Spack versions < v0.15.0 (see [change](https://github.com/spack/spack/issues/15145)).

This means that either no module manager is installed or no shell support is enabled. Spack works with either [Environment Modules](http://modules.sourceforge.net/) or [Lmod](https://lmod.readthedocs.io/en/latest/), but requires one of them to be installed in order to load the modulefiles. You can either install one by hand or use the command
```
spack bootstrap
```
which will install the latest version of Environment Modules directly and enables shell support. **Make sure to reload Spack afterwards** (i.e. by opening a new terminal or sourcing the `spack/share/spack/setup-env.sh` file again).

If you already have a module manager installed, be sure to check the related documentation and any  included README files for instructions on how to enable shell commands. 

[This page](https://spack.readthedocs.io/en/latest/module_file_support.html) and [this answer for Ubuntu](https://askubuntu.com/a/533636/142834) might also prove useful.
 
## `Unable to locate a modulefile for '<package>'`

This error might occur after you attempt to load packages for the first time after installing a module manager. Often times this is simply due to Spack holding an outdated module path and can be fixed by again sourcing the `spack/share/spack/setup-env.sh` file. Alternatively reloading the `.bashrc` file (or the equivalent of your shell) should also work.

## How to run the unit tests?

The script `compileAndTest.py`, as well as the binary `testprecice` are currently not provided with the package.

## Error: Conflicts in concretized spec

There might be conflicts between dependencies. If conflicts are detected, Spack prints a large error message starting with `Error: Conflicts in concretized spec` when attempting to execute `spack install` or `spack spec`. This can likely be remedied by removing optional extensions of dependency packages.

**Example:**
The following error message was generated both on Ubuntu 18.04 LTS and 19.04 using the command `spack spec precice` (Find a solution to the problem below):
```
Input spec
--------------------------------
precice

Concretized
--------------------------------
==> Error: Conflicts in concretized spec "precice@develop%gcc@7.3.0 build_type=RelWithDebInfo +mpi~petsc~python+shared arch=linux-ubuntu18.04-x86_64 /qhatpnl"

List of matching conflicts for spec:

    flex@2.6.4%gcc@7.3.0+lex arch=linux-ubuntu18.04-x86_64
        ^bison@3.0.5%gcc@7.3.0 arch=linux-ubuntu18.04-x86_64
            ^diffutils@3.6%gcc@7.3.0 arch=linux-ubuntu18.04-x86_64
            ^help2man@1.47.4%gcc@7.3.0 arch=linux-ubuntu18.04-x86_64
                ^gettext@0.19.8.1%gcc@7.3.0+bzip2+curses+git~libunistring+libxml2 patches=9acdb4e73f67c241b5ef32505c9ddf7cf6884ca8ea661692f21dca28483b04b8 +tar+xz arch=linux-ubuntu18.04-x86_64
                    ^bzip2@1.0.6%gcc@7.3.0+shared arch=linux-ubuntu18.04-x86_64
                    ^libxml2@2.9.8%gcc@7.3.0~python arch=linux-ubuntu18.04-x86_64
                        ^pkgconf@1.4.2%gcc@7.3.0 arch=linux-ubuntu18.04-x86_64
                        ^xz@5.2.4%gcc@7.3.0 arch=linux-ubuntu18.04-x86_64
                        ^zlib@1.2.11%gcc@7.3.0+optimize+pic+shared arch=linux-ubuntu18.04-x86_64
                    ^ncurses@6.1%gcc@7.3.0~symlinks~termlib arch=linux-ubuntu18.04-x86_64
                    ^tar@1.30%gcc@7.3.0 arch=linux-ubuntu18.04-x86_64
                ^perl@5.26.2%gcc@7.3.0+cpanm patches=0eac10ed90aeb0459ad8851f88081d439a4e41978e586ec743069e8b059370ac +shared+threads arch=linux-ubuntu18.04-x86_64
                    ^gdbm@1.14.1%gcc@7.3.0 arch=linux-ubuntu18.04-x86_64
                        ^readline@7.0%gcc@7.3.0 arch=linux-ubuntu18.04-x86_64
            ^m4@1.4.18%gcc@7.3.0 patches=3877ab548f88597ab2327a2230ee048d2d07ace1062efe81fc92e91b7f39cd00,c0a408fbffb7255fcc75e26bd8edab116fc81d216bfd18b473668b7739a4158e,fc9b61654a3ba1a8d6cd78ce087e7c96366c290bc8d2c299f09828d793b853c8 +sigsegv arch=linux-ubuntu18.04-x86_64
                ^libsigsegv@2.11%gcc@7.3.0 arch=linux-ubuntu18.04-x86_64

1. "%gcc@7.2.0:" conflicts with "flex@2.6.4"
```
**Solution**: The install succeeds when disabling the `scotch` option of the `eigen` package:
```bash
spack install precice ^eigen@3.3.1 -scotch
```

## Fixed issues

The following issues used to be part of this [Troubleshooting](#Troubleshooting), but they have now been resolved in the latest versions of preCICE/Spack.

<details><summary>Click to read more (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

### Cannot find build/last link

(update: this should be fixed by now and no workaround should be required)

It seems like the current development version of preCICE does not get built succesfully with Spack, returning an error message like:

```
CMake Error: failed to create symbolic link '[spack dir]/var/spack/stage/precice-master-[hash]/precice/build/last': no such file or directory
```

This is due to important changes we are introducing to CMake, trying to offer closer to the standard behavior. Until we fix this issue, you might install preCICE package from the working commit. Edit the file `[spack directory]/var/spack/repos/builtin/packages/precice/package.py` and add an alternative version:

```python  

version('develop', branch='develop')
# this line should be added
version('working', branch='develop', commit='f00c1866cfa950f7dcdf9c802d6f34fa52e98d98')

```

And then use `precice@working` instead of `precice` in the instructions above. For example:

```
./bin/spack install precice@working ^boost@1.65.1  -atomic -chrono -date_time -exception -graph -iostreams -locale -math -random -regex -serialization -signals -timer -wave ^eigen@3.3.1 -fftw -metis -mpfr -scotch -suitesparse ^openmpi@3.1.2
```

</p>
</details>