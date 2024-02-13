Animation events allow you to make a chunk of code run every time a sprite hits a specific frame (or frames), without needing to continually check if the animation is on that frame. This is useful for things like footstep sounds or spawning particle effects.

# animation_event_add

```gml
animation_event_add(_sprite, _frame, _callback, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _sprite | Sprite Asset | The sprite to use make an event for |
| _frame | Real/Array/All | The frame (or frames) to run the callback function on |
| _callback | function/method | A function or method with the code you want to run when the frames are hit |
| _track | Real (Int) | (Optional) The track to add the event to. Accepts `all` |

Returns: N/A (Undefined)

&nbsp;
&nbsp;

# animation_event_remove

```gml
animation_event_remove(_frame, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _frame | Real/Array/All | The frame (or frames) remove events from. Accepts `all` |
| _track | Real (Int) | (Optional) The track to remove the event from. Accepts `all` |

Returns: N/A (Undefined)