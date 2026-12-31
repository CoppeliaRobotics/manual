# Main object types

Two kinds of object exist: *sim objects* and *Lua objects*.

*Sim objects* are defined in the CoppeliaSim core and are accessible by all plugins and scripts via the [properties API](properties.md). Base type is `object`, which holds properties and methods common to all objects. It is exposed to Lua and Python via the `sim.Object` class. Sim objects are identified by their handle (a unique numeric identfier) and thus the type [`handle`](commonTypes.md#handle) is used in properties and methods arguments to refer to an object.

- <a id="object"></a>[`object`](apiFunctions.md#methodsAndProperties_object)
  - <a id="app"></a>[`app`](apiFunctions.md#methodsAndProperties_app) (singleton `sim.app`)
  - <a id="scene"></a>[`scene`](apiFunctions.md#methodsAndProperties_scene) (singleton `sim.scene`)
  - <a id="collection"></a>[`collection`](apiFunctions.md#methodsAndProperties_collection)
  - <a id="customObject"></a>[`customObject`](apiFunctions.md#methodsAndProperties_customObject)
    - <a id="console"></a>[`console`](apiFunctions.md#methodsAndProperties_console)
    - <a id="textEditor"></a>[`textEditor`](apiFunctions.md#methodsAndProperties_textEditor)
  - <a id="script"></a>[`script`](apiFunctions.md#methodsAndProperties_script) (sim.self within that script)
  - <a id="mesh"></a>[`mesh`](apiFunctions.md#methodsAndProperties_mesh)
  - <a id="textureData"></a>[`textureData`](apiFunctions.md#methodsAndProperties_textureData)
  - <a id="sceneObject"></a>[`sceneObject`](apiFunctions.md#methodsAndProperties_sceneObject)
    - <a id="shape"></a>[`shape`](apiFunctions.md#methodsAndProperties_shape)
    - <a id="joint"></a>[`joint`](apiFunctions.md#methodsAndProperties_joint)
    - <a id="dummy"></a>[`dummy`](apiFunctions.md#methodsAndProperties_dummy)
    - <a id="marker"></a>[`marker`](apiFunctions.md#methodsAndProperties_marker)
    - <a id="scriptObject"></a>[`scriptObject`](apiFunctions.md#methodsAndProperties_scriptObject)
    - <a id="camera"></a>[`camera`](apiFunctions.md#methodsAndProperties_camera)
    - <a id="light"></a>[`light`](apiFunctions.md#methodsAndProperties_light)
    - <a id="graph"></a>[`graph`](apiFunctions.md#methodsAndProperties_graph)
    - <a id="proximitySensor"></a>[`proximitySensor`](apiFunctions.md#methodsAndProperties_proximitySensor)
    - <a id="visionSensor"></a>[`visionSensor`](apiFunctions.md#methodsAndProperties_visionSensor)
    - <a id="forceSensor"></a>[`forceSensor`](apiFunctions.md#methodsAndProperties_forceSensor)
    - <a id="pointCloud"></a>[`pointCloud`](apiFunctions.md#methodsAndProperties_pointCloud)
    - <a id="ocTree"></a>[`ocTree`](apiFunctions.md#methodsAndProperties_ocTree)
    - <a id="customSceneObject"></a>[`customSceneObject`](apiFunctions.md#methodsAndProperties_customSceneObject)

*Lua objects* (`luaObject`) are instances of Lua classes. Lua object instances are also accessible to embedded Python scripts and Python remote API clients via a lightweight proxy, which forwards property accesses and method calls to the Lua interpreter.

- <a id="luaObject"></a>`luaObject`
  - <a id="Path"></a>[`sim.Path`](apiFunctions.md#methodsAndProperties_Path)
  - <a id="Motion"></a>[`sim.Motion`](apiFunctions.md#methodsAndProperties_Motion)
    - <a id="MoveToConfig"></a>[`sim.MoveToConfig`](apiFunctions.md#methodsAndProperties_MoveToConfig)
    - <a id="MoveToPose"></a>[`sim.MoveToPose`](apiFunctions.md#methodsAndProperties_MoveToPose)
    - <a id="TimeOptimalTrajectory"></a>[`sim.TimeOptimalTrajectory`](apiFunctions.md#methodsAndProperties_TimeOptimalTrajectory)
    - <a id="RuckigPosition"></a>[`sim.RuckigPosition`](apiFunctions.md#methodsAndProperties_RuckigPosition)
    - <a id="RuckigVelocity"></a>[`sim.RuckigVelocity`](apiFunctions.md#methodsAndProperties_RuckigVelocity)
  - <a id="IK"></a>[`simIK.IK`](apiFunctions.md#methodsAndProperties_IK)
  - <a id="IKObject"></a>[`simIK.IKObject`](apiFunctions.md#methodsAndProperties_IKObject)
    - <a id="IKJoint"></a>[`simIK.IKJoint`](apiFunctions.md#methodsAndProperties_IKJoint)
  - <a id="IKGroup"></a>[`simIK.IKGroup`](apiFunctions.md#methodsAndProperties_IKGroup)
  - <a id="IKElement"></a>[`simIK.IKElement`](apiFunctions.md#methodsAndProperties_IKElement)
