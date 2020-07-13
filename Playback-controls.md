![Playback controls](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-animations.png)

The playback controls allows you to navigate and make edits to the animations.

## Scrubber

Displays and controls the animation time. It will snap to the value defined in the [options screen](https://github.com/acidbubbles/vam-timeline/wiki/Options-screen). By default, `0.1s` increments.

## Frame Navigation

- <kbd>&lt; ƒ</kbd> Moves back one frame. When targets are selected in the dope sheet, it will only cycle frames within the selected targets.
- <kbd>-1s</kbd> Moves back one second from the current time.
- <kbd>-.1s</kbd> Moves back one tenth of a second from the current time.
- <kbd>[|]</kbd> Snaps to the closest second.
- <kbd>+.1s</kbd> Moves forward one tenth of a second from the current time.
- <kbd>+1s</kbd> Moves forward one second from the current time.
- <kbd>&gt; ƒ</kbd> Moves forward one frame. When targets are selected in the dope sheet, it will only cycle frames within the selected targets.

## ► Seq

Starts the current animation and all "default" animations on other layers. If a next animation is configured, it will sequence after the configured time. Use to preview the final result.

## ► Clip

Starts the current animation, or resumes it if paused. Does not affect other layers, but will play on other atoms with matching animation names. If a next animation is configured, it will be ignored. Use to work on the current clip.

## ■ Stop

When playing, pauses the animation at the current time. When paused, resets the time to zero.

## Dope Sheet

This shows you all animated targets, and for each, where are the keyframes. You can click on a target to filter it, or on a keyframe to jump to that time.

Selected frames will affect `Previous Frame`, `Next Frame`, `Change Curve` (in [Edit](https://github.com/acidbubbles/vam-timeline/wiki/Edit)), `Cut / Delete Frame`, `Copy Frame` and show the curves for those targets.