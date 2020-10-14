![Mocap screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-mocap.png)

Accessible from the [more screen](https://github.com/acidbubbles/vam-timeline/wiki/More-screen).

Imports a Virt-A-Mate recorded animation (e.g. motion capture) as a timeline animation. Because recorded animations are just a series of specific position, there is no perfect way to translate this to curves.

## Import options

- `Keyframe Reduction`: Inspired from the paper [Keyframe Reduction Techniques for Motion Capture Data by Onder et al.](https://www.researchgate.net/publication/4343370_Keyframe_Reduction_Techniques_for_Motion_Capture_Data), this tries to break down the largest delta between the curve and the actual position. This will result in only the most useful keyframes being created.
- `N fps`: Simply creates a keyframe every N seconds, e.g. `10 fps` means a frame every 0.1 second.

## Minimum distance between frames

While creating keyframes, if two keyframes represent a distance lower than this, it will be skipped.

## Minimum rotation between frames

While creating keyframes, if two keyframes represent a roation lower than this, it will be skipped.

## Max frames per second

Importing animations will never create more keyframes than this. This effectively means "minimum distance in time between frames".

## Import recorded animation (mocap)

Starts the import process, which can take some time. Only selected targets will be imported. The animation length will also automatically be changed.

## Reduce float params keyframes

This is useful for plugins creating keyframes for float params, for example face animations imported from other software or from face capture software. It will simplify those animations in a similar way to mocap.

## Mocap controllers now

This is a great way to do mocap directly in timeline, in sync with your animation. For example, you could animate each hand separately while the rest of the animation is playing.

When pressing this button, every selected controller will automatically be marked for record, and Virt-A-Mate will wait for you to press spacebar or select. Once you do, the animation will start playing and mocap will start recording, and automatically end when the current animation has completed. Your mocap will automatically be simplified using the current import settings.

You can re-import as often as you want with different settings. When you're happy, you can clear the atom's mocap.

## Record float params now

You can animate any morphs or float params while the animation is playing. When pressing this button, the targets screen will show. When you are ready, press spacebar or select, and move the float params sliders as needed. When the animation completes, you will be brought back to the mocap screen, and keyframes will be simplified automatically.

## Clear atom's mocap

This will clear all motion capture for the current atom, including controllers that were not imported in Timeline.