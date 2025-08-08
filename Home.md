# Welcome to the More Density Functions Wiki!

This mod adds in several unique density function types that lets you accomplish more than the vanilla Density Function types allow you to do.

The namespace used for all of these is `moredfs`, and will be referenced repeatedly in the following examples.

### Notice:

This wiki is written to the best of my ability/understanding. You can check the source code to verify everything (on their respective branches). The names of the density function types are defined in main-entry point for their respective versions (e.g. `MoreDensityFunctionsFabric`). The density function's logic is defined in their respective class files in the `densityfunctions` package in `common`. If you find any correctness issues in either the code or wiki, make an issue report please!

### Wiki Status: Up to Date! (2.1.0)

---

## Table of Contents

**Click any name to jump to its documentation!**

**[Density Functions:](#density-function-types)**

1. [Arc Cosine](#arc-cosine)
2. [Arc Sine](#arc-sine)
3. [Arc Tangent](#arc-tangent)
4. [Cache](#cache)
5. [Ceil](#ceil)
6. [Clamp](#clamp)
7. [Cosine](#cosine)
8. [Derivative](#derivative)
9. [Divide](#divide)
10. [Floor](#floor)
11. [Floor Divide](#floor-divide)
12. [Floor Modulo](#floor-modulo)
13. [Gradient Magnitude](#gradient-magnitude)
14. [IEEE Remainder](#ieee-remainder)
15. [Log](#log)
16. [Log2](#log2)
17. [Log2 Floor](#log2-floor)
18. [Modulo](#modulo)
19. [Natural Log](#natural-log)
20. [Negate](#negate)
21. [Polar Coordinates](#polar-coordinates)
22. [Power](#power)
23. [Profiler](#profiler)
24. [Reciprocal](#reciprocal)
25. [Remainder](#remainder)
26. [Round](#round)
27. [Shift](#shift)
28. [Sigmoid](#sigmoid)
29. [Signum](#signum)
30. [Sine](#sine)
31. [Square Root](#square-root)
32. [Subtract](#subtract)
33. [Tangent](#tangent)
34. [Value Noise](#value-noise)
35. [Vector Angle](#vector-angle)
36. [X-Coord](#x-coord)
37. [X Clamped Gradient](#x-clamped-gradient)
38. [Y-Coord](#y-coord)
39. [Z-Coord](#z-coord)
40. [Z Clamped Gradient](#z-clamped-gradient)

**[Random Samplers:](#random-sampler-types)**

1. [Beta](#beta)
2. [Binomial](#binomial)
3. [Exponential](#exponential)
4. [Gamma](#gamma)
5. [Geometric](#geometric)
6. [Normal](#normal)
7. [Poisson](#poisson)
8. [Uniform](#uniform)

---

# Density Function Types

## Coordinate Functions

Functions that directly output coordinate values or create gradients along coordinate axes.

### X-Coord

**Inputs:**

- `N/A`

**Output:**  
The exact x-coordinate at that position in the world

**Example:**

```json
{
  "type": "moredfs:x"
}
```

---

### Y-Coord

**Inputs:**

- `N/A`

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

### Z-Coord

**Inputs:**

- `N/A`

**Output:**  
The exact z-coordinate at that position in the world

**Example:**

```json
{
  "type": "moredfs:z"
}
```

---

### X Clamped Gradient

**Inputs:**

- `from_x:` Integer in the range [`-30,000,000`, `30,000,000`]
- `to_x:` Integer in the range [`-30,000,000`, `30,000,000`]
- `from_value:` Double in the range [`-10,000,000`, `10,000,000`]
- `to_value:` Double in the range [`-10,000,000`, `10,000,000`]

**Output:**  
Creates a gradient along the x-axis, identically to the `y_clamped_gradient` vanilla Density Function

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

### Z Clamped Gradient

**Inputs:**

- `from_z:` Integer in the range [`-30,000,000`, `30,000,000`]
- `to_z:` Integer in the range [`-30,000,000`, `30,000,000`]
- `from_value:` Double in the range [`-10,000,000`, `10,000,000`]
- `to_value:` Double in the range [`-10,000,000`, `10,000,000`]

**Output:**  
Creates a gradient along the z-axis, identically to the `y_clamped_gradient` vanilla DensityFunction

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

### Polar Coordinates

**Inputs:**

- `N/A`

**Output:**  
Computes the angle (in radians) of the current `(x, z)` block position relative to the origin `(0, 0)` through `atan2(x, z)`

**Example:**

```json
{
  "type": "moredfs:polar_coords"
}
```

---

## Trigonometric Functions

Functions that perform trigonometric operations (sine, cosine, tangent) and their inverse operations.

### Arc Cosine

**Inputs:**

- `argument:` DensityFunction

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

### Arc Sine

**Inputs:**

- `argument:` DensityFunction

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

### Arc Tangent

**Inputs:**

- `argument:` DensityFunction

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

### Cosine

**Inputs:**

- `argument:` DensityFunction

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

### Sine

**Inputs:**

- `argument:` DensityFunction

**Output:**  
All values output are the input with the sine function applied to them (in radians)

**Example:**

```json
{
  "type": "moredfs:sine", // NOTE: it is currently `moredfs:sine` not `moredfs:sin` due to a typo in the code, this will change upon 2.2.0's release
  "argument": "minecraft:overworld/erosion"
}
```

---

### Tangent

**Inputs:**

- `argument:` DensityFunction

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

### Vector Angle

**Inputs:**

- `argument1:` DensityFunction
- `argument2:` DensityFunction

**Output:**  
Given the coordinate system, `argument1`, and `argument2`, the output is the angle (in radians) between the position formed by `(argument1, argument2)` relative to the origin `(0, 0)` through `atan2(argument1, argument2)`

**Example:**

```json
{
  "type": "moredfs:vector_angle",
  "argument1": 0.707,
  "argument2": "minecraft:overworld/erosion"
}
```

---

## Arithmetic Operations

Functions that perform basic mathematical operations like addition, subtraction, multiplication, and division.

### Divide

**Inputs:**

- `numerator:` DensityFunction
- `denominator:` DensityFunction
- `max_output:` Double
- `min_output:` Double
- `error_argument:` DensityFunction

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

### Floor Divide

**Inputs:**

- `numerator:` DensityFunction
- `denominator:` DensityFunction
- `max_output:` Double
- `min_output:` Double
- `error_argument:` DensityFunction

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

### Floor Modulo

**Inputs:**

- `numerator:` DensityFunction
- `denominator:` DensityFunction
- `error_argument:` DensityFunction

**Output:**  
Output is the floor'd remainder of the `numerator` field divided by the `denominator` field. If the `divisor` field is zero, `error_argument` is output instead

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

### IEEE Remainder

**Inputs:**

- `numerator:` DensityFunction
- `denominator:` DensityFunction
- `error_argument:` DensityFunction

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

### Modulo

**Inputs:**

- `numerator:` DensityFunction
- `denominator:` DensityFunction
- `error_argument:` DensityFunction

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

### Negate

**Inputs:**

- `argument:` DensityFunction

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

### Power

**Inputs:**

- `base:` DensityFunction
- `exponent:` DensityFunction
- `max_output:` Double
- `min_output:` Double
- `error_argument:` DensityFunction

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

### Reciprocal

**Inputs:**

- `argument:` DensityFunction
- `max_output:` Double
- `min_output:` Double
- `error_argument:` DensityFunction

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

### Remainder

**Inputs:**

- `numerator:` DensityFunction
- `denominator:` DensityFunction
- `error_argument:` DensityFunction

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

### Square Root

**Inputs:**

- `argument:` DensityFunction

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

### Subtract

**Inputs:**

- `argument1:` DensityFunction
- `argument2:` DensityFunction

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

## Logarithmic Functions

Functions that perform logarithmic operations with various bases.

### Log

**Inputs:**

- `argument:` DensityFunction
- `base:` DensityFunction
- `error_argument:` DensityFunction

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

### Log2

**Inputs:**

- `argument:` DensityFunction
- `error_argumenr:` DensityFunction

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

### Log2 Floor

**Inputs:**

- `argument:` DensityFunction
- `error_argument:` DensityFunction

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

### Natural Log

**Inputs:**

- `argument:` DensityFunction
- `error_argument:` DensityFunction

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

## Rounding and Clamping Functions

Functions that modify values by rounding, clamping, or applying step functions.

### Ceil

**Inputs:**

- `argument:` DensityFunction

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

### Clamp

**Inputs:**

- `argument:` DensityFunction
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

### Floor

**Inputs:**

- `argument:` DensityFunction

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

### Round

**Inputs:**

- `argument:` DensityFunction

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

### Sigmoid

**Inputs:**

- `argument:` DensityFunction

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

### Signum

**Inputs:**

- `argument:` DensityFunction

**Output:**  
All values output are the input with the Signum function applied (`x<0 -> -1, x=0 -> 0, x>0 -> 1`).

**Example:**

```json
{
  "type": "moredfs:signum",
  "argument": "minecraft:overworld/continents"
}
```

---

## Calculus and Derivative Functions

Functions that perform calculus operations like derivatives and gradient calculations.

### Derivative

**Inputs:**

- `argument:` DensityFunction
- `component_x:` An Optional DerivativeComponent\*
  - `step:` Integer `>0`
  - `direction:` DensityFunction
- `component_y:` An Optional DerivativeComponent\*
  - `step:` Integer `>0`
  - `direction:` DensityFunction
- `component_z:` An Optional DerivativeComponent\*
  - `step:` Integer `>0`
  - `direction:` DensityFunction

\*Note: Although they are all Optional, at least one must be defined.

**Output:**  
The directional derivative of the input function in the specified direction

**Example:**

```json
{
  "type": "moredfs:derivative",
  "argument": "minecraft:overworld/erosion",
  "component_x": {
    "step": 128,
    "direction": "minecraft:overworld/continents"
  }
}
```

---

### Gradient Magnitude

**Inputs:**

- `argument:` DensityFunction
- `step_x:` An Optional Integer `>0`\*
- `step_y:` An Optional Integer `>0`\*
- `step_z:` An Optional Integer `>0`\*

\*Note: Although they are all Optional, at least one must be defined.

**Output:**  
The magnitude of the gradient vector formed by the three input components

**Example:**

```json
{
  "type": "moredfs:gradient_magnitude",
  "argument": "minecraft:overworld/erosion",
  "step_x": 10
}
```

---

## Spatial Transformation Functions

Functions that modify the spatial evaluation of other density functions.

### Shift

**Inputs:**

- `argument:` DensityFunction
- `shift_x:` DensityFunction
- `shift_y:` DensityFunction
- `shift_z:` DensityFunction

**Output:**  
Output is the output of the `argument` density function at the new shifted position, which is the current position shifted `shift_x` blocks in the x-axis, shifted `shift_y` blocks in the y-axis, and shifted `shift_z` blocks in the z-axis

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

## Noise Generation Functions

Functions that generate various types of noise for procedural generation.

### Value Noise

**Inputs:**

- `sampler`: RandomSampler(add annotation me)
- `size_x:` Integer `>=0`
- `size_y:` Integer `>=0`
- `size_z:` Integer `>=0`
- `interpolation:` String of either `"none"`, `"lerp"`, or `"smoothstep"`
- `salt:` An Optional Integer, defaults to = `0`
- `extra_octaves:` An Optional ExtraOctaves, defaults to ExtraOctaves{count: 0, ..}
  - `count:` Integer `>=0`
  - `lacunarity:` Double
  - `persistence:` Double

**Output:**  
Output is value noise generated at the current position according to the input parameters.

<details>
<summary><code>sampler</code></summary>

The `sampler` field is the primary source of randomness for the `value_noise`, it is the value sampled from at the given position in the grid cell defined by the `size` fields. There are many different types of `RandomSampler` that can be used for the source of RNG, and I will not go into detail here about them though... visit [Random Samplers](#random-sampler-types) for more details.

</details>

<details>
<summary><code>size_x</code>, <code>size_y</code>, <code>size_z</code></summary>

The `size_x`, `size_y`, `size_z` fields determine the scale noise cells of the `value_noise`, in blocks. For example, using `size_x = size_y = size_z = 16` will result in noise where the values are rolled at every 16 blocks on a grid. Using `size_c = 0` results in that coordinate not being used for the noise calculation (more precisely, sampling only at `0` for that coordinate).

</details>

<details>
<summary><code>interpolation</code></summary>

The `interpolation` field determines the blending used between noise cells for the `value_noise`. `"none"` results in literally just using that noise value for the entire cell size. E.g. using `size_x = size_y = size_z = 16` will result in 16x16x16 cubes of noise throughout the world, with values determined by the `sampler`.

</details>

<details>
<summary><code>salt</code></summary>

The `salt` field is used to further increment the RNG seed for `value_noise`. The guarantee I am giving you with `salt` is that changing it even by `1` will result in a completely new RNG seed (with very little correlation) used for that `value_noise` instance, _even if all the other Inputs are identical._ You will typically not need to use this except in one of the following scenarios: say you wanted to use a `value_noise` for a biome parameter, and then you liked that distribution and scale so much, that you wanted to use it for another biome parameter. If you leave the salt at the default, `0`, for both values, you would find out you have _identical noise_ for both Inputs, which is _not ideal_. The way vanilla gets around this with their implementation of `noise` is by 1. requiring noises to be defined in their own, separate file, which means that every noise will 2. have a file name that is used for the hashing of the RNG seed. Effectively, their `salt` field, is the `noise.json` file name. _That_ is why we need `salt`.

</details>

<details>
<summary><code>extra_octaves</code></summary>

The `extra_octaves` field is an incredibly useful shortcut to adding variation/complexity to the `value_noise`. If you unfamiliar with noise terms like `extra_octaves`, `lacunarity`, and `persistence`, don't worry, they are actually pretty simple! All they do is add additional _layers_ of the same noise on top of itself. I think it is easiest to show this with an example.

Say we have the following `value_noise` implementation:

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

Adding and making _all_ of these noises though is tedious, and we clearly have a pattern going on here! We decided to scale down our size by `4` and our influence by `0.5` each time. _That's where `extra_octaves` comes in!_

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
    "lacunarity": 4,
    "persistence": 0.5
  }
}
```

And if we just change `count` to `2`, we can add another layer at the Inputs we mentioned (`size_x/y/z = 8` and `mul` by `0.25`). Changing `count` to `0` is allowed as an easy way to toggle off `extra_octaves` for dev testing, without having to delete the `extra_octaves` field constantly...

</details>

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
    "lacunarity": 2,
    "persistence": 0.66
  }
}
```

---

## Utility Functions

Functions that provide utility features like caching and profiling.

### Cache

**Inputs:**

- `argument:` DensityFunction

**Output:**  
The value of `argument` at that position. If it is the first time that position is used, it performs the calculation of `argument` and then stores it in a cache. If the position is used again, it uses the cache for the value instead.

**Example:**

```json
{
  "type": "moredfs:cache",
  "argument": "minecraft:overworld/erosion"
}
```

### Profiler

**Inputs:**

- `argument:` DensityFunction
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

# Random Sampler Types

These produce randomly sampled values based on their `type`, and designed to be used in implementations of `NoiseDensityFunctions`, such as `value_noise`'s `sampler` field. Most of them internally use smart optimizations, but there is definitely significant performance variance with them, depending on their inputs. If you have any suggestions, file an issue report (or make a PR if you are really dedicated :P)

### Beta

**Inputs:**

- `alpha:` Double `>0`
- `beta:` Double `>0`

**Output:**  
Produces sampled values from a [Beta Distribution](https://en.wikipedia.org/wiki/Beta_distribution)

**Example:**

```json
{
  "type": "moredfs:beta",
  "alpha": 1.0,
  "beta": 0.2
}
```

---

### Binomial

**Inputs:**

- `trials:` Integer in the range [`0`, `1,000,000`]
- `probability:` Double in the range [`0.0`, `1.0`]

**Output:**  
Produces sampled values from a [Binomial Distribution](https://en.wikipedia.org/wiki/Binomial_distribution)

**Example:**

```json
{
  "type": "moredfs:binomial",
  "trials": 20,
  "probability": 0.1
}
```

---

### Exponential

**Inputs:**

- `lambda:` Double `>0`

**Output:**  
Produces sampled values from an [Exponential Distribution](https://en.wikipedia.org/wiki/Exponential_distribution)

**Example:**

```json
{
  "type": "moredfs:exponential",
  "lambda": 0.33
}
```

---

### Gamma

**Inputs:**

- `shape:` Double `>0`
- `scale:` Double

**Output:**  
Produces sampled values from a [Gamma Distribution](https://en.wikipedia.org/wiki/Gamma_distribution)

**Example:**

```json
{
  "type": "moredfs:gamma",
  "shape": 0.5
  "scale": 0.1
}
```

---

### Geometric

**Inputs:**

- `probability:` Double on the range (`0.0`, `1.0`]

**Output:**  
Produces sampled values from a [Geometric Distribution](https://en.wikipedia.org/wiki/Geometric_distribution)

**Example:**

```json
{
  "type": "moredfs:geometric",
  "probability": 0.2
}
```

---

### Normal

**Inputs:**

- `mean:` Double
- `std_dev:` Double `>0`

**Output:**  
Produces sampled values from a [Normal Distribution](https://en.wikipedia.org/wiki/Normal_distribution)

**Example:**

```json
{
  "type": "moredfs:normal",
  "mean": 0.5,
  "std_dev": 0.125
}
```

---

### Poisson

**Inputs:**

- `lambda:` Double `>0`

**Output:**  
Produces sampled values from a [Poisson Distribution](https://en.wikipedia.org/wiki/Poisson_distribution)

**Example:**

```json
{
  "type": "moredfs:poisson",
  "lambda": 1.1
}
```

---

### Uniform

**Inputs:**

- `min:` Double
- `max:` Double `>=min`

**Output:**  
Produces sampled values from a [Uniform Distribution](https://en.wikipedia.org/wiki/Uniform_distribution)

**Example:**

```json
{
  "type": "moredfs:uniform",
  "min": 0.25,
  "max": 0.75
}
```

---

## Back to Top

[↑ Return to Table of Contents](#table-of-contents)
