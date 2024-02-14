## Docs links

If you're using GM Animate for the first time, check out the [basics guide](Basics-Guide)!

For information about editing an animation's variables, check out [Animation Struct and Variables](Animation-Struct-and-Variables).

For reference on what different functions do, check out the following pages:

[Animation Control:](https://github.com/KormexGit/GM-Animate/wiki/Reference-%E2%80%90-Animation-Control) Contains core functions and those that do not belong to any other particular system.

[Effects:](https://github.com/KormexGit/GM-Animate/wiki/Reference-%E2%80%90-Effects) Information about effects and all functions related to them.

[Animation Queue:](https://github.com/KormexGit/GM-Animate/wiki/Reference-%E2%80%90-Animation-Queue) Information about the animation queue and all functions related to it.


## Some general notes about GM Animate

LTS is supported! Also works for any monthly version 2022.0 or later. 

GM Animate doesn't interfere with GameMaker's built in assigned sprite animation (unless you use [animation_set_instance_mask](https://github.com/KormexGit/GM-Animate/wiki/Reference-%E2%80%90-Animation-Control#animation_set_instance_mask)), so you can continue using built in animation and only use GM Animate when you need one of it's features.

Does **NOT** support having copy on write for arrays enabled, make sure it's disabled to avoid problems.

If a function is prefixed with two underscores `__animation_`, it's a private function and should not be used. Any function that is prefixed with just `animation_` is a public function and is free to use.

