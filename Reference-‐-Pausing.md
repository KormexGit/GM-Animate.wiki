Some of the pausing functions listed below are only available in automatic mode. See [this page](https://github.com/KormexGit/GM-Animate/wiki/Manual-Mode-vs-Automatic-Mode) for more details on automatic mode.

Each [animation struct](https://github.com/KormexGit/GM-Animate/wiki/Animation-Struct-and-Variables) has a `paused` variable inside. You can access and set this variable directly, or use one of the functions below to set it. 


# animation_set_pause

Sets the pause state of an animation. You can also change the `paused` variable in the [animation struct](https://github.com/KormexGit/GM-Animate/wiki/Animation-Struct-and-Variables) directly.

> [!NOTE]
> Pausing is different from the hitstop effect. Pausing will pause everything, including effects, while hitstop only stops the animation itself and effects will continue to update.

```gml
animation_set_pause(_pause, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _pause | Boolean | Whether to pause (true) or unpause (false) |
| _track | Real (Int) | (Optional) The track to set pausing for. Pass `all` to pause all tracks at once |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_get_pause

Returns if an animation track is currently paused or not.

```gml
animation_get_pause(_track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _track | Real (Int) | (Optional) The track to check. Pass `all` to check if _every_ track is paused |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_set_pause_all

Sets the pause state for _every currently active animation in the game._ This is not specific to the calling instance, it will set the pause state for every existing animation on a global scale. Note that new animations started after this is called will not be paused, so you can do something like call this as you pause the game and then still use GM animate for pause menu animations.

```gml
animation_set_pause_all(_pause)
```
| Argument | Type | Description |
| --- | --- | --- |
| _pause | Boolean | Whether to pause (true) or unpause (false) |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# Automatic mode only 

When using automatic mode, there is a second option for pausing: you can pause the global time source. This will which pause the entire animation system, including animations started after the pause. 

# animation_set_global_pause

> [!IMPORTANT]
> This function is only available when using automatic mode!

Pauses or unpauses the global time source used by GM Animate. This will stop all animations from updating in any way, including ones started after this function is called. If you instead want to pause only animations that already exist, use [animation_set_pause_all](https://github.com/KormexGit/GM-Animate/wiki/Reference-%E2%80%90-Pausing#animation_set_pause_all).

```gml
animation_set_global_pause(_pause)
```
| Argument | Type | Description |
| --- | --- | --- |
| _pause | Boolean | Whether to pause (true) or unpause (false) |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_get_global_pause

> [!IMPORTANT]
> This function is only available when using automatic mode!

Returns whether the global time source is currently paused or not.
```gml
animation_get_global_pause()
```

Returns: N/A (Undefined)
