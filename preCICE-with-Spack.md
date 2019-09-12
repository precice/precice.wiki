
**This page is under construction!**

# Easy!

1. Get and configure [Spack](https://spack.io/) on your laptop / supercomputer (no sudo required!):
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

You can now use preCICE normally and build any adapter following their respective instructions.

If you want to uninstall preCICE, `spack uninstall precice` or delete the complete `spack/` directory to remove everything.

Problems? See the [Troubleshooting](#Troubleshooting) section below.

:tada:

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

# Advanced tips

## Use dependencies from your system

You can instruct spack to recognize specific dependencies that are already installed on your system.
<details><summary>How? (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

This is done by modifying your preferences in `~/.spack/packages.yaml`(_Note_: If this is the first time you set preferences, the file might not exist and you have to create it yourself).

 For example, to specify a locally installed MPI version, you could write:

```yaml
packages:
    openmpi:
        paths:
            openmpi@3.1.2: /opt/local
        buildable: False
```
Here we specify that a local install of OpenMPI version 3.1.2 exists in `/opt/local`. The `buildable` flag specifies that spack is allowed to look for and build newer versions of the package if they exist instead of using the locally available one. Here we set it to `false` to prevent spack from trying to build a newer version and add unnecessary installation time.
</p>
</details>

## Install preCICE without non-essential dependency extensions

You might want to opt out some default install options for some dependencies of precice as they can cause conflicts. Specifically the extensions of Eigen and Boost are known to cause errors (see [Troubleshooting](#Troubleshooting)).
<details><summary>How? (...)</summary>
<p>
<!-- We need the above p tag and a line break before we start formatting -->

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
</p>
</details>

# Troubleshooting

Oops! Unfortunately you are looking here :see_no_evil:. We have collected a few known issues in a separate [Spack troubleshooting page](Spack-troubleshooting).

