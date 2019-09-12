
**This page is under construction!**

# Easy!

1. Get and configure [Spack](https://spack.io/) (no sudo required!):
```bash
git clone -b develop https://github.com/spack/spack.git
. spack/share/spack/setup-env.sh # Maybe put this in your ~/.bashrc
spack bootstrap
```
2. Install preCICE:
```bash
spack install precice
```
3. Load the preCICE module:
```bash
spack load precice
```

If you want to uninstall preCICE, `spack uninstall precice` or delete the complete `spack/` directory to remove everything.

Problems? See the [Troubleshooting](#Troubleshooting) section below.

# What can I do with Spack?

[Spack](https://spack.io/) is a
> multi-platform package manager that builds and installs multiple versions and configurations of software. It works on Linux, macOS, and many supercomputers.
  Spack is non-destructive: installing a new version of a package does not break existing installations, so many configurations of the same package can coexist.

It also has [amazing documentation](https://spack.readthedocs.io/en/latest/)!

You can install Spack locally, without root permissions and in an environment that will not affect the rest of your system. It will build preCICE and all its depedencies from source automatically, giving you a module which you can load whenever you need and get rid of when you don't need anymore.

A few hints to get you started:
* `spack info precice` displays the package info, versions, variants, and dependencies.
* `spack edit precice` edits the package/recipe.
* `spack spec precice` displays all the dependencies that will be built.
* Want to build something special? If you ran `spack install precice@develop%gcc@7.3.0 ^openmpi@3.1.2 build_type=RelWithDebInfo`, this would install the `develop` version of preCICE, with the compiler GCC 7.3.0, OpenMPI version 3.1.2 and in `RelWithDebInfo` mode.

Where are the packages installed? Just inside the `spack/` directory! Deleting this directory will remove everything.

# New users

## Spack installation

This section shortly summarises some important points of the [Spack - Getting Started](https://spack.readthedocs.io/en/latest/getting_started.html) documentation.

Spack is installed by simply cloning the [spack repository](https://github.com/spack/spack):

```bash
$ git clone https://github.com/spack/spack.git
```
_Note_: It might be useful to use the `develop` branch rather than the latest `release` branch, as package URLs change over time and are more frequently updated there.

To enable spack commands in your shell, source the setup script corresponding to your shell or add the command to your bashrc/zshrc/etc. config file:

```bash
# For bash/zsh users
export SPACK_ROOT=/path/to/spack
. $SPACK_ROOT/share/spack/setup-env.sh

# For tcsh or csh users (note you must set SPACK_ROOT)
setenv SPACK_ROOT /path/to/spack
source $SPACK_ROOT/share/spack/setup-env.csh
```

With spack installed and shell commands set up, you can install packages with `spack install <package>`. **Using packages installed through spack requires a _module manager_**, either [Environment Modules](http://modules.sourceforge.net/) or [Lmod](https://lmod.readthedocs.io/en/latest/). A convenient way to get one is to execute `spack bootstrap`, which installs the latest version Environment Modules. Of course, you can always install a module manager manually as well.

If you have Environment Modules installed, packages can be enabled with the command `spack load <package>` and are then directly usable. Similarly, to disable a package, use `spack unload <package>`. Not that these commands are specific to Environment Modules, see the [Spack documentation](https://spack.readthedocs.io/en/latest/module_file_support.html) for additional information.


## Package installation

When you first try to install a package with spack, a lot of dependency packages would also be installed, even if they are already installed on your local machine. You can view this list by:

```bash
$ spack spec precice
```

However, you can instruct spack to recognize specific dependencies that are already installed on your system. This is done by modifying your preferences in `~/.spack/packages.yaml`(_Note_: If this is the first time you set preferences, the file might not exist and you have to create it yourself).

 For example, to specify a locally installed MPI version, you could write:

```yaml
packages:
    openmpi:
        paths:
            openmpi@3.1.2: /opt/local
        buildable: False
```
Here we specify that a local install of OpenMPI version 3.1.2 exists in `/opt/local`. The `buildable` flag specifies that spack is allowed to look for and build newer versions of the package if they exist instead of using the locally available one. Here we set it to `false` to prevent spack from trying to build a newer version and add unnecessary installation time.


## Installing precice and disabling non-essential dependency extensions

You might want to opt out some default install options for some dependencies of precice as they can cause conflicts. Specifically the extensions of Eigen and Boost are known to cause errors (see Troubleshooting).
Dependencies and additional information can be queried with `spack info boost` and `spack info eigen`. Another useful command here is `spack edit <package>`, which lets you directly view the package installation source code.

To install only the essential boost libraries that are used by preCICE, you can strip away some default options of the Eigen and Boost packages:

```bash
$ spack install precice ^boost@1.65.1  -atomic -chrono -date_time -exception -graph -iostreams -locale -math -random -regex -serialization -signals -timer -wave ^eigen@3.3.1 -fftw -metis -mpfr -scotch -suitesparse ^openmpi@3.1.2
```
Note that we install precice specifically with boost 1.65.1 and eigen 3.3.1. We also demand openmpi 3.1.2 as this allows spack to use the local openmpi install we specified in the example `packages.yaml` above. This is not required, however, feel free to use other openmpi versions or just fully omit the `^openmpi` argument to let spack decide.

After some installation time, preCICE will be installed in the folder `$SPACK_ROOT/opt/spack/<system-name>/<compiler-name>/` based on the compiler and the system. 

You can also view packages that are installed with  

```bash
$ spack find
autoconf@2.69    boost@1.60.0  boost@1.67.0  cmake@3.12.3   eigen@3.3.1  hwloc@1.11.9         libsigsegv@2.11  libxml2@2.9.8  ncurses@6.1     openmpi@3.1.2   perl@5.26.2    precice@working  util-macros@1.19.1  zlib@1.2.11
automake@1.16.1  boost@1.60.0  bzip2@1.0.6   diffutils@3.6  gdbm@1.14.1  libpciaccess@0.13.5  libtool@2.4.6    m4@1.4.18      numactl@2.0.11  openssl@1.0.2o  pkgconf@1.4.2  readline@7.0     xz@5.2.4
```
Note that `spack find` has several optional flags for additionally showing filepaths/compiler version/etc. , see `spack find --help` for more.




# Troubleshooting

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

By default, Spack will use the latest version of Boost. As Boost changes frequently, it is possible to get an error either because of a change that we have not yet incorporated, or because your compiler is too old.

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



## Module: Command not found

This means that either no module manager is installed or no shell support is enabled. Spack works with either [Environment Modules](http://modules.sourceforge.net/) or [Lmod](https://lmod.readthedocs.io/en/latest/), but requires one to be installed to load the modulefiles. You can either install one of them by hand or use the command
```
spack bootstrap
```
which will install the latest version of Environment Modules directly. Make sure to reload Spack afterwards (e.g. open a new terminal).

If you already have a module manager installed, be sure to check the related documentation and README files for instructions on how to enable shell commands. 

[This page](https://spack.readthedocs.io/en/latest/module_file_support.html) and [this answer for Ubuntu](https://askubuntu.com/a/533636/142834) might also prove useful.

## How to run the unit tests?

The script `compileAndTest.py`, as well as the binary `testprecice` are currently not provided with the package.

## Fixed issues

The following issues used to be part of this Troubleshooting, but they have now been resolved in the latest versions of preCICE/Spack.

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

### Error: Conflicts in concretized spec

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
spack install precice ^eigen@3.3.1 -scotch ^openmpi@3.1.3
```

</p>
</details>