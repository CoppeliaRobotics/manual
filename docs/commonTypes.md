# Common types

The following types are commonly used in and around CoppeliaSim, in properties and as methods' arguments and return values:

## <a id="bool"></a>bool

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

## <a id="int"></a>int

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

## <a id="handle"></a>sim.Object

The properties of type *handle* are represented with an instance of `sim.Object`.

Writing an *int* value to a *handle* property is also supported.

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

## <a id="luaObject"></a>Lua object

A Lua object can be any table with a metatable.

```python
x = someApiFunction()  # e.g. returns a Lua object
x.someMethod()  # can access properties and call methods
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

The properties of type *color* are represented with an instance of `sim.Color`.

Writing an array-like value (in Python: tuple, list or numpy.array; in Lua: an `array` or `table`) of 4 elements to a *color* property is also supported.

```python
x = sim.Color([1.0, 0.5, 0.0])

# checking type:
print(isinstance(x, sim.Color))  # True
```

```lua
x = sim.Color{1.0, 0.5, 0.0}
x = sim.Color('red')

-- checking type:
print(isinstance(x, sim.Color))  -- true
```

## <a id="enum"></a><a id="enumArray"></a>enum

Enums are *int* values in a specific range, where each value has a different meaning (e.g.: `sim.simulationState`)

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
```

```lua
-- an associative table:
x = {a = 1}
```

## <a id="vector3"></a><a id="vector3Array"></a>vector3

A 3D vector, which is the same as a 3x1 matrix.

The properties of type *vector3* are represented with an instance of `sim.Matrix` of size 3x1.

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

## <a id="quaternion"></a><a id="quaternionArray"></a>quaternion

A unit quaternion.

```python
x = sim.Quaternion([0.0, 0.0, 0.0, 1.0])

# also np.array([0.0, 0.0, 0.0, 1.0]), dtype=float) is sometimes accepted

# checking type:
print(isinstance(x, sim.Quaternion))  # True

# supports all numpy.array operations
print(x.shape == (4,))  # True
```

```lua
x = sim.Quaternion({0.0, 0.0, 0.0, 1.0})

-- checking type:
print(isinstance(x, sim.Quaternion))  -- true
```

## <a id="pose"></a><a id="poseArray"></a>pose

A pose is the concatenation of a 3D vector with a quaternion, resulting in a 7D vector.

```python
x = sim.Pose([0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0])

# also np.array([0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0]), dtype=float) is sometimes accepted

# checking type:
print(isinstance(x, sim.Pose))  # True

# supports all numpy.array operations
print(x.shape == (7,))  # True
```

```lua
x = sim.Pose({0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0})

-- checking type:
print(isinstance(x, sim.Pose))  -- true
```

## <a id="matrix"></a><a id="matrixArray"></a>matrix

```python
x = sim.Matrix(2, 2, [10.0, 20.0, 30.0, 40.0])
x = sim.Matrix([[10.0, 20.0], [30.0, 40.0]])

# also np.array([[10.0, 20.0], [30.0, 40.0]]), dtype=float) is sometimes accepted

# checking type:
print(isinstance(x, sim.Matrix))  # True

# supports all numpy.array operations
print(x.shape == (2, 2))  # True
```

```lua
x = sim.Matrix(2, 2, {10.0, 20.0, 30.0, 40.0})
x = sim.Matrix{{10.0, 20.0}, {30.0, 40.0}}

-- checking type:
print(isinstance(x, sim.Matrix))     -- true
print(sim.Matrix:ismatrix(x))        -- true
print(sim.Matrix:ismatrix(x, 2, 2))  -- true
```

## <a id="boolArray"></a>bool[]

```python
x = np.array([True, False], dtype=bool)
```

```lua
x = {true, false}
```

## <a id="intArray"></a>int[]

```python
x = np.array([1, 2], dtype=int)
```

```lua
x = {1, 2}
```

## <a id="floatArray"></a>float[]

```python
x = np.array([1.23, 2.34], dtype=float)
```

```lua
x = {1.23, 2.34}
```

## <a id="stringArray"></a>string[]

```python
x = ['hello', 'world']
```

```lua
x = {'hello', 'world'}
```

## <a id="handleArray"></a>sim.Object[]

```python
x = sim.ObjectArray([10, 11, 12])

# checking type:
print(isinstance(x, sim.ObjectArray))  # True
```

```lua
x = sim.ObjectArray({1, 2})

-- checking type:
print(isinstance(x, sim.ObjectArray))  -- true
```

## <a id="luaObjectArray"></a>Lua object array

```python
# a list of Lua object items
```

```lua
-- table of Lua object items
```

## <a id="mapArray"></a>map[]

```python
x = [{'John': 1, 'Bella': 2}, {'output': 'hello'}]
```

```lua
x = {{'John' = 1, 'Bella' = sim.Object(2)}, {'output' = 'hello'}}
```
