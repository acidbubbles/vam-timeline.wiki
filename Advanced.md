![VamTimeline Controller Plugin](https://raw.githubusercontent.com/acidbubbles/vam-timeline/master/screenshots/advanced.png)

## Playback Controls

See [Playback](https://github.com/acidbubbles/vam-timeline/wiki/Playback)

## Enable Miss. Targets On All Anims

This will walk through all animations and make sure that if a controller or param is enabled in one animation, it will be in all other animations. This can be useful if you decide to add controllers or params with multiple animations.

## Keyframe Pose (All On)

Activates all controllers that are currently "On" (green) if they were not already, and creates a keyframe at the current time for all On controllers.

## Keyframe Pose (Animated)

Creates a keyframe at the current time for all controllers (creates a keyframe for the current pose)

## Bake Animation (Arm & Record)

This will record the current animation in Virt-A-Mate's built-in recorded animation system. This allows redistributing the scene without the Timeline plugin.

## Import Recorded Animation

This imports a Virt-A-Mate recorded animation (e.g. motion capture) as a timeline animation. Because recorded animations are just a series of specific position, there is no perfect way to translate this to curves.

- `Keyframe Reduction`: Inspired from the paper [Keyframe Reduction Techniques for Motion Capture Data by Onder et al.](https://www.researchgate.net/publication/4343370_Keyframe_Reduction_Techniques_for_Motion_Capture_Data), this tries to break down the largest delta between the curve and the actual position. This will result in only the most useful keyframes being created.
- `N fps`: Simply creates a keyframe every N seconds, e.g. `10 fps` means a frame every 0.1 second.

## Reorder Animation (Move Up)

Changes the order of animations in the Animation drop down.

## Delete Animation

Deletes the current animation

## Reverse Animation

Reverses every keyframe, so the end becomes the beginning and vice versa.

## Export Animation

`Export to .json` allows creating a `.json` file that can be saved and re-loaded on another atom or scene. This can be used either for creating backup of animations, or re-using animations in other scenes. Only enabled controllers will be exported, so keep in mind that when you re-import this animation, already enabled controllers could give different results than expected.



## Sharing animations between atoms

You can use the Export function to use the animation on another atom. The receiving atom must already have the timeline plugin, and be of the same type. This will overwrite all animations.

Note that unless you have animated the `control` controller, the receiving atom will keep it's position, and the animation will be relative to it.

## Publishing without the plugin

You can bake the animation into the scene. Note that if you already have recorded elements, baking will not make the original animation longer. Also, only controllers will be baked, morphs are not yet supported.