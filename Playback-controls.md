![Playback controls](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-animations.png)

The playback controls allows you to navigate and make edits to the animations.

## Scrubber

Displays and controls the animation time. It will snap to the value defined in the [options screen](https://github.com/acidbubbles/vam-timeline/wiki/Options-screen). By default, `0.1s` increments.

## Frame navigation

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

## Dope sheet

This shows you all animated targets, and are their keyframes.

You can click on a target name to select it, again to deselect it. Selected targets will affect many features of Timeline, such as frame navigation, mocap import, change curve, etc.

You can also click on the target type header to select/deselect all targets within that group.

You can also click on a keyframe to select that target and move the scrubber to that keyframe, effectively selecting a single keyframe. Use the <kbd>ctrl</kbd> key to select multiple keyframes at a specific time.

## Actions

- <kbd>Del</kbd>
- <kbd>Cut</kbd>
- <kbd>Copy</kbd>
- <kbd>Paste</kbd>

## Change curve

## Curves viewer