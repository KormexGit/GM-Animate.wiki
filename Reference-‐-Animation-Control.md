This section has all the basic and miscellaneous functions that aren't tied to any specific system.

# animation_play
```gml
animation_play(_sprite, _loop = true, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _sprite | Sprite Asset | The sprite to use for the animation |
| _loop | Boolean | (Optional) Whether the animation should loop or not when it finishes |
| _track | Integer | (Optional) The track to play the animation on |

Returns: [Animation Struct](Animation-struct-and-changing-variables)

# animation_change
```gml
animation_change(_sprite, _starting_image_index = 0, _loop = true, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _sprite | Sprite Asset | The sprite to change the animation to |
| _starting_image_index | Integer | (Optional) The frame to start the new animation on. Pass -1 to keep the image_index of the previous animation |
| _loop | Boolean | (Optional) Whether the animation should loop or not when it finishes |
| _track | Integer | (Optional) The track to change the animation of |

Returns: [Animation Struct](Animation-struct-and-changing-variables)