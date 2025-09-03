# Version History
This page is the *somewhat* complete version history for More Density Functions (Starting at 2.1.0 for now, will be updated to be more inclusive later...)

The surface level changes should be fine, but the Internal Code Changes will likely be more extensive, and thus, is more likely to be less complete.

### Wiki Status: 2.2.0

## History
<details>
<summary><h2>2.2.0</h2></summary>

- Changed `moredfs:sine` to `moredfs:sin` for consistency across other trig functions
- Added new density functions
   - `moredfs:dot_product`
   - `moredfs:gapped_grid_square_spiral`
   - `moredfs:single_channel_image_tessellation`
   - `moredfs:distance`
   - `moredfs:radius`
   - `moredfs:radius_3d`
   - `moredfs:or_else`
   - `moredfs:cosh`
   - `moredfs:sinh`
   - `moredfs:tanh`
   - `moredfs:mod`
   - `moredfs:cbrt`
   - `moredfs:resolver`
- Used more accurate min/max value ranges for density functions
   - `moredfs:x`
   - `moredfs:y`
   - `moredfs:z`
   - `moredfs:div`
   - `moredfs:floor_div`
   - `moredfs:floor_mod`
   - `moredfs:log2`
   - `moredfs:log2_floor`
   - `moredfs:ln`
   - `moredfs:power`
   - `moredfs:reciprocal`
   - `moredfs:rem`
   - `moredfs:sqrt`
   - `moredfs:tan`
   - `moredfs:log`
   - `moredfs:acos`
   - `moredfs:asin`
   - `moredfs:gradient_magnitude`
   - `moredfs:ieee_rem`
- Removed `min_output`, `max_output`, and `error_argument` fields from *every* density function that used them (e.g. `moredfs:div`, `moredfs:reciprocal`, `moredfs:tan`, `moredfs:floor_mod`, etc.)
  - `min_output` and `max_output` can be replaced with the vanilla `minecraft:min` and `minecraft:max` density functions
  - `error_argument` has been replaced with the `moredfs:or_else` density function, which will use the `fallback` argument in the case that `argument` returns a non-finite double (e.g. `NaN`, `∞`, `-∞`)
- Changed `moredfs:floor_mod` and `moredfs:floor_div` implementations from using `StrictMath` and `int`s to `double` based implementations that don’t throw errors
- Fixed `moredfs:profiler` from starting multiple `profiles` of the same function
- Removed `moredfs:cache` because it was 1. broken, 2. causing memory leaks, 3. hard to implement within Minecraft's existing cache system
- Changed `RandomSamplers` to no longer be use the `moredfs` namespace (e.g. `moredfs:normal` is now just `normal`)
- Added new `DistanceMetrics`, which can be used with `moredfs:distance` and will likely have future use as well (look at you, Worley!)
- <details>
   <summary><b>Internal Code Changes</b></summary>

   - Added a decent bit more documentation to some of the functions, definitely not perfect but an improvement
   - Added a `TypedCodec<T>` constant to all of the registered features. This is so I can define the type identifier (e.g. `sin` in `moredfs:sin`) along *with* the `Codec` in one place, regardless of what mod loader I'm registering for
   - Changed the Optional field system to instead be required with a default value
   - Removed some redundant `MoreDensityFunctionsConstants` `Codec`s by using `ExtraCodecs` instead
   - `RegistryKey` system for Registering to Minecraft's normal Registry; this was more useful before I refactored `RandomSampler` to not use the default Registry (as you'll see below)
   - Added a `Codec` for converting a `List` to an `[]` for, probably performance?
   - Added a new `DistanceMetric` system with `Codec` for future use, likely in `WorleyNoise`, but also for the newly added `moredfs:distance` density function
   - Added a new `AnonymousTypedCodec` and `AnonymousTypedCodecRegistry` system, that allows me to easily define and register `Codec`s with a type identifier, that cannot be referenced. I'm explicitly choosing not to allow references for `DistanceMetric`s and `RandomSampler`s because I don't like the reference holder system, and I don't believe them to be particularly useful to have. If you're doing something *that* involved with them, you likely will know how to data-gen or Ctrl+F yourself
  </details>
</details>