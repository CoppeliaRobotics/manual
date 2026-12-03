# On positions and orientations

In CoppeliaSim there are many different ways to [get, set, or work with positions & orientations](apiFunctions.md#transformations). The following nomenclature is used throughout this user manual:

- Position: three coordinates (x,y,z), representing a position in 3D space. The position can be absolute (i.e. relative to the world frame), or relative to a specific frame. In CoppeliaSim, positions and position-related values are expressed as a [sim.Vector](simEigen/simEigen.md#Vector).
- Orientation: an orientation in 3D space that can be specified as *[Euler angles](#euler)*, a *[quaternion](#quaternion)*, or a *[rotation matrix](#rotation)*. The orientation can be absolute (i.e. relative to the world frame), or relative to a specific frame.
- Reference frame: also referred to as simply *transformation* or *frame*, it represents a position and orientation in 3D space. It can be specified as a [pose, a transformation matrix](#pose), or as a position and orientation. A reference frame can be absolute (i.e. relative to the world frame), or relative to another reference frame.

## <a id="euler"></a>Euler angles

The [Euler angles](http://en.wikipedia.org/wiki/Euler_angles) are three angles that describe a rotation, the orientation of a rigid body, or the orientation of a frame. There are twelve different conventions when talking about Euler angles. They can be grouped into **Proper Euler angles**, and **Tait-Bryan angles** where the latter represents rotations about three distinct axes. In CoppeliaSim, **Tait-Bryan angles** *alpha*, *beta* and *gamma* (or $\left(\alpha, \beta, \gamma\right)$) are used, describing a rotation composed by three elemental rotations:

$$
R_{total} = R_x(\alpha) \cdot R_y(\beta) \cdot R_z(\gamma)
$$

where $R_z$, $R_y$ and $R_x$ represent elemental rotations about axes Z, Y and X respectively (in that order), of the **absolute** reference frame.

For a rigid body, or [scene object](objects.md), you can obtain the same transformation if you rotate it in the following order about its **own** reference frame: rotation of *alpha* about own x, followed by a rotation of *beta* about own y, followed by a rotation of *gamma* about own z.

**Yaw-Pitch-Roll** are also **Tait-Bryan angles** describing a rotation composed by three elemental rotations:

$$
R_{total} = R_z(yawAngle) \cdot R_y(pitchAngle) \cdot R_x(rollAngle)
$$

where $R_x$, $R_y$ and $R_z$ represent elemental rotations about axes X, Y and Z respectively (in that order), of the **absolute** reference frame.

Use following to convert between *alpha-beta-gamma* angles and *yaw-pitch-roll* angles:

```lua
import 'sim-2'

local yprAngles = sim.Quaternion:fromeuler(eulerAngles):toypr()
local eulerAngles = sim.Quaternion:fromypr(yprAngles):toeuler()
```

## <a id="quaternion"></a>Quaternions

[Quaternions](https://en.wikipedia.org/wiki/Quaternion) are four values that uniquely describe a rotation, the orientation of a rigid body, or the orientation of a frame. They are superior to Euler angles in several ways (e.g. no gimbal lock), but are more difficult to understand and construct. For that reason they are never used in user interfaces, but preferred when working with orientations in code. In CoppeliaSim, quaternions are expressed as [sim.Quaternion](simEigen/simEigen.md#Quaternion): they hold $\left(Q_x, Q_y, Q_z, Q_w\right)$, where $\left(Q_x, Q_y, Q_z\right)$ is the rotation axis unit vector multiplied by $\sin(angle/2)$, and $Q_w$ is $\cos(angle/2)$, where angle is the rotation angle. See also following operations:

```lua
import 'sim-2'

local m = sim.Quaternion:torotation(q)
local q = sim.Quaternion:fromrotation(m)
local axis, angle = q:axisangle(q2)
```

## <a id="rotation"></a>Rotation matrices

A [rotation matrix](https://en.wikipedia.org/wiki/Rotation_matrix) is a 3x3 matrix:

$$
R = \begin{bmatrix}
X_x & Y_x & Z_x \\
X_y & Y_y & Z_y \\
X_z & Y_z & Z_z
\end{bmatrix}
$$

that describes a rotation, the orientation of a rigid body, or the orientation of a frame:

![](images/frameRotation.jpg)

*[Rotation in 3D space]*

In the above matrix, unit vectors $\left(X_x, X_y, X_z\right)$, $\left(Y_x, Y_y, Y_z\right)$ and $\left(Z_x, Z_y, Z_z\right)$ represent the reference frame's axes X, Y and Z respectively. In CoppeliaSim, matrices are expressed as [sim.Matrix](simEigen/simEigen.md#Matrix). See also following operations:

```lua
import 'sim-2'

local m = sim.Quaternion:torotation(q)
local q = sim.Quaternion:fromrotation(m)
local axis, angle = q:axisangle(q2)
```

## <a id="transformation"></a>Transformation matrices

A [transformation matrix](https://en.wikipedia.org/wiki/Transformation_matrix) is a 4x4 matrix:

$$
T =
\left[\begin{array}{c:c}
R & Pos \\
\hdashline
0 & 1
\end{array}\right]
=
\begin{bmatrix}
X_x & Y_x & Z_x & Pos_x \\
X_y & Y_y & Z_y & Pos_y \\
X_z & Y_z & Z_z & Pos_z \\
0 & 0 & 0 & 1
\end{bmatrix}
$$

The first 3x3 elements of the matrix represent a [rotation matrix](#rotation).

The transformation matrix describes a frame-frame transformation in 3D space.

![](images/frameTransform.jpg)

*[Transformation in 3D space]*

In CoppeliaSim, transformation matrices are expressed as [sim.Matrix](simEigen/simEigen.md#Matrix). See also following operations:

```lua
import 'sim-2'

local tr = sim.Pose:totransform(p)
local rot = tr:block(1, 1, 3, 3)
local pos = tr:block(1, 4, 3, 1)
local pose = sim.Pose:fromtransform(tr)
```

## <a id="pose"></a>Poses

[Poses](https://en.wikipedia.org/wiki/Pose_(computer_vision)) are values that describe a frame transformation in 3D space. In CoppeliaSim, poses are expressed as [sim.Pose](simEigen/simEigen.md#Pose): they hold $\left(Pos_x, Pos_y, Pos_z, Q_x, Q_y, Q_z, Q_w\right)$, i.e. a position and quaternion information. See also following operations:

```lua
import 'sim-2'

local pose = sim.Pose:fromtransform(tr)
local tr = sim.Pose:totransform(pose)
local pos = pose.translation
local quaternion = pose.rotation
local poseInversed = pose:inv()
```
