## Coupling Actions and Python Callback Interface

Often real world software to be coupled (participants) may be subject to minor incompatibilities. For instance, a fluid solver may only provide access to its surface forces whereas a structure solver to be coupled may only work with stresses. In such cases, the surface force values need to be divided by the corresponding surface area to be used within the structure solver. In order to flexibly modify the coupling values exchanged between the participants, preCICE supports *coupling actions*. Coupling actions are essentially a set of preCICE's functionalities that has access to a coupling mesh and the corresponding data values. They also have access to current state of time of the simulation, to enable time based modifications. Coupling actions must be specified in the XML configuration together with a timing schedule, which defines when the action invoked. Please refer to the [XML reference](https://github.com/precice/precice/wiki/XML-Reference) for a list of timing schedules. preCICE offers two approaches for realizing coupling actions: pre-implemented coupling actions and Python callback interface.

Here we show example XML configuration for Python callback interface. For more detailed explanation of actions please refer to the end of this page.

### XML Configuration for Python Callback Interface

```xml
...

<participant name="FLUID">
	<!-- Makes the named mesh available to the participant. Mesh is provided by the solver directly. -->
	<use-mesh name="Fluid_Nodes" provide="yes"/>
	<use-mesh name="Structure_Nodes" from="STRUCTURE"/>
	<!-- Define input/output of the solver.  -->
	<write-data name="Pressure" mesh="Fluid_Nodes"/>
	<read-data  name="CrossSectionLength" mesh="Fluid_Nodes"/>
	<mapping:nearest-neighbor direction="write" from="Fluid_Nodes" to="Structure_Nodes" constraint="consistent" timing="initial"/>
	<mapping:nearest-neighbor direction="read"  from="Structure_Nodes" to="Fluid_Nodes" constraint="consistent" timing="initial"/>
</participant>

<participant name="STRUCTURE">
	<use-mesh name="Structure_Nodes" provide="yes"/>
	<write-data name="CrossSectionLength" mesh="Structure_Nodes"/>
	<read-data  name="Pressure"      mesh="Structure_Nodes"/>
<!-- Python action configuration must belong to one of the participants -->
<action:python mesh="Structure_Nodes" timing="regular-post">
	<path name="<PATH_TO_PYTHON_ACTION_SCRIPT>"/>
	<module name="<PYTHON_SCRIPT_NAME_WITHOUT_.PY>"/>
	<source-data name="Pressure"/>
	<target-data name="Pressure"/>
</action:python>

</participant>

...
```

### Pre-implemented Coupling Actions
preCICE provides many useful pre-implemented coupling actions which can be specified within XML configuration files. Please refer to [XML reference](https://github.com/precice/precice/wiki/XML-Reference) for a full list of pre-implemented coupling actions (look for the tag `action`).

### Python Callback Interface 
Other than the pre-implemented coupling actions preCICE also provides callback interface for Python scripts to execute coupling actions. The callback interface consists of the following three (optional) functions:

```python
performAction(time, sourceData, targetData) 
vertexCallback(id, coords, normal) 
postAction()
```
You can implement these functions and link them to preCICE by specifying your Python script along with a suitable timing schedule in the XML configuration. 

`performAction` gives access to the coupling value arrays. You can store these values in global variables to grant access to the other two functions.

`vertexCallback` gives access to the geometrical data of each vertex. This function is called successively for every vertex of the specified coupling mesh and you can use or modify the corresponding geometrical data. 

`postAction` is called at the final step. You can perform any finalizing code after deriving information from the vertices, if wished.

To use the Python callbak interface make sure to [build preCICE](Building#using-scons) with the Python option!



## Python Action Example
We will consider [1D elastic tube](https://github.com/precice/precice/wiki/1D-Example) FSI test case. Once successfully executed you should get a result like this:

![](https://raw.githubusercontent.com/wiki/precice/precice/images/elastictube_diameter.png)

In this example, we will ramp up the pressure values written from fluid solver by time values.

```python
mySourceData = 0
myTargetData = 0

def performAction(time, dt, sourceData, targetData):
    ''' This function is called first at configured timing. It can be omitted, if not 
    needed. Its parameters are time, (global) timestep size, the source data, followed by the target data. 
    Source and target data can be omitted (selectively or both) by not mentioning 
    them in the preCICE XML configuration (see the configuration reference).'''

    # Usage example 1:
    global mySourceData
    global myTargetData
    mySourceData = sourceData # store (reference to) sourceData for later use
    myTargetData = targetData # store (reference to) targetData for later use
    # Usage example 2:
    for i in range(myTargetData.size):
        myTargetData[i] = mySourceData[i] + time
    
def vertexCallback(id, coords, normal):
    '''This function is called for every vertex in the configured mesh. It is called
    after performAction, and can also be omitted.'''

    # Usage example:
    global mySourceData # Make global data set in performAction visible
    global myTargetData
    # myTargetData[id] += coords[0] + mySourceData[id] # Add data to vertex coords
    
def postAction():
    '''This function is called at last, if not omitted.'''
    
    global mySourceData # Make global data set in performAction visible
    global myTargetData
    # Do something ...
```
Once executed with the XML configuration above, you should get the following results:

![](https://raw.githubusercontent.com/wiki/precice/precice/images/diameter_pythonAction.png)