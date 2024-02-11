All effects can be applied with just a single line of code! The effect will progress automatically, and you can run as many effects as you want at once (you can even stack the same effect multiple times!)

> [!IMPORTANT]
> Effects do not affect the animation's built in variables like image_xscale, image_speed, etc. They instead use their own private offset variables.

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
(more coming soon!)

&nbsp;
&nbsp;

# animation_effect_squash_and_strech
Applies a squash and stretch effect based on an animation curve to the specified track. This works by altering the xscale and yscale the sprite is drawn with, without altering the actual image_xscale or image_yscale variables.

https://github.com/KormexGit/GM-Animate/assets/100942509/b448f5da-5f87-4d3a-8971-34492160754d

```gml
animation_effect_squash_and_strech(_duration, _scale, _curve = animation_curve_bounce_once, _reverse_xy = false, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _duration | Real | How long the squash and stretch should last, measured in game frames |
| _scale | Real | How big the squash and stretch should be, measured as a percent. Should typically be a value between 0.1 and 0.9 |
| _curve | Animation Curve Asset | (Optional) The animation curve to use. Use an included one or make your own! |
| _reverse_xy | Bool | (Optional) If true, swaps the x and y channels of the animation curve to make things squash the other way |
| _track | Real (Int) | (Optional) The track to apply the effect to. Pass `all` to apply the effect to every track |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_effect_shake
Applies a shake effect to the specified track. This looks similar to a screenshake, but only applied to a single sprite.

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
| _effect_name | String | A string of the name of the effect to check for. Effect names: "shake", "squash_and_stretch", "hitstop" |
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
| _effect_name | String | A string of the name of the effect to cancel. Effect names: "shake", "squash_and_stretch", "hitstop" |
| _track | Real (Int) | (Optional) The track to check. Pass `all` to cancel the effect on every track |

Returns: N/A (Undefined)