This is an overview of all the different ways you can get preCICE. If you want to install preCICE on your Linux desktop (and you have root access), we recommend that you download our binary packages. Otherwise, try building with CMake (Spack can do this automatically for you).

## Download binary packages

Start using preCICE on your Desktop.

:bulb: Do you need the [Python bindings](https://github.com/precice/precice/tree/develop/src/precice/bindings)? Please get them from the preCICE source and build them separately. We [plan](https://github.com/precice/precice/issues/512) to move them into a separate repository.

### Debian packages

* [Download preCICE Debian packages](https://github.com/precice/precice/releases) (:star2: **recommended** :star2: )
* [Build your own Debian package](https://github.com/precice/precice/wiki/Building:-Using-CMake#debian-packages)

### Arch Linux packages

* [Get preCICE from AUR](https://aur.archlinux.org/packages/precice/)

## Build from source

We don't support your system with a binary package yet? You don't have root access? Are you a developer?

### Build on Linux

* [Build using CMake](https://github.com/precice/precice/wiki/Building:-Using-CMake) (:star2: **recommended** :star2: )
   * [Linking to preCICE](Linking-to-preCICE)
* [Build using SCons](https://github.com/precice/precice/wiki/Building:-Using-SCons)

#### Special systems

* [SuperMUC](SuperMUC) (Lenovo/Intel, Munich)
* [SuperMUC-NG](SuperMUC-NG) (Lenovo/Intel, Munich)
* [CooLMUC](CooLMUC) (LRZ Linux Cluster, Munich)
* [Hazel Hen](Hazel-Hen) (Cray/Intel, Stuttgart)
* [Cartesius](Cartesius) (Dutch national supercomputer)
* [MAC Cluster](mac_cluster) (various architectures, Munich) (out-of-date)
* [MareNostrum](MareNostrum) (Lenovo/Intel, Barcelona) (out-of-date)

### Build on other operating systems

* [Build on macOS](https://github.com/precice/precice/wiki/macOS) (experimental, out-of-date)
* [Build on Windows](https://github.com/precice/precice/wiki/mingw-(Windows-version)) (experimental, out-of-date)
   * [Ubuntu on Windows](https://docs.microsoft.com/en-us/windows/wsl/install-win10) (Windows Subsystem for Linux) is also known to work

## Package managers

Are you using preCICE on an HPC cluster?

:bulb: Do you need the [Python bindings](https://github.com/precice/precice/tree/develop/src/precice/bindings)? Please get them from the preCICE source and build them separately. We [plan](https://github.com/precice/precice/issues/512) to move them into a separate repository.

* [Get preCICE from Spack](https://github.com/precice/precice/wiki/preCICE-with-Spack) (:star2: **recommended** :star2: )
* [Get preCICE from EasyBuild](https://github.com/easybuilders/easybuild-easyconfigs/pull/7532) (experimental)
* [Get preCICE from Conda](https://github.com/precice/precice/tree/develop/tools/conda_building) (experimental / out-of-date)

## Containers

Are you on the cloud?

* [Get Docker images from DockerHub](https://hub.docker.com/u/precice)

