![VamTimeline Controller Plugin](https://raw.githubusercontent.com/acidbubbles/vam-timeline/master/screenshots/controllers.png)

## Playback Controls

See [Playback](https://github.com/acidbubbles/vam-timeline/wiki/Playback)

## Controller filtering

To allow moving between the frames of a specific controller instead of stopping at every frame of every controller, you canuse the `Filter Target` drop down. This will also make the `Change Curve`, `Cut`, `Copy` and `Paste` features only affect a single frame of a single controller, instead of all affected controller of that frame. Note that this will still allow you to move and create frames for other controllers.

## Curve options

You can choose what kind of tangent to apply on keyframes. This will change what the curve looks like. A flat curve will slow down to zero, and re-accelerate. A smooth curve will try to keep momentum between keyframes, and a linear curve will move in a straight line. The bounce curve accelerates, and bounces back at the same speed.

Keep in mind that the first and last frames will always be smooth to ensure correct looping. You cannot change this option.

By default, new keyframes will automatically select a smooth curve, but deleting a keyframe will not reset that curve. This can result in weird movements; you can use the `Smooth` curve type on those frames to reset them, or use `Smooth All Frames` to reset every keyframe to a smooth version.