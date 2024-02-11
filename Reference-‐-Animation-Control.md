This section has all the basic and miscellaneous functions that aren't tied to any specific system.

# animation_play
```gml
animation_play(_sprite, _loop = true, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _sprite | Sprite Asset | The sprite to use for the animation |
| _loop | Boolean | (Optional) Whether the animation should loop or not when it finishes |
| _track | Real (Int) | (Optional) The track to play the animation on |

Returns: [Animation Struct](Animation-struct-and-changing-variables)

# animation_change
```gml
animation_change(_sprite, _starting_image_index = 0, _loop = true, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _sprite | Sprite Asset | The sprite to change the animation to |
| _starting_image_index | Real (Int) | (Optional) The frame to start the new animation on. Pass -1 to keep the image_index of the previous animation |
| _loop | Boolean | (Optional) Whether the animation should loop or not when it finishes |
| _track | Real (Int) | (Optional) The track to change the animation of |

Returns: [Animation Struct](Animation-struct-and-changing-variables)

# animation_draw
```gml
animation_draw(_x = x, _y = y, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _x | Real | (Optional) The x coordinate to draw the animation at |
| _y | Real | (Optional) The y coordinate to draw the animation at |
| _track | Real (Int) | (Optional) The track to draw. Accepts `all` |

Returns: N/A (undefined)

# animation_set_instance_mask
```gml
animation_set_instance_mask(_use_scale = false, _use_angle = false, _track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _use_scale | Bool | (Optional) Whether to apply the animation's image_xscale and image_yscale to the object or not |
| _use_angle | Bool | (Optional) Whether to apply the animation's image_angle to the object or not|
| _track | Real (Int) | (Optional) The track to base the mask on |

Returns: N/A (undefined)

# animation_get
```gml
animation_get(_track = 0)
```
| Argument | Type | Description |
| --- | --- | --- |
| _track | Real (Int) | (Optional) The track to get. Accepts `all` |

Returns: [Animation Struct](Animation-struct-and-changing-variables) or array of animation structs