# Animation Struct
animation_play (or animation_get, after animation_play has been called) will return the struct of data used for an animation. This struct contains all of that animation's variables as well as some private methods.

## Built in variables that you can freely edit:
The following variables are the same as GM built ins, in both name and functionality:
- image_index
- image_speed
- image_xscale
- image_yscale
- image_angle
- image_blend
- image_alpha

> [!NOTE]
> x and y are not present in the struct. The position of the animation is set in the arguments for animation_draw.

Example of changing variables, both by storing the animation up front and by using animation_get later:
```
//Create event
anim_main = animation_play(spr_idle);
anim_main.image_speed = 0.5;
animation_play(spr_weapon, true, 1);

//Step event
if hsp != 0 {
  animation_change(spr_walk);
  anim_main.image_xscale = sign(hsp);
  var weapon = animation_get(1);
  weapon.image_xscale = anim_main.image_xscale;
}
```

> [!IMPORTANT]
> image_xscale, image_yscale, and image_angle will not affect the object's collision mask unless you use animation_set_instance_mask.

## (Not) Changing sprite_index
sprite_index is present, but changing it directly will not update the framerate of the animation to the new sprite, so it is not recommended to change it. Instead, animation_play can be called again to swap to a different animation, but this creates a new animation struct and thus will reset any active effects, the animation queue, and changes you made to editable variables. Use animation_change instead if you want to change which sprite is used without creating a new struct and resetting things.

## Additional variables that you are free to edit:
- loop
> boolean, determines if the animation loops or not. Can also be accessed with animation_get_looping and animation_set_looping.

- paused
> boolean, pausing will stop the animation and any active effects from progressing. Can also be accessed with animation_get_pause, animation_set_pause, and animation_set_pause_all.

> [!NOTE]
> Pausing is different from the hitstop effect. Pausing will pause everything, including effects, while hitstop only stops the animation itself and effects continue updating.