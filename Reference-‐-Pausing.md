Each [animation struct](https://github.com/KormexGit/GM-Animate/wiki/Animation-Struct-and-Variables) has a `paused` variable inside. You can access and set this variable directly, or use one of the functions below to set it. 


# animation_set_pause

Sets the pause state of an animation. You can also change the `paused` variable in the [animation struct](https://github.com/KormexGit/GM-Animate/wiki/Animation-Struct-and-Variables) directly.

> [!NOTE]
> Pausing is different from the hitstop effect. Pausing will pause everything, including effects, while hitstop only stops the animation itself while effects will continue to update.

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
