# Introduction: Welcome to the More Density Functions Wiki!

This mod adds in several unique density function types that lets you accomplish more than the vanilla density function types allow you to do.

The namespace used for all of these is `moredfs`, and will be referenced repeatedly in the following examples.

### Notice:

This wiki is written to the best of my ability/understanding. You can check the source code to verify everything. The names of the density function types are defined in main-entry point for their respective versions (e.g. `MoreDensityFunctionsFabric`). The density function’s logic is defined in their respective class files in the `densityfunctions` package in `common`. If you find any correctness issues in either the code or wiki, make an issue report please!

### Wiki Status: WIP (2.0.0)

-----

## Table of Contents

**Quick Navigation - Click any function name to jump to its documentation:**

|A-D                                              |E-M                                      |N-S                                              |T-Z                                      |
|-------------------------------------------------|-----------------------------------------|-------------------------------------------------|-----------------------------------------|
|[Arc Cosine](#arc-cosine)                        |[Floor](#floor)                          |[Natural Log](#natural-log)                      |[Tangent](#tangent)                      |
|[Arc Sine](#arc-sine)                            |[Floor Divide](#floor-divide)            |[Negate](#negate)                                |[Value Noise](#value-noise)              |
|[Arc Tangent](#arc-tangent)                      |[Floor Modulo](#floor-modulo)            |[Polar Coordinates](#polar-coordinates)          |[Vector Angle](#vector-angle)            |
|[Ceil](#ceil)                                    |[Gradient Magnitude](#gradient-magnitude)|[Power](#power)                                  |[X-Coord](#x-coord)                      |
|[Clamp](#clamp)                                  |[IEEE Remainder](#ieee-remainder)        |[Profiler](#profiler)                            |[X Clamped Gradient](#x-clamped-gradient)|
|[Cosine](#cosine)                                |[Log](#log)                              |[Reciprocal](#reciprocal)                        |[Y-Coord](#y-coord)                      |
|[Directional Derivative](#directional-derivative)|[Log2](#log2)                            |[Remainder](#remainder)                          |[Z-Coord](#z-coord)                      |
|[Divide](#divide)                                |[Log2 Floor](#log2-floor)                |[Round](#round)                                  |[Z Clamped Gradient](#z-clamped-gradient)|
|                                                 |[Modulo](#modulo)                        |[Shift Density Function](#shift-density-function)|                                         |
|                                                 |                                         |[Sigmoid](#sigmoid)                              |                                         |
|                                                 |                                         |[Signum](#signum)                                |                                         |
|                                                 |                                         |[Sine](#sine)                                    |                                         |
|                                                 |                                         |[Square Root](#square-root)                      |                                         |
|                                                 |                                         |[Subtract](#subtract)                            |                                         |

-----

# Density Function Types

Here are the functions in alphabetical order, with their inputs (named and described) and their outputs explained, along with actual examples of `density_function` usage.

All `argument`s that accept a DensityFunction, accept in-line DensityFunctions, references to DensityFunctions, *or* a Constant Value.

## Arc Cosine

**Parameters:**

- `argument:` A Density Function

**Output:**  
All values output are the input with the arc cosine function applied to them (returns radians)

**Example:**

```json
{
  "type": "moredfs:acos",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Arc Sine

**Parameters:**

- `argument:` A Density Function

**Output:**  
All values output are the input with the arc sine function applied to them (returns radians)

**Example:**

```json
{
  "type": "moredfs:asin",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Arc Tangent

**Parameters:**

- `argument:` A Density Function

**Output:**  
All values output are the input with the arc tangent function applied to them (returns radians)

**Example:**

```json
{
  "type": "moredfs:atan",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Ceil

**Parameters:**

- `argument:` A Density Function

**Output:**  
All values output are rounded-up to the nearest integer value

**Example:**

```json
{
  "type": "moredfs:ceil",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Clamp

**Parameters:**

- `argument:` Density Function (in-line, or reference) *OR* a Constant Value
- `min:` A Double
- `max:` A Double

**Output:**  
All values output are clamped between the min and max values

**Example:**

```json
{
  "type": "moredfs:clamp",
  "argument": "minecraft:overworld/erosion",
  "min": -1.0,
  "max": 1.0
}
```

-----

## Cosine

**Parameters:**

- `argument:` A Density Function

**Output:**  
All values output are the input with the cosine function applied to them (in radians)

**Example:**

```json
{
  "type": "moredfs:cos",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Directional Derivative

**Parameters:**

- `argument:` A Density Function

**Output:**  
The directional derivative of the input function in the specified direction

**Example:**

```json
{
  "type": "moredfs:derivative",
  "argument": "minecraft:overworld/erosion",
}
```

-----

## Divide

**Parameters:**

- `numerator:` A Density Function
- `denominator:` A Density Function
- `max_output:` A Double
- `min_output:` A Double
- `error_argument:` A Density Function

**Output:**  
Output is the `numerator` field divided by the `denominator` field. If the output is greater than the `max_output`, `max_output` is output instead. If the output is less than the `min_output`, `min_output` is output. If the `denominator` input is zero, `error_argument` is output instead.

**Example:**

```json
{
  "type": "moredfs:div",
  "numerator": "minecraft:overworld/erosion",
  "denominator": "minecraft:overworld/continents",
  "max_output": 1.0,
  "min_output": -10.0,
  "error_argument": 0.0
}
```

-----

## Floor

**Parameters:**

- `argument:` A Density Function

**Output:**  
All values output are rounded-down to the nearest integer value

**Example:**

```json
{
  "type": "moredfs:floor",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Floor Divide

**Parameters:**

- `numerator:` A Density Function
- `denominator:` A Density Function
- `max_output:` A Double
- `min_output:` A Double
- `error_argument:` A Density Function

**Output:**  
Output is the `numerator` field divided by the `denominator` field with flooring applied. If the output is greater than the `max_output`, `max_output` is output instead. If the output is less than the `min_output`, `min_output` is output. If the `denominator` is zero, the `error_argument` is output instead.

**Example:**

```json
{
  "type": "moredfs:floor_div",
  "numerator": "minecraft:overworld/erosion",
  "denominator": "minecraft:overworld/continents",
  "max_output": 1.0,
  "min_output": -10.0,
  "error_argument": -10.0
}
```

-----

## Floor Modulo

**Parameters:**

- `numerator:` A Density Function (in-line, or reference) *OR* a Constant Value
- `denominator:` A Density Function (in-line, or reference) *OR* a Constant Value
- `error_argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
Output is the floor’d remainder of the `numerator` field divided by the `denominator` field. If the `divisor` field is zero, `error_argument` is output instead

**Example:**

```json
{
  "type": "moredfs:floor_mod",
  "numerator": {
    "type": "moredfs:x"
  },
  "denominator": 16,
  "error_output": 0
}
```

-----

## Gradient Magnitude

**Parameters:**

- `argument_x:` A Density Function (in-line, or reference) *OR* a Constant Value
- `argument_y:` A Density Function (in-line, or reference) *OR* a Constant Value
- `argument_z:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
The magnitude of the gradient vector formed by the three input components

**Example:**

```json
{
  "type": "moredfs:gradient_magnitude",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## IEEE Remainder

**Parameters:**

- `numerator:` A Density Function (in-line, or reference) *OR* a Constant Value
- `denominator:` A Density Function (in-line, or reference) *OR* a Constant Value
- `error_argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
Output is the IEEE remainder of the `dividend` field divided by the `divisor` field

**Example:**

```json
{
  "type": "moredfs:ieee_rem",
  "numerator": "minecraft:overworld/erosion",
  "denominator": 2.0,
  "error_argument": 0.0
}
```

-----

## Log

**Parameters:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value
- `base:` A Density Function (in-line, or reference) *OR* a Constant Value
- `error_argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the logarithm of the argument in the specified base

**Example:**

```json
{
  "type": "moredfs:log",
  "argument": "minecraft:overworld/erosion",
  "base": 10.0,
  "error_argument": 0.0
}
```

-----

## Log2

**Parameters:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value
- `error_argumenr:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the base-2 logarithm of the input

**Example:**

```json
{
  "type": "moredfs:log2",
  "argument": "minecraft:overworld/erosion",
  "error_argument": 0.0
}
```

-----

## Log2 Floor

**Parameters:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value
- `error_argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the floor of the base-2 logarithm of the input

**Example:**

```json
{
  "type": "moredfs:log2_floor",
  "argument": "minecraft:overworld/erosion",
  "error_argument": 0.0
}
```

-----

## Natural Log

**Parameters:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value
- `error_argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the natural logarithm of the input. If input is <= 0, error_output is returned

**Example:**

```json
{
  "type": "moredfs:ln",
  "argument": "minecraft:overworld/erosion",
  "error_argument": 0.0
}
```

-----

## Negate

**Parameters:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the input multiplied by -1.

**Example:**

```json
{
  "type": "moredfs:negate",
  "argument": "minecraft:overworld/erosion"
}
```

*Note that this can be done using the vanilla using a `"minecraft:mul"` with `-1` as a `argument1/2`, but is less verbose.*

-----

## Polar Coordinates

**Parameters:**

- `N/A`

**Output:**  
(I forgot what this does, atan2 for block x / z).

**Example:**

```json
{
  "type": "moredfs:polar_coords"
}
```

-----

## Power

**Inputs:**

- `base:` A Density Function (in-line, or reference) *OR* a Constant Value
- `exponent:` A Density Function (in-line, or reference) *OR* a Constant Value
- `max_output:` A Double
- `min_output:` A Double
- `error_argument:` An OPTIONAL Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
Output is the `base` field raised to the power of the `exponent` field

**Example:**

```json
{
  "type": "moredfs:power",
  "base": "minecraft:overworld/erosion",
  "exponent": 10,
  "max_output": 1.0,
  "min_output": -10.0,
  "error_argument": -10.0
}
```

-----

## Profiler

**Inputs:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value
- `warm_up:` An Integer
- `iterations:` An Integer

**Output:**  
Whenever this density function is first encountered, a message is printed to the console, signifying the start of the profile of `argument`. Then, it enters two loops: the warm-up and profiling loop. The warm-up loop evaluates `argument` `warm_up` times. This is meant to be used to activate the JIT compiler for `argument`. After that, `System.gc()` is called in an *attempt* to keep performance stable for the upcoming profiling loop. Then the profiling loop evaluates `argument` `iterations` times. After this, the results of the profile are printed to the console: the average operation time of `argument` during the warm-up loop and the profiling loop, and the total time of the profile.

**Example:**

```json
{
  "type": "moredfs:profiler",
  "argument": "minecraft:overworld/erosion",
  "warm_up": 50000,
  "iterations": 10000000,
}
```

-----

## Reciprocal

**Inputs:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value
- `max_output:` An OPTIONAL Double between -Double.MAX_VALUE and Double.MAX_VALUE
- `min_output:` An OPTIONAL Double between -Double.MAX_VALUE and Double.MAX_VALUE
- `error_argument:` An OPTIONAL Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
Output is the inverse of the `argument` field (E.g. 2 -> 0.5). If the output is greater than the `max_output`, `max_output` is output instead. If the output is less than the `min_output`, `min_output` is output. If the `input` is zero, the `error_argument` is output instead

**Example:**

```json
{
  "type": "moredfs:reciprocal",
  "argument": "minecraft:overworld/erosion",
  "max_output": 1.0,
  "min_output": -10.0,
  "error_argument": -10.0
}
```

-----

## Remainder

**Parameters:**

- `numerator:` A Density Function (in-line, or reference) *OR* a Constant Value
- `denominator:` A Density Function (in-line, or reference) *OR* a Constant Value
- `error_argument:` An OPTIONAL Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
Output is the remainder of the `numerator` field divided by the `denominator` field

**Example:**

```json
{
  "type": "moredfs:rem",
  "numerator": "minecraft:overworld/erosion",
  "denom": 3.14159,
  "error_argument": 0.0
}
```

-----

## Round

**Inputs:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are rounded to the nearest integer value

**Example:**

```json
{
  "type": "moredfs:round",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Shift Density Function

**Inputs:**

- `input:` A Density Function (in-line, or reference) *OR* a Constant Value
- `shift_x:` A Density Function (in-line, or reference) *OR* a Constant Value
- `shift_y:` A Density Function (in-line, or reference) *OR* a Constant Value
- `shift_z:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
Output is the output of the `input` density function at the new shifted position, which is the current position shifted `shift_x` blocks in the x-axis, shifted `shift_y` blocks in the y-axis, and shifted `shift_z` blocks in the z-axis

**Example:**

```json
{
  "type": "moredfs:shift",
  "input": "minecraft:overworld/erosion",
  "shift_x": "minecraft:overworld/continents",
  "shift_y": 0,
  "shift_z": 100
}
```

-----

## Sigmoid

**Inputs:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the input with the sigmoid function applied, creating an S-shaped curve

**Example:**

```json
{
  "type": "moredfs:sigmoid",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Signum

**Inputs:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the input with the Signum function applied ( x<0 -> -1, x=0 -> 0, x>0 -> 1).

**Example:**

```json
{
  "type": "moredfs:signum",
  "argument": "minecraft:overworld/continents"
}
```

-----

## Sine

**Inputs:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the input with the sine function applied to them (in radians)

**Example:**

```json
{
  "type": "moredfs:sin",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Square Root

**Inputs:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the input with the Square Root function applied to them

**Example:**

```json
{
  "type": "moredfs:sqrt",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Subtract

**Inputs:**

- `argument1:` A Density Function (in-line, or reference) *OR* a Constant Value
- `argument2:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
Output is equal to `argument1` - `argument2`

**Example:**

```json
{
  "type": "moredfs:subtract",
  "argument1": "minecraft:overworld/erosion",
  "argument2": 0.25
}
```

*Note that this can be done using the vanilla using a `"minecraft:mul"` with -1 as an input, and a `"minecraft:add"`, but is less verbose.*

-----

## Tangent

**Inputs:**

- `argument:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
All values output are the input with the tangent function applied to them (in radians)

**Example:**

```json
{
  "type": "moredfs:tan",
  "argument": "minecraft:overworld/erosion"
}
```

-----

## Value Noise

**Inputs:**

- `sampler`: A `RandomSampler` 
- `size_x:` An OPTIONAL Double (default: 1.0)
- `size_y:` An OPTIONAL Double (default: 1.0)
- `size_z:` An OPTIONAL Double (default: 1.0)
- `salt:` An integer

**Output:**  
Output is value noise generated at the current position

**Example:**

```json
{
  "type": "moredfs:value_noise",
  "seed": 12345,
  "scale_x": 0.01,
  "scale_y": 0.01,
  "scale_z": 0.01
}
```

-----

## Vector Angle

**Inputs:**

- `argument1:` A Density Function (in-line, or reference) *OR* a Constant Value
- `argument2:` A Density Function (in-line, or reference) *OR* a Constant Value

**Output:**  
Output is atan2(arg1,arg2)

**Example:**

```json
{
  "type": "moredfs:vector_angle",
  "argument1": 0.707,
  "argument2": "minecraft:overworld/erosion"
}
```

-----

## X-Coord

**Output:**  
The exact x-coordinate at that position in the world

**Example:**

```json
{
  "type": "moredfs:x"
}
```

-----

## X Clamped Gradient

**Inputs:**

- `from_x:` An integer between -30,000,000 and 30,000,000
- `to_x:` An integer between -30,000,000 and 30,000,000
- `from_value:` A double (float? honestly idk, uses the same logic as the `y_clamped_gradient`)
- `to_value:` A double (float? honestly idk, uses the same logic as the `y_clamped_gradient`)

**Output:**  
Creates a gradient along the x-axis, identically to the `y_clamped_gradient` vanilla density function

**Example:**

```json
{
  "type": "moredfs:x_clamped_gradient",
  "from_x": -1024,
  "to_x": 1024,
  "from_value": -1,
  "to_value": 1
}
```

-----

## Y-Coord

**Output:**  
The exact y-coordinate at that position in the world

**Example:**

```json
{
  "type": "moredfs:y"
}
```

*Note that this can be done using the vanilla `"minecraft:y"` density function, but this is just a `y_clamped_gradient`. I would assume this is faster.*

-----

## Z-Coord

**Output:**  
The exact z-coordinate at that position in the world

**Example:**

```json
{
  "type": "moredfs:z"
}
```

-----

## Z Clamped Gradient

**Inputs:**

- `from_z:` An integer between -30,000,000 and 30,000,000
- `to_z:` An integer between -30,000,000 and 30,000,000
- `from_value:` A double between `-10,000,000` and `10,000,000`
- `to_value:` A double (float? honestly idk, uses the same logic as the `y_clamped_gradient`)

**Output:**  
Creates a gradient along the z-axis, identically to the `y_clamped_gradient` vanilla density function

**Example:**

```json
{
  "type": "moredfs:z_clamped_gradient",
  "from_z": -1024,
  "to_z": 1024,
  "from_value": -1,
  "to_value": 1
}
```

-----

## Back to Top

[↑ Return to Table of Contents](#table-of-contents)