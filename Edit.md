![VamTimeline Controller Plugin](https://raw.githubusercontent.com/acidbubbles/vam-timeline/master/screenshots/timeline-edit.png)

To animate controllers, simply move the scrubber to the desired time, and move the controller in the desired position. Make sure you have enabled them in [Add/Remove Targets](https://github.com/acidbubbles/vam-timeline/wiki/Add-Remove-Targets).

## Playback Controls

See [Playback](https://github.com/acidbubbles/vam-timeline/wiki/Playback)

## Change Curve

Changes the incoming and outgoing tangent of the current keyframe. This simply means: how will the curve look like coming in and out of the keyframe.

- `Leave As-Is`: Keeps the tangents. This could be useful when importing an animation in Timeline, but you won't usually use this.
- `Flat`: The controller will usually slow down, stop and start in the new direction smoothly.
- `Linear`: The controller will stop and start abruptly. Useful for hitting hard objects, like feet on the floor.
- `Smooth`: The controller will pass through the keyframe as smoothly as possible. This is the default, and the most typical transition. Note that your curve can overshoot in some cases between keyframes.
- `Bounce`: A linear transition, but that attempts to leave as fast as the animation entered. The faster the curve comes in, the faster it will go out.
- `Linear -> Flat`: Enters linearly, and continues with flat. An example would be a hand that touches something and then slides.
- `Flat -> Linear`: Slows down before stopping, and continues linearly.
- `Copy Previous`: Will copy whatever comes before it. This is the default for the last frame of a non-looping animation, so when you create keyframes, the last frame will not behave like a looping animation.

Keep in mind that for looping animations, the first and last frames will always be smooth to ensure correct looping. You cannot change this option.

Smooth All Frames is a shortcut to set all keyframes to Smooth.

## Auto Keyframe All Controllers

When enabled, creating a new keyframe will automatically keyframes all other controllers. This can be useful if you are working on a "series of poses".

## Keyframe Display (Top-Right)

This displays the list of keyframe times, which one is currently selected, and the controllers that are affected by it.

For example, `Frames: 0 0.5 [1] 1.5 2` means there are 5 keyframes at a .5 second interval, and the keyframe at 1 second is selected.

## Keyframed Controllers

Every target controller will have a toggle box. If checked, it means there is a keyframe at this frame. Uncheck it to delete that keyframe, and check it to create a keyframe at that time, using the current controller position in the scene.

## Keyframed Params

Every target param will have a toggle box. If checked, it means there is a keyframe at this frame. Uncheck it to delete that keyframe, and check it to create a keyframe at that time, using the current controller position in the scene.

They will also have a slider. This behaves like controllers; if you move them, a keyframe will be created at that time.