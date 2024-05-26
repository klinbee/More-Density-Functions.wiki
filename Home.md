# Introduction: Welcome to the More Density Functions Wiki!   
This mod adds in several unique density functions that lets you accomplish more than the vanilla density functions allow you to do.

The namespace used for all of these is `more_dfs`, and will be referenced repeatedly in the following examples.

### ⚠️ NOTE!!! SOME INFO MAY BE INACCURATE OR NOT FULLY TRUE!   
You can check the source code to verify everything. The names of the functions are defined in `MoreDensityFunctionsMain` and the function's logic is defined in their respective class files in the `density_function_types` package. Some info may change as well with development! Do not be afraid to point out bugs/issues to me, and suggest fixes. I am 10000% open to changes. Make a Pull Request or just make an Issue report. Either is fine with me. 😄 

There also may be bad code (especially the division sections ehehe)

### Wiki Status: OUT OF DATE 5/26/2024


# Functions

Here are the functions, with their inputs (named and described) and their outputs explained, along with an actual example of a `density_function`.

## Ceil
Inputs:   

   `argument:` A Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

   All values output are rounded-up to the nearest integer value   

Example:
```
{
  "type": "more_dfs:ceil",
  "argument": "minecraft:overworld/erosion"
}
```


## Floor
Inputs:   

   `argument:` A Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

   All values output are rounded-down to the nearest integer value   

Example:
```
{
  "type": "more_dfs:floor",
  "argument": "minecraft:overworld/erosion"
}
```


## Round
Inputs:   

   `input:` A Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

   All values output are rounded to the nearest integer value   

Example:
```
{
  "type": "more_dfs:round",
  "argument": "minecraft:overworld/erosion"
}
```


## X-Coord

Output:   

   The exact x-coordinate at that position in the world   

Example:
```
{
  "type": "more_dfs:x"
}
```

## Y-Coord

Output:   

   The exact y-coordinate at that position in the world   

Example:
```
{
  "type": "more_dfs:y"
}
```
*Note that this can be done using the vanilla `"minecraft:y"` density function, but this is just a `y_clamped_gradient`. I would assume this is faster.*

## Z-Coord

Output:   

   The exact z-coordinate at that position in the world   

Example:
```
{
  "type": "more_dfs:z"
}
```

## X Clamped Gradient
Inputs:   

   `from_x:` An integer between -30,000,000 and 30,000,000   
   `to_x:` An integer between -30,000,000 and 30,000,000   
   `from_value:` A double (float? honestly idk, uses the same logic as the `y_clamped_gradient`)   
   `to_value:` A double (float? honestly idk, uses the same logic as the `y_clamped_gradient`)   


Output:   

   Creates a gradient along the x-axis, identically to the `y_clamped_gradient` vanilla density function   

Example:
```
{
  "type": "more_dfs:x_clamped_gradient",
  "from_x": -1024,
  "to_x": 1024,
  "from_value": -1,
  "to_value": 1
}

```

## Z Clamped Gradient
Inputs:   

   `from_z:` An integer between -30,000,000 and 30,000,000   
   `to_z:` An integer between -30,000,000 and 30,000,000   
   `from_value:` A double (float? honestly idk, uses the same logic as the `y_clamped_gradient`)   
   `to_value:` A double (float? honestly idk, uses the same logic as the `y_clamped_gradient`)   


Output:   

   Creates a gradient along the z-axis, identically to the `y_clamped_gradient` vanilla density function   

Example:
```
{
  "type": "more_dfs:z_clamped_gradient",
  "from_x": -1024,
  "to_x": 1024,
  "from_value": -1,
  "to_value": 1
}

```



## Sine
Inputs:   

   `input:` A Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

   All values output are the input with the sine function applied to them (in radians)

Example:
```
{
  "type": "more_dfs:sine",
  "argument": "minecraft:overworld/erosion"
}
```


## Signum
Inputs:   

   `argument:` A Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

   All values output are the input with the Signum function applied ( x<0 -> -1, x=0 -> 0, x>0 -> 1).

Example:
```
{
  "type": "more_dfs:signum",
  "argument": "minecraft:overworld/continents"
}
```


## Square Root
Inputs:   

   `argument:` A Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

   All values output are the input with the Square Root function applied to them   

Example:
```
{
  "type": "more_dfs:sqrt",
  "argument": "minecraft:overworld/erosion"
}
```


## Reciprocal
Inputs:   

   `input:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `max_output:` An OPTIONAL Double between -Double.MAX_VALUE and Double.MAX_VALUE   
   `min_output:` An OPTIONAL Double between -Double.MAX_VALUE and Double.MAX_VALUE     
   `error_output:` An OPTIONAL Density Function (in-line, or reference) *OR* a Constant Value  
  
Output:   

Output is the inverse of the `input` field (E.g. 2 -> 0.5). If the output is greater than the `max_output`, `max_output` is output instead. If the output is less than the `min_output`, `min_output` is output. If the `divisor` input is zero, the `error_value` is output instead

Example:
```
{
  "type": "more_dfs:reciprocal",
  "input": "minecraft:overworld/erosion",
  "max_output": 1,
  "min_output": -10,
  "error_output": -10
}
```

## Floor Division
Inputs:   

   `dividend:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `divisor:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `max_output:` An OPTIONAL Double
   `min_output:` An OPTIONAL Double  
   `error_output:` An OPTIONAL Density Function (in-line, or reference) *OR* a Constant Value        

Output:   

   Output is the `dividend` field divided by the `divisor` field. If the output is greater than the `max_output`, `max_output` is output instead. If the output is less than the `min_output`, `min_output` is output. If the `divisor` input is zero, the `error_value` is output instead. Note that here, there is no `error_output` field, which means the default output function of a constant 0 is used

Example:
```
{
  "type": "more_dfs:div",
  "dividend": "minecraft:overworld/erosion",
  "divisor": "minecraft:overworld/continents"
  "max_output": 1,
  "min_output": -10,
  "error_output": 0
}
```



## Floor Division
Inputs:   

   `dividend:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `divisor:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `max_output:` An OPTIONAL Double
   `min_output:` An OPTIONAL Double   
   `error_output:` An OPTIONAL Density Function (in-line, or reference) *OR* a Constant Value    

Output:   

   Output is the `dividend` field divided by the `divisor` field with flooring applied. If the output is greater than the `max_output`, `max_output` is output instead. If the output is less than the `min_output`, `min_output` is output. If the `divisor` input is zero, the `error_value` is output instead.  Note that here, there is no `max_output` field, which means the default max of 1 is used

Example:
```
{
  "type": "more_dfs:floor_div",
  "dividend": "minecraft:overworld/erosion",
  "divisor": "minecraft:overworld/continents"
  "min_output": -10,
  "error_output": -10
}
```


## Power
Inputs:   

   `base:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `exp:` A Density Function (in-line, or reference) *OR* a Constant Value     
   `max_output:` An OPTIONAL Double
   `min_output:` An OPTIONAL Double   
   `error_output:` An OPTIONAL Density Function (in-line, or reference) *OR* a Constant Value  

Output:   

   Output is the `base` field raised to the power of the `exp` field

Example:
```
{
  "type": "more_dfs:power",
  "base": "minecraft:overworld/erosion",
  "exp": 0.5,
  "max_output": 1,
  "min_output": -10,
  "error_output": -10
}
```


## Modulo
Inputs:   

   `dividend:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `divisor:` A Density Function (in-line, or reference) *OR* a Constant Value      
   `error_output:` An OPTIONAL Density Function (in-line, or reference) *OR* a Constant Value  

Output:   

   Output is the remainder of the `dividend` field divided by the `divisor` field. If the `divisor` field is zero, `error_value` is output instead

Example:
```
{
  "type": "more_dfs:mod",
  "dividend": {
    "type": "more_dfs:x"
  },
  "divisor": 16,
  "error_output": 0
}
```

## Floor Modulo
Inputs:   

   `dividend:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `divisor:` A Density Function (in-line, or reference) *OR* a Constant Value     
   `error_output:` An OPTIONAL Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

 Output is the floor’d remainder of the `dividend` field divided by the `divisor` field. If the `divisor` field is zero, `error_value` is output instead

Example:
```
{
  "type": "more_dfs:floor_mod",
  "dividend": {
    "type": "more_dfs:x"
  },
  "divisor": 16,
  "error_output": 0
}
```

## Negate
Inputs:   

   `argument:` A Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

   All values output are the input multiplied by -1.  

Example:
```
{
  "type": "more_dfs:negate",
  "argument": "minecraft:overworld/erosion"
}
```
*Note that this can be done using the vanilla using a `"minecraft:mul"` with -1 as an input, but is less verbose.*

## Subtract
Inputs:   

   `argument1:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `argument2:` A Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

   Output is equal to `argument1` - `argument2`

Example:
```
{
  "type": "more_dfs:subtract",
  "argument1": "minecraft:overworld/erosion",
  "argument2": 0.25
}
```
*Note that this can be done using the vanilla using a `"minecraft:mul"` with -1 as an input, and a `"minecraft:add"`, but is less verbose.*


## Shift Function
Inputs:   

   `input:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `shift_x:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `shift_y:` A Density Function (in-line, or reference) *OR* a Constant Value   
   `shift_z:` A Density Function (in-line, or reference) *OR* a Constant Value   

Output:   

   Output is the output of the `input` density function at the new shifted position, which is the current position shifted `shift_x` blocks in the x-axis, shifted `shift_y` blocks in the y-axis, and shifted `shift_z` blocks in the z-axis  

Example:
```
{
  "type": "more_dfs:shift_df",
  "input": "minecraft:overworld/erosion",
  "shift_x": "minecraft:overworld/continents"
  "shift_y": 0,
  "shift_z": 100
}
```