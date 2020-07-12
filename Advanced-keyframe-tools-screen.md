![Advanced keyframe tools screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-advanced-keyframe-tools.png)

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

## Reverse Animation

Reverses every keyframe, so the end becomes the beginning and vice versa.
