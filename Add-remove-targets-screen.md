![More screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-targets-add.png)

Accessible from the [targets screen](https://github.com/acidbubbles/vam-timeline/wiki/Targets-screen).

This is where you will decide what should be controlled by the animation or not.

## Add triggers track

Adds a new triggers track. The only reason you need more than one is if you want to call "end triggers" or use transition triggers in the middle of an animation.

## Animate controller

Select a controller to animate, and select `Add Controller`. If the controller is off, the controller's position and rotation will be enabled, and the first keyframe will be created with it's current position and rotation.

## Animate storable / param

You can animate any float param. For morphs, you must enable the `Animatable` toggle in the top-right corner of the morphs you want to animate. Once enabled, you can animate them in the [targets screen](https://github.com/acidbubbles/vam-timeline/wiki/Targets-screen).

## Remove

To delete a target animation and all its keyframe, select the controller and select Remove. Note that this will remove it from all animations within the current layer.