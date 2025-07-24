# Introduction: Welcome to the More Density Functions Wiki!

This mod adds in several unique density function types that lets you accomplish more than the vanillDensity Function types allow you to do.

The namespace used for all of these is `moredfs`, and will be referenced repeatedly in the following examples.

### Notice:

This wiki is written to the best of my ability/understanding. You can check the source code to verify everything. The names of the density function types are defined in main-entry point for their respective versions (e.g. `MoreDensityFunctionsFabric`). The density function’s logic is defined in their respective class files in the `densityfunctions` package in `common`. If you find any correctness issues in either the code or wiki, make an issue report please!

### Wiki Status: WIP (2.0.0)

---

## Table of Contents

**Quick Navigation - Click any function name to jump to its documentation:**

| A-D                                               | E-M                                       | N-S                                               | T-Z                                       |
| ------------------------------------------------- | ----------------------------------------- | ------------------------------------------------- | ----------------------------------------- |
| [Arc Cosine](#arc-cosine)                         | [Floor](#floor)                           | [Natural Log](#natural-log)                       | [Tangent](#tangent)                       |
| [Arc Sine](#arc-sine)                             | [Floor Divide](#floor-divide)             | [Negate](#negate)                                 | [Value Noise](#value-noise)               |
| [Arc Tangent](#arc-tangent)                       | [Floor Modulo](#floor-modulo)             | [Polar Coordinates](#polar-coordinates)           | [Vector Angle](#vector-angle)             |
| [Ceil](#ceil)                                     | [Gradient Magnitude](#gradient-magnitude) | [Power](#power)                                   | [X-Coord](#x-coord)                       |
| [Clamp](#clamp)                                   | [IEEE Remainder](#ieee-remainder)         | [Profiler](#profiler)                             | [X Clamped Gradient](#x-clamped-gradient) |
| [Cosine](#cosine)                                 | [Log](#log)                               | [Reciprocal](#reciprocal)                         | [Y-Coord](#y-coord)                       |
| [Directional Derivative](#directional-derivative) | [Log2](#log2)                             | [Remainder](#remainder)                           | [Z-Coord](#z-coord)                       |
| [Divide](#divide)                                 | [Log2 Floor](#log2-floor)                 | [Round](#round)                                   | [Z Clamped Gradient](#z-clamped-gradient) |
|                                                   | [Modulo](#modulo)                         | [Shift Density Function](#shift-density-function) |                                           |
|                                                   |                                           | [Sigmoid](#sigmoid)                               |                                           |
|                                                   |                                           | [Signum](#signum)                                 |                                           |
|                                                   |                                           | [Sine](#sine)                                     |                                           |
|                                                   |                                           | [Square Root](#square-root)                       |                                           |
|                                                   |                                           | [Subtract](#subtract)                             |                                           |

---

# Density Function Types

Here are the functions in alphabetical order, with their inputs (named and described) and their outputs explained, along with actual examples of `density_function` usage.

All `argument`s that accept a DensityFunction, accept in-line DensityFunctions, references to DensityFunctions, _or_ a Constant Value.

## Arc Cosine

**Parameters:**

- `argument:` Density Function

**Output:**  
All values output are the input with the arc cosine function applied to them (returns radians)

**Example:**

```json
{
  "type": "moredfs:acos",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Arc Sine

**Parameters:**

- `argument:` Density Function

**Output:**  
All values output are the input with the arc sine function applied to them (returns radians)

**Example:**

```json
{
  "type": "moredfs:asin",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Arc Tangent

**Parameters:**

- `argument:` Density Function

**Output:**  
All values output are the input with the arc tangent function applied to them (returns radians)

**Example:**

```json
{
  "type": "moredfs:atan",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Ceil

**Parameters:**

- `argument:` Density Function

**Output:**  
All values output are rounded-up to the nearest integer value

**Example:**

```json
{
  "type": "moredfs:ceil",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Clamp

**Parameters:**

- `argument:` Density Function
- `min:` Double
- `max:` Double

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

---

## Cosine

**Parameters:**

- `argument:` Density Function

**Output:**  
All values output are the input with the cosine function applied to them (in radians)

**Example:**

```json
{
  "type": "moredfs:cos",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Directional Derivative

**Parameters:**

- `argument:` Density Function

**Output:**  
The directional derivative of the input function in the specified direction

**Example:**

```json
{
  "type": "moredfs:derivative",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Divide

**Parameters:**

- `numerator:` Density Function
- `denominator:` Density Function
- `max_output:` Double
- `min_output:` Double
- `error_argument:` Density Function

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

---

## Floor

**Parameters:**

- `argument:` Density Function

**Output:**  
All values output are rounded-down to the nearest integer value

**Example:**

```json
{
  "type": "moredfs:floor",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Floor Divide

**Parameters:**

- `numerator:` Density Function
- `denominator:` Density Function
- `max_output:` Double
- `min_output:` Double
- `error_argument:` Density Function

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

---

## Floor Modulo

**Parameters:**

- `numerator:` Density Function
- `denominator:` Density Function
- `error_argument:` Density Function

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

---

## Gradient Magnitude

**Parameters:**

- `argument_x:` Density Function
- `argument_y:` Density Function
- `argument_z:` Density Function

**Output:**  
The magnitude of the gradient vector formed by the three input components

**Example:**

```json
{
  "type": "moredfs:gradient_magnitude",
  "argument": "minecraft:overworld/erosion"
}
```

---

## IEEE Remainder

**Parameters:**

- `numerator:` Density Function
- `denominator:` Density Function
- `error_argument:` Density Function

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

---

## Log

**Parameters:**

- `argument:` Density Function
- `base:` Density Function
- `error_argument:` Density Function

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

---

## Log2

**Parameters:**

- `argument:` Density Function
- `error_argumenr:` Density Function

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

---

## Log2 Floor

**Parameters:**

- `argument:` Density Function
- `error_argument:` Density Function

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

---

## Natural Log

**Parameters:**

- `argument:` Density Function
- `error_argument:` Density Function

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

---

## Negate

**Parameters:**

- `argument:` Density Function

**Output:**  
All values output are the input multiplied by -1.

**Example:**

```json
{
  "type": "moredfs:negate",
  "argument": "minecraft:overworld/erosion"
}
```

_Note that this can be done using the vanilla using a `"minecraft:mul"` with `-1` as a `argument1/2`, but is less verbose._

---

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

---

## Power

**Inputs:**

- `base:` Density Function
- `exponent:` Density Function
- `max_output:` Double
- `min_output:` Double
- `error_argument:` Density Function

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

---

## Profiler

**Inputs:**

- `argument:` Density Function
- `warm_up:` Integer `>=0`
- `iterations:` Integer `>=0`

**Output:**  
Whenever this density function is first encountered, a message is printed to the console, signifying the start of the profile of `argument`. Then, it enters two loops: the warm-up and profiling loop. The warm-up loop evaluates `argument` `warm_up` times. This is meant to be used to activate the JIT compiler for `argument`. After that, `System.gc()` is called in an _attempt_ to keep performance stable for the upcoming profiling loop. Then the profiling loop evaluates `argument` `iterations` times. After this, the results of the profile are printed to the console: the average operation time of `argument` during the warm-up loop and the profiling loop, and the total time of the profile.

**Example:**

```json
{
  "type": "moredfs:profiler",
  "argument": "minecraft:overworld/erosion",
  "warm_up": 50000,
  "iterations": 10000000
}
```

---

## Reciprocal

**Inputs:**

- `argument:` Density Function
- `max_output:` Double
- `min_output:` Double
- `error_argument:` Density Function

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

---

## Remainder

**Parameters:**

- `numerator:` Density Function
- `denominator:` Density Function
- `error_argument:` Density Function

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

---

## Round

**Inputs:**

- `argument:` Density Function

**Output:**  
All values output are rounded to the nearest integer value

**Example:**

```json
{
  "type": "moredfs:round",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Shift Density Function

**Inputs:**

- `input:` Density Function
- `shift_x:` Density Function
- `shift_y:` Density Function
- `shift_z:` Density Function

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

---

## Sigmoid

**Inputs:**

- `argument:` Density Function

**Output:**  
All values output are the input with the sigmoid function applied, creating an S-shaped curve

**Example:**

```json
{
  "type": "moredfs:sigmoid",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Signum

**Inputs:**

- `argument:` Density Function

**Output:**  
All values output are the input with the Signum function applied ( x<0 -> -1, x=0 -> 0, x>0 -> 1).

**Example:**

```json
{
  "type": "moredfs:signum",
  "argument": "minecraft:overworld/continents"
}
```

---

## Sine

**Inputs:**

- `argument:` Density Function

**Output:**  
All values output are the input with the sine function applied to them (in radians)

**Example:**

```json
{
  "type": "moredfs:sin",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Square Root

**Inputs:**

- `argument:` Density Function

**Output:**  
All values output are the input with the Square Root function applied to them

**Example:**

```json
{
  "type": "moredfs:sqrt",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Subtract

**Inputs:**

- `argument1:` Density Function
- `argument2:` Density Function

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

_Note that this can be done using the vanilla using a `"minecraft:mul"` with -1 as an input, and a `"minecraft:add"`, but is less verbose._

---

## Tangent

**Inputs:**

- `argument:` Density Function

**Output:**  
All values output are the input with the tangent function applied to them (in radians)

**Example:**

```json
{
  "type": "moredfs:tan",
  "argument": "minecraft:overworld/erosion"
}
```

---

## Value Noise

**Inputs:**

- `sampler`: RandomSampler(add annotation me)
- `size_x:` Integer `>=0`
- `size_y:` Integer `>=0`
- `size_z:` Integer `>=0`
- `interpolation:` String of either `"none"`, `"lerp"`, or `"smoothstep"`
- `salt:` An Optional Integer, defaults to = `0`
- `extra_octaves:` An Optional ExtraOctaves
  - `count:` Integer `>=0`
  - `lacunarity:` Double
  - `persistence:` Double

**Output:**  
Output is value noise generated at the current position according to the input parameters.

The `sampler` field is the primary source of randomness for the `value_noise`, it is the value sampled from at the given position in the grid cell defined by the `size` fields. There are many different types of `RandomSampler` that can be used for the source of RNG, and I will not go into detail here about them though...

The `size_c` fields (where c is x, y, or z) determine the scale noise cells of the `value_noise`, in blocks. For example, using `size_x = size_y = size_z = 16` will result in noise where the values are rolled at every 16 blocks on a grid. Using `size_c = 0` results in that coordinate not being used for the noise calculation (more precisely, sampling only at `0` for that coordinate).

The `interpolation` field determines the blending used between noise cells for the `value_noise`. `"none"` results in literally just using that noise value for the entire cell size. E.g. using `size_x = size_y = size_z = 16` will result in 16x16x16 cubes of noise throughout the world, with values determined by the `sampler`.

The `salt` field is used to further increment the RNG seed for `value_noise`. The guarantee I am giving you with `salt` is that changing it even by `1` will result in a completely new RNG seed (with very little correlation) used for that `value_noise` instance, _even if all the other parameters are identical._ You will typically not need to use this except in one of the following scenarios: say you wanted to use a `value_noise` for a biome parameter, and then you liked that distribution and scale so much, that you wanted to use it for another biome parameter. If you leave the salt at the default, `0`, for both values, you would find out you have _identical noise_ for both parameters, which is _not ideal_. The way vanilla gets around this with their implementation of `noise` is by 1. requiring noises to be defined in their own, separate file, which means that every noise will 2. have a file name that is used for the hashing of the RNG seed. Effectively, their `salt` field, is the `noise.json` file name. _That_ is why we need `salt`.

The `extra_octaves` field is an incredibly useful shortcut to adding variation/complexity to the `value_noise`. If you unfamiliar with noise terms like `extra_octaves`, `lacunarity`, and `persistence`, don't worry, they are actually pretty simple! All they do is add additional _layers_ of the same noise on top of itself. I think it is easiest to show this with an example. Say we have the following `value_noise` implementation:

```json
{
  "type": "moredfs:value_noise",
  "sampler": {
    "type": "moredfs:normal",
    "mean": 0,
    "std_dev": 0.125
  },
  "size_x": 128,
  "size_y": 0,
  "size_z": 128,
  "interpolation": "smoothstep"
}
```

Awesome, in a few lines, we have created a decently large-scale 2D `value_noise` density function based on sampling a `normal` distribution. With the `smoothstep` interpolation, this will look pretty cool already. But, it might ironically be too smooth for most purposes (say, wanting more jagged terrain). So, how can we fix this?

Well, if we used a smaller scale for the noise (`size_x = size_z = 32`) that would _certainly_ make it more jagged, but... it would make it jagged and drastic, _everywhere_ and we wouldn't have large-scale transitions in terrain height, only rapid changes.

Ah, I see! Okay here's how we can do it! We can just _add_ the small scale `value_noise` to the normal scaled `value_noise`. But we have to be careful. If we give the smaller scaled `value_noise` the same _influence_ as the larger noise, we will be stuck with those rapid height changes still. We can tune down the influence of the smaller noise by multiplying it by a small value (in this case, `0.5`). If you know anything about minecraft's `noise`, this is actually how the `amplitudes` fields work, except in a bit of a weird and different way.

For us though, if we want to do this without `extra_octaves`, we'd have to do this:

```json
{
  "type": "minecraft:add",
  "argument1": {
    "type": "moredfs:value_noise",
    "sampler": {
      "type": "moredfs:normal",
      "mean": 0,
      "std_dev": 0.125
    },
    "size_x": 128,
    "size_y": 0,
    "size_z": 128,
    "interpolation": "smoothstep"
  },
  "argument2": {
    "type": "minecraft:mul",
    "argument1": 0.5,
    "argument2": {
      "type": "moredfs:value_noise",
      "sampler": {
        "type": "moredfs:normal",
        "mean": 0,
        "std_dev": 0.125
      },
      "size_x": 32,
      "size_y": 0,
      "size_z": 32,
      "interpolation": "smoothstep"
    }
  }
}
```

But we can add even more variance by doing this again, with another identical noise, at a smaller scale, and multiplied by an even smaller value (e.g. `size_x/y/z = 8` and `mul` by `0.25`).

Adding and making _all_ of these noises though is tedious, and we clearly have a pattern going on here! We decided to scale down our size by `0.25` and our influence by `0.5` each time. _That's where `extra_octaves` comes in!_

We can simply the example above by doing:

```json
{
  "type": "moredfs:value_noise",
  "sampler": {
    "type": "moredfs:normal",
    "mean": 0,
    "std_dev": 0.125
  },
  "size_x": 128,
  "size_y": 0,
  "size_z": 128,
  "interpolation": "smoothstep",
  "extra_octaves": {
    "count": 1,
    "lacunarity": 0.25,
    "persistence": 0.5
  }
}
```

And if we just change `count` to `2`, we can add another layer at the parameters we mentioned (`size_x/y/z = 8` and `mul` by `0.25`). Changing `count` to `0` is allowed as an easy way to toggle off `extra_octaves` for dev testing, without having to delete the `extra_octaves` field constantly...

**Example:**

```json
{
  "type": "moredfs:value_noise",
  "sampler": {
    "type": "moredfs:uniform",
    "min": 0.2,
    "max": 1.0
  },
  "size_x": 100,
  "size_y": 2,
  "size_z": 100,
  "interpolation": "lerp",
  "extra_octaves": {
    "count": 3,
    "lacunarity": 0.5,
    "persistence": 1.5
  }
}
```

---

## Vector Angle

**Inputs:**

- `argument1:` Density Function
- `argument2:` Density Function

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

---

## X-Coord

**Output:**  
The exact x-coordinate at that position in the world

**Example:**

```json
{
  "type": "moredfs:x"
}
```

---

## X Clamped Gradient

**Inputs:**

- `from_x:` Integer in the range [`-30,000,000`, `30,000,000`]
- `to_x:` Integer in the range [`-30,000,000`, `30,000,000`]
- `from_value:` Double in the range [`-10,000,000`, `10,000,000`]
- `to_value:` Double in the range [`-10,000,000`, `10,000,000`]

**Output:**  
Creates a gradient along the x-axis, identically to the `y_clamped_gradient` vanillDensity Function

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

---

## Y-Coord

**Output:**  
The exact y-coordinate at that position in the world

**Example:**

```json
{
  "type": "moredfs:y"
}
```

_Note that this can be done using the vanilla `"minecraft:y"` density function, but this is just a `y_clamped_gradient`. I would assume this is faster._

---

## Z-Coord

**Output:**  
The exact z-coordinate at that position in the world

**Example:**

```json
{
  "type": "moredfs:z"
}
```

---

## Z Clamped Gradient

**Inputs:**

- `from_z:` Integer in the range `[-30,000,000, 30,000,000]`
- `to_z:` Integer in the range `[-30,000,000, 30,000,000]`
- `from_value:` Double in the range `[-10,000,000, 10,000,000]`
- `to_value:` Double in the range `[-10,000,000, 10,000,000]`

**Output:**  
Creates a gradient along the z-axis, identically to the `y_clamped_gradient` vanillDensity Function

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

---

## Back to Top

[↑ Return to Table of Contents](#table-of-contents)
