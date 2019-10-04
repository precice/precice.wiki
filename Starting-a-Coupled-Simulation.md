There are different ways to start a coupled simulation with preCICE and arrange your folder structure. We want to give you some best practices here. As an example, let's say you want to couple a fluid solver written in [Nutils](http://www.nutils.org/en/latest/) to an in-house solid solver called Solidz for a fluid-strcuture interaction.  

Your **folder structure** could look as follows: 

* `Nutils`: A sub-folder containing all configuration files for Ǹutils
* `Solidz`: A sub-folder containing all configuration files for Solidz
* `precice-config.xml`: The preCICE configuration file. [More information](Basic-Configuration)
* `Allclean`: A bash script to clean the complete case (both solvers and the preCICE files)
* `README.md`: A read-me file explaining the case and the folder structure

Here, the sub-folder `Solidz`, for example, contains everything you need to run Solidz in a single-physics mode, so only the structural mechanics simulation. If you have already a structural simulation set up, just copy the complete case here. 

To **start the simulation**, we start the individual solvers from the sub-folders. If you do this with a bash script it could be this: 
bash script
```bash
cd Nutils
./runNutils &
cd ../Solidz
./runSolidz
```

Here, `runNutils` is a script starting Nutils (e.g. `python3 nutils.py`) and `runSolidz` is a script starting Solidz
(e.g. `Solidz-Executable solidz-config`).

Of course, you can also just open two terminals and start both solvers individually.

As you start the solvers from the sub-folders, be sure to use the relative ```../precice-config.xml` when you **configuring** preCICE.

Last, be sure to set the **exchange-directory** to the parent folder. In your `precice-config.xml`:

```xml
<m2n:sockets from="SOLIDZ" to="Nutils" exchange-directory=".." />
```

That's it. Of course, there are many alternatives, but with this approach, you have everything nicely separated.