# Common types

The following types are commonly used in and around CoppeliaSim, in properties and as methods' arguments and return values:

## <a id="bool"></a>bool

A boolean value.

```python
x = True
y = False
z = not x or y

# checking type:
print(isinstance(x, bool))  # True
```

```lua
x = true
y = false
z = not x or y

-- checking type:
print(type(x) == 'boolean')  -- true
```

## <a id="int"></a><a id="long"></a>int

An integer number. `long` (and `long[]`) is the 64-bit variant, used for values such as handles, PIDs and object UIDs; in Lua and Python it is an ordinary integer.

```python
x = 1
y = x + 2

# checking type:
print(isinstance(x, int))  # True
```

```lua
x = 1
y = x + 2

-- checking type:
print(type(x) == 'number')  -- true (true also for floats)
print(math.type(x) == 'integer')  -- true
```

## <a id="float"></a>float

A real number.

```python
x = 1.23

# checking type:
print(isinstance(x, float))  # True
```

```lua
x = 1.23

-- checking type:
print(type(x) == 'number')  -- true (true also for ints)
print(math.type(x) == 'float')  -- true
```

## <a id="string"></a>string

A sequence of text characters.

```python
x = 'hello'

# checking type:
print(isinstance(x, str))  # True
```

```lua
x = 'hello'

-- checking type:
print(type(x) == 'string')  -- true
```

## <a id="buffer"></a><a id="bufferArray"></a>buffer

A sequence of bytes.

```python
x = b'hello\0world'

# checking type:
print(isinstance(x, bytes))  # True
```

```lua
-- Lua does not differentiate between text and binary strings; hence the sim.Buffer class:
x = sim.Buffer('hello\0world')

-- convert to plain 'string':
s = x:str()

-- note: sim.Buffer already supports most string operations, e.g. #x, x..x, etc...

-- checking type:
print(isinstance(x, sim.Buffer))  -- true
```

## <a id="handle"></a>handle

An object handle, represented as `sim.Object`.

Writing an `int` value to a `handle` property is also supported.

```python
x = sim.Object(1)

# checking type:
print(isinstance(x, sim.Object))  # True
```

```lua
x = sim.Object(1)

-- checking type:
print(isinstance(x, sim.Object))  -- true
```

## <a id="luaObject"></a>luaObject

A Lua object (in Lua: any table with a metatable; in Python: a proxy object to operate on an object living in the Lua interpreter).

```python
x = someApiFunction()  # e.g. returns a Lua object (proxy)
x.someMethod()  # can access properties and call methods (run in Lua interpreter)
```

```lua
x = someApiFunction()  -- e.g. returns a Lua object
x:someMethod()

-- checking type:

-- objects are just tables:
print(type(x) == 'table')  -- true

-- in some cases, isinstance(x, cls) is supported
print(isinstance(x, sim.Color))  -- true
```

## <a id="function"></a><a id="functionArray"></a>func

```python
def someFunc():
    pass

f = someFunc  # references a function

# checking type:
print(callable(f))  # True
```

```lua
f = function() return 0 end

-- checking type:
print(type(f) == 'function')  -- true
```

## <a id="color"></a><a id="colorArray"></a>color

A color is a list of 4 float values in 0..1 range, representing the RGBA channel values. It is represented by the `sim.Color` class.

Writing an array-like value (in Python: tuple, list or numpy.array; in Lua: an `array` or `table`) of 3 or 4 elements to a *color* property is also supported.

```python
x = sim.Color([1.0, 0.5, 0.0])  # alpha defaults to 1.0

# checking type:
print(isinstance(x, sim.Color))  # True
```

```lua
x = sim.Color{1.0, 0.5, 0.0}  -- alpha defaults to 1.0
x = sim.Color('red')

-- checking type:
print(isinstance(x, sim.Color))  -- true
```

## <a id="enum"></a><a id="enumArray"></a>enum

Enums are `int` values in a specific range, where each value has a different meaning (e.g.: `sim.simulationState`)

```python
x = sim.simulationState.paused  # 8
```

```lua
x = sim.simulationState.paused  -- 8
```

## <a id="any"></a><a id="anyArray"></a>any

The type `any` is used in some methods that accept an argument of any type or from multiple types.

## <a id="map"></a>map

The type `map` is used in some methods that accept a map-like argument.

```python
# a dict
x = {'a': 1}

# checking type:
print(isinstance(x, dict))  # True
```

```lua
-- an associative table:
x = {a = 1}

-- checking type:
print(type(x) == 'table')  -- true
```

## <a id="vector"></a><a id="vectorArray"></a>vector

A real vector of arbitrary length N, which is the same as an N×1 matrix.

It is represented by a `sim.Vector(n, {v1, v2, ..., vn})` value, i.e. a `sim.Matrix(n, 1, {v1, v2, ..., vn})` value. See [`matrix`](#matrix) below.

Writing an n-element array (Python: list, tuple or np.array; Lua: array, table) is also supported.

```python
x = sim.Vector([10.0, 20.0, 30.0, 40.0])
x = sim.Matrix([[10.0], [20.0], [30.0], [40.0]])

# checking type:
print(isinstance(x, sim.Matrix))  # True

# supports all numpy.array operations
print(x.shape == (4, 1))  # True
```

```lua
x = sim.Vector{10.0, 20.0, 30.0, 40.0}
x = sim.Matrix{{10.0}, {20.0}, {30.0}, {40.0}}

-- checking type:
print(isinstance(x, sim.Matrix))     -- true
print(sim.Matrix:isvector(x, 4))     -- true
```

See also [positions and orientations](positionOrientationTransformation.md).

## <a id="vector3"></a><a id="vector3Array"></a>vector3

A 3D vector, which is the same as a 3×1 matrix.

It is represented by a `sim.Vector(3, {x, y, z})` value, i.e. a `sim.Matrix(3, 1, {x, y, z})` value. See [`matrix`](#matrix) below.

Writing a 3-element array (Python: list, tuple or np.array; Lua: array, table) is also supported.

```python
x = sim.Vector(3, [10.0, 20.0, 30.0])
x = sim.Matrix(3, 1, [10.0, 20.0, 30.0])
x = sim.Vector([10.0, 20.0, 30.0])
x = sim.Matrix([[10.0], [20.0], [30.0]])

# also np.array([[10.0], [20.0], [30.0]]), dtype=float) is sometimes accepted

# checking type:
print(isinstance(x, sim.Matrix))  # True

# supports all numpy.array operations
print(x.shape == (3, 1))  # True
```

```lua
x = sim.Vector(3, {10.0, 20.0, 30.0})
x = sim.Matrix(3, 1, {10.0, 20.0, 30.0})
x = sim.Vector{10.0, 20.0, 30.0}
x = sim.Matrix{{10.0}, {20.0}, {30.0}}

-- checking type:
print(isinstance(x, sim.Matrix))     -- true
print(sim.Matrix:isvector(x, 3))     -- true
print(sim.Matrix:ismatrix(x))        -- true
print(sim.Matrix:ismatrix(x, 3, 1))  -- true
```

See also [positions and orientations](positionOrientationTransformation.md).

## <a id="matrix"></a><a id="matrixArray"></a>matrix

A matrix. It is represented by the `sim.Matrix` class.

In Lua `sim.Matrix` is an alias for [`simEigen.Matrix`](simEigen/simEigen.md).
In Python `sim.Matrix` is a subclass of numpy.array.

```python
x = sim.Matrix(2, 2, [10.0, 20.0, 30.0, 40.0])  # data is in row-major order by default
x = sim.Matrix(2, 2, [10.0, 30.0, 20.0, 40.0], order='F')
x = sim.Matrix([[10.0, 20.0], [30.0, 40.0]])

# also np.array([[10.0, 20.0], [30.0, 40.0]]), dtype=float) is sometimes accepted

# matrix-matrix multiplication:
x @ x

# matrix-vector multiplication:
x @ sim.Vector([1, 1])

# refer to numpy documentation for all operations supported by numpy.ndarray

# checking type:
print(isinstance(x, sim.Matrix))  # True
print(isinstance(x, np.ndarray))  # True (sim.Matrix extends np.ndarray)

# supports all numpy.array operations
print(x.shape == (2, 2))  # True
```

```lua
x = sim.Matrix(2, 2, {10.0, 20.0, 30.0, 40.0})  -- data in row-major order is the default
x = sim.Matrix(2, 2, {10.0, 30.0, 20.0, 40.0}, simEigen.dataOrder.columnMajor)
x = sim.Matrix{{10.0, 20.0}, {30.0, 40.0}}

-- matrix-matrix multiplication:
x * x

-- matrix-vector multiplication:
x * sim.Vector([1, 1])

-- refer to simEigen documentation for all operations supported by sim.Matrix

-- checking type:
print(isinstance(x, sim.Matrix))     -- true
print(sim.Matrix:ismatrix(x))        -- true
print(sim.Matrix:ismatrix(x, 2, 2))  -- true
```

See also [positions and orientations](positionOrientationTransformation.md).

## <a id="quaternion"></a><a id="quaternionArray"></a>quaternion

A unit quaternion, i.e. a 4D vector with unitary norm, representing a rotation in 3D space. It is represented by the `sim.Quaternion` class.

In Lua `sim.Quaternion` is an alias for [`simEigen.Quaternion`](simEigen/simEigen.md).

```python
x = sim.Quaternion([0.0, 0.0, 0.0, 1.0])

# also np.array([0.0, 0.0, 0.0, 1.0]), dtype=float) is sometimes accepted

# rotating a vector:
y = sim.Vector([1.0, 0.0, -1.0])
z = x @ y

# rotate a quaternion: (i.e. compose rotations)
h = sim.Quaternion([0, 1, 0, 0]) @ sim.Quaternion([0, 0, -1, 0])

# checking type:
print(isinstance(x, sim.Quaternion))  # True

# supports all numpy.array operations
print(x.shape == (4,))  # True
```

```lua
x = sim.Quaternion{0.0, 0.0, 0.0, 1.0}

-- rotating a vector:
y = sim.Vector{1.0, 0.0, -1.0}
z = x * y

-- rotate a quaternion: (i.e. compose rotations)
h = sim.Quaternion{0, 1, 0, 0} * sim.Quaternion{0, 0, -1, 0}

-- checking type:
print(isinstance(x, sim.Quaternion))  -- true
```

See also [positions and orientations](positionOrientationTransformation.md).

## <a id="pose"></a><a id="poseArray"></a>pose

A pose is the combination of a position (`vector3`) and an orientation (`quaternion`), also expressed as a 7D vector. It is represented by the `sim.Pose` class.

In Lua `sim.Pose` is an alias for [`simEigen.Pose`](simEigen/simEigen.md).

It has fields `t` and `q` to provide access to the position and orientation part respectively.

```python
x = sim.Pose([0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0])
x = sim.Pose(sim.Vector([0.0, 0.0, 0.0]), sim.Quaternion([0.0, 0.0, 0.0, 1.0]))
print(x.t)  # sim.Vector([0.0, 0.0, 0.0])
print(x.q)  # sim.Quaternion([0.0, 0.0, 0.0, 1.0])

# also np.array([0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0]), dtype=float) is sometimes accepted

# transforming a vector:
y = sim.Vector([1.0, 0.0, -1.0])
z = x @ y

# transform a pose: (i.e. compose transformations)
sim.Pose([0, 0.5, 0, 0, 1, 0, 0]) @ sim.Pose([-0.3, 0, 0, 1, 0, 0, 0])

# checking type:
print(isinstance(x, sim.Pose))  # True

# supports all numpy.array operations
print(x.shape == (7,))  # True
```

```lua
x = sim.Pose{0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0}
x = sim.Pose(sim.Vector{0.0, 0.0, 0.0}, sim.Quaternion{0.0, 0.0, 0.0, 1.0})
print(x.t)  -- sim.Vector{0.0, 0.0, 0.0}
print(x.q)  -- sim.Quaternion{0.0, 0.0, 0.0, 1.0}

-- transforming a vector:
y = sim.Vector{1.0, 0.0, -1.0}
z = x * y

-- transform a pose: (i.e. compose transformations)
sim.Pose{0, 0.5, 0, 0, 1, 0, 0} * sim.Pose{-0.3, 0, 0, 1, 0, 0, 0}

-- checking type:
print(isinstance(x, sim.Pose))  -- true
```

See also [positions and orientations](positionOrientationTransformation.md).

## <a id="boolArray"></a>bool[]

An array of `bool` values.

```python
x = [True, False]

# or also with numpy:

x = np.array([True, False], dtype=bool)
```

```lua
x = {true, false}
```

## <a id="intArray"></a><a id="longArray"></a>int[]

An array of `int` values (see also `long[]`).

```python
x = [1, 2]

# or also with numpy:

x = np.array([1, 2], dtype=int)
```

```lua
x = {1, 2}
```

## <a id="floatArray"></a>float[]

An array of `float` values.

```python
x = [1.23, 2.34]

# or also with numpy:

x = np.array([1.23, 2.34], dtype=float)
```

```lua
x = {1.23, 2.34}
```

## <a id="stringArray"></a>string[]

An array of `string` values.

```python
x = ['hello', 'world']
```

```lua
x = {'hello', 'world'}
```

## <a id="handleArray"></a>handle[]

An array of object handles, represented as `sim.ObjectArray`.

Writing an `int[]` value to a `handle[]` property is also supported.

```python
x = sim.ObjectArray([10, 11, 12])

# checking type:
print(isinstance(x, sim.ObjectArray))  # True
```

```lua
x = sim.ObjectArray{1, 2}

-- checking type:
print(isinstance(x, sim.ObjectArray))  -- true
```

## <a id="luaObjectArray"></a>luaObject[]

An array of Lua objects, see [`luaObject`](#luaObject) above.

```python
x = [...]
```

```lua
x = {...}
```

## <a id="mapArray"></a>map[]

An array of `map` objects, see [`map`](#map) above.

```python
x = [{'John': 1, 'Bella': sim.Object(2)}, {'output': 'hello'}]
```

```lua
x = {{'John' = 1, 'Bella' = sim.Object(2)}, {'output' = 'hello'}}
```
