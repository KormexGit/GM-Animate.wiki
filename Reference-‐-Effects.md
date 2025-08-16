All effects can be applied to any animation you've previously started with just a single line of code! The effect will progress automatically, and you can run as many effects as you want at once (you can even stack the same effect multiple times!)

Effects do not affect the animation's built in variables like image_xscale, image_speed, etc. They instead use their own offset variables. This means effects will all be relative to the animation's existing scale, angle, alpha, etc. values. These offset variables exist directly in the animation struct, so if desired they can be accessed to check their values. The names of these offset variables are as follows:
x_offset, y_offset, xscale_offset, yscale_offset, angle_offset, alpha_offset.


> [!NOTE]
> You must have an animation set up on the object before using an effect. Make sure you call animation_start, animation_run, and animation_draw on the object. See the [playing an animation](https://github.com/KormexGit/GM-Animate/wiki/Basics-Guide#playing-your-objects-animations-with-gm-animate) section of the basics guide for details.

# Animation Curves for Effects
Some effects use animation curves. There are a handful of animation curves included in the Animation Curves folder, but you can also make your own. If you do so, follow this format:
- Two channels, one called `x` and one called `y`
- The first point should have an h of 0 and a v of 0
- The final point should have an h of 1 and v of 0
- To keep scale values consistent, try to keep v for the middle points between 1 and -1, with the biggest curve hitting exactly -1 and/or 1

Bezier style curves are recommended!

![image](https://github.com/KormexGit/GM-Animate/assets/100942509/7d1b8072-6476-4629-9863-68dfa0714570)

List of included animation curve names:
- animation_curve_bounce_once
- animation_curve_bounce_twice
- animation_curve_bounce_thrice
- animation_curve_bounce_a_lot
- animation_curve_wave
- animation_curve_one_way_start
- animation_curve_one_way_middle
- animation_curve_one_way_end
- animation_curve_snap_start
- animation_curve_snap_middle
- animation_curve_snap_end

&nbsp;
&nbsp;

# animation_effect_squash_and_stretch
Applies a squash and stretch effect based on an animation curve to the specified track. This works by altering the xscale and yscale the sprite is drawn with, without altering the actual image_xscale or image_yscale variables.

https://github.com/KormexGit/GM-Animate/assets/100942509/bff1eb06-0a7c-400a-8e50-3816678faa90

```gml
animation_effect_squash_and_stretch(_duration, _scale, _loop_count = 1, _curve = animation_curve_bounce_thrice, _reverse_xy = false, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _duration | Real | How long the squash and stretch should last, measured in game frames |
| _scale | Real | How big the squash and stretch should be, measured as a percent. Should typically be a value between 0.1 and 0.9 |
| _loop_count | Real | (Optional) How many times the effect should loop. Pass `infinity` to loop forever |
| _curve | Animation Curve Asset | (Optional) The animation curve to use. Use an included one or make your own! |
| _reverse_xy | Bool | (Optional) If true, swaps the x and y channels of the animation curve to make things squash the other way |
| _track | Real (Int) | (Optional) The track to apply the effect to. Pass `all` to apply the effect to every track |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_effect_pulse
Applies a pulse effect based on an animation curve to the specified track. This works by altering the xscale and yscale the sprite is drawn with, without altering the actual image_xscale or image_yscale variables. This effect only uses the "x" channel of the animation curve, unless _reverse_xy is enabled in which case it will only use the "y" channel.

https://github.com/user-attachments/assets/05d01616-99be-454d-8aa5-6717fe9b33d2

```gml
animation_effect_pulse(_duration, _scale, _loop_count = 1, _curve = animation_curve_bounce_once, _reverse_xy = false, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _duration | Real | How long the pulse should last, measured in game frames |
| _scale | Real | How big the pulse should be, measured as a percent. Should typically be a value between 0.1 and 0.9 |
| _loop_count | Real | (Optional) How many times the effect should loop. Pass `infinity` to loop forever |
| _curve | Animation Curve Asset | (Optional) The animation curve to use. Use an included one or make your own! |
| _reverse_xy | Bool | (Optional) If true, uses the y channel of the animation curve instead of the x channel |
| _track | Real (Int) | (Optional) The track to apply the effect to. Pass `all` to apply the effect to every track |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_effect_sway
Applies a sway effect based on an animation curve to the specified track. This works by altering the image_angle the sprite is drawn with, without altering the actual image_angle variable. This effect only uses the "x" channel of the animation curve, unless `_reverse_xy` is enabled in which case it will only use the "y" channel.

You can optionally add an offset to the x and y that the rotation uses as it's origin. For example, a 50x50 sprite with a centered origin could be given an offset of 0, 25 to make it rotate from the bottom of the sprite instead of the center. This is purely visual and does not affect the actual origin of the sprite at all.

https://github.com/KormexGit/GM-Animate/assets/100942509/48ed3d6c-18ed-4253-a9d0-c7a8de5e9c43

```gml
animation_effect_sway(_duration, _range, _x_offset = 0, _y_offset = 0, _loop_count = 1, _curve = animation_curve_bounce_once, _reverse_xy = false, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _duration | Real | How long the squash and stretch should last, measured in game frames |
| _range | Real | The size of the largest rotation of the sway, measured in degrees |
| _x_offset | Real | (Optional) How much to offset the x origin of the rotation |
| _y_offset | Real | (Optional) How much to offset the y origin of the rotation |
| _loop_count | Real | (Optional) How many times the effect should loop. Pass `infinity` to loop forever |
| _curve | Animation Curve Asset | (Optional) The animation curve to use. Use an included one or make your own! |
| _reverse_xy | Bool | (Optional) If true, uses the y channel of the animation curve instead of the x channel |
| _track | Real (Int) | (Optional) The track to apply the effect to. Pass `all` to apply the effect to every track |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_effect_oscillate
Applies an oscillate effect based on an animation curve to the specified track. This works by applying an offset to the x and y the sprite is drawn at, without changing the actual x and y variables. This effect only uses the "x" channel of the animation curve, unless `_reverse_xy` is enabled in which case it will only use the "y" channel.

By default the animation will oscillate up and down, but you can use the `_direction` argument to make it oscillate at any angle you want.

You can optionally loop this effect to get similar results to applying a sine wave to an object's y coordinate, but with an animation curve.

https://github.com/KormexGit/GM-Animate/assets/100942509/412913cd-5f19-4aac-bd11-9a7d3485ad09

```gml
animation_effect_oscillate(_duration, _range, _direction = 90, _loop_count = 1, _curve = animation_curve_bounce_once, _reverse_xy = false, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _duration | Real | How long the squash and stretch should last, measured in game frames |
| _range | Real | The size of the largest rotation of the sway, measured in degrees |
| _direction | Real | (Optional) What direction the oscillation should go |
| _loop_count | Real | (Optional) How many times the effect should loop. Pass `infinity` to loop forever |
| _curve | Animation Curve Asset | (Optional) The animation curve to use. Use an included one or make your own! |
| _reverse_xy | Bool | (Optional) If true, uses the y channel of the animation curve instead of the x channel |
| _track | Real (Int) | (Optional) The track to apply the effect to. Pass `all` to apply the effect to every track |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_effect_blink
Applies a blink effect based on an animation curve to the specified track. This works by applying an offset to the alpha sprite is drawn at. This effect only uses the "x" channel of the animation curve, unless `_reverse_xy` is enabled in which case it will only use the "y" channel.

https://github.com/KormexGit/GM-Animate/assets/100942509/0d305aa0-f71f-4986-a136-c3f97691eb51

```gml
function animation_effect_blink(_duration, _alpha_range, _loop_count = 1, _curve = animation_curve_wave, _reverse_xy = false, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _duration | Real | How long the blink should last, measured in game frames |
| _alpha_range | Real | The maximum amount alpha should be reduced. Should be a value between 0 (no alpha change) and 1 (will go fully invisible at the peak of the curve) |
| _loop_count | Real | (Optional) How many times the effect should loop. Pass `infinity` to loop forever |
| _curve | Animation Curve Asset | (Optional) The animation curve to use. Use an included one or make your own! |
| _reverse_xy | Bool | (Optional) If true, uses the y channel of the animation curve instead of the x channel |
| _track | Real (Int) | (Optional) The track to apply the effect to. Pass `all` to apply the effect to every track |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_effect_shake
Applies a shake effect to the specified track. Looks similar to a screenshake, but only applied to a single sprite. This works by applying an offset to the x and y the sprite is drawn at, without changing the actual x and y variables.

https://github.com/KormexGit/GM-Animate/assets/100942509/1f1af6d6-d7ff-48c0-b924-c10e2d58c4e8

```gml
animation_effect_shake(_duration, _intensity, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _duration | Real | How long the shake should last, measured in game frames |
| _intensity | Real | The intensity of the shake, measured in pixels |
| _track | Real (Int) | (Optional) The track to apply the effect to. Pass `all` to apply the effect to every track |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_effect_hitstop
Applies a hitstop effect to the specified track. This will stop the animation from progressing for the specified number of frames.

> [!NOTE]
> The hitstop effect is different from pausing. Pausing will pause everything, including effects, while hitstop only stops the animation itself and effects will continue to update.

```gml
animation_effect_hitstop(_duration, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _duration | Real | How long the hitstop should last, measured in game frames |
| _track | Real (Int) | (Optional) The track to apply the effect to. Pass `all` to apply the effect to every track |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_effect_get_count
Counts how many of the specified effect is active on the specified track. This will return 0 if the effect is not present, so it can also be used as a way to check if the effect currently exists at all or has finished.
```gml
animation_effect_get_count(_effect_name, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _effect_name | String | A string of the name of the effect to check for. Effect names: "shake", "squash_and_stretch", "sway", "oscillate", "hitstop" |
| _track | Real (Int) | (Optional) The track to check. Pass `all` to count up the total effects on every track |

Returns: Real

&nbsp;
&nbsp;

# animation_effect_cancel
Cancels all instances of the specified effect on the specified track, ending it early.
```gml
animation_effect_cancel(_effect_name, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _effect_name | String | A string of the name of the effect to cancel. Effect names: "shake", "squash_and_stretch", "sway", "oscillate", "hitstop" |
| _track | Real (Int) | (Optional) The track to check. Pass `all` to cancel the effect on every track |

Returns: N/A (Undefined)