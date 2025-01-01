# Introduction

How to get this userdata:
```Lua
Vector()
```

## Math

The `Vector` userdata now support calculating:
```Lua
local vector1 = Vector(1, 2, 3)
local vector2 = Vector(4, 5, 6)

print(vector1 + vector2) -- Output: "5.000000 7.000000 9.000000"
print(vector1 / vector2) -- Output: "0.250000 0.400000 0.500000"
print(vector1 * vector2) -- Output: "4.000000 10.000000 18.000000"
print(vector1 - vector2) -- Output: "-3.000000 -3.000000 -3.000000"
print(-vector1) -- Output: "-1.000000 -2.000000 -3.000000"
print(vector1 == vector2) -- Output: "false"
```

## tostring
```Lua
tostring(vector)
```

Format vector to a proper string "x y z", with maximum 6 decimal places.

## Add
```Lua
vector:Add(vector)
```

Adds the values of the argument vector to the original vector.

This function is the same as `vector1 + vector2` without creating a new vector object, skipping object construction and garbage collection.

`vector: vector`

## Angle
```Lua
vector:Angle()
```

Returns an angle representing the normal of the vector.

Return: `angle`

## Cross
```Lua
vector:Cross(vector)
```

Calculates the cross product of this vector and the passed one.

Return: `vector`

`vector: vector`

## Distance
```Lua
vector:Distance(vector)
```

Returns the Euclidean distance between the vector and the other vector.

Return: `number`

`vector: vector`

## DistToSqr
```Lua
vector:DistToSqr(vector)
```

Returns the squared distance of 2 vectors.

This is quicker to call than `vector:Distance()` as `DistToSqr` does not need to calculate the square root, which is an expensive process.

Return: `number`

`vector: vector`

## Div
```Lua
vector:Div(divisor)
```

Divides all values of the original vector by a scalar.

This functions the same as `vector1 / num` without creating a new vector object, skipping object construction and garbage collection.

`divisor: number`

## Dot
```Lua
vector:Dot(vector)
```

Returns the dot product of this vector and the passed one.

Return: `number`

`vector: vector`

## IsZero
```Lua
vector:IsZero()
```

Checks whenever all fields of the vector are 0.

Return: `true` or `false`

## Length
```Lua
vector:Length()
```

Returns the Euclidean length of the vector.

Return: `number`

## Length2D
```Lua
vector:Length2D()
```

Returns the length of the vector in two dimensions, without the Z axis.

Return: `number`

## Length2DSqr
```Lua
vector:Length2DSqr()
```

Returns the squared length of the vectors x and y value.

Return: `number`

## LengthSqr
```Lua
vector:LengthSqr()
```

Returns the squared length of the vector.

Return: `number`

## Mul
```Lua
vector:Mul(multiplier)
```

Multiplies a scalar to all the values of the orignal vector.

This functions the same as `vector1 * num` without creating a new vector object, skipping object construction and garbage collection.

`multiplier: number`

## Sub
```Lua
vector:Sub(vector)
```

Subtracts the values of the argument vector to the orignal vector.

This functions the same as `vector1 - vector2` without creating a new vector object, skipping object construction and garbage collection.

`vector: vector`
