![Playback controls](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-animations.png)

The playback controls allows you to navigate and make edits to the animations. On the top you will find the tabs, and on the left, the playback controls themselves. On the right is the "screen", which can be accessed using the tabs as well as buttons in italic.

## Tabs

Tabs are the main way to navigate screens. They will update the right side of the panel.

- [Animations](https://github.com/acidbubbles/vam-timeline/wiki/Animations-screen) lets you see and manage all animations and layers
- [Targets](https://github.com/acidbubbles/vam-timeline/wiki/Targets-screen) lets you see all targets and make modifications to them
- [Edit](https://github.com/acidbubbles/vam-timeline/wiki/Edit-screen) lets you configure animation name, sequencing, looping and other options
- [More...](https://github.com/acidbubbles/vam-timeline/wiki/More-screen) allows importing and exporting animations, and offers more advanced features such as bulk edit and mocap.

When Virt-A-Mate is in play mode, Timeline will be [locked](https://github.com/acidbubbles/vam-timeline/wiki/Lock-screen).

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

- <kbd>Del</kbd> deletes all keyframes at the current time for the selected targets.
- <kbd>Cut</kbd> copies and deletes all keyframes at the current time for the selected targets.
- <kbd>Copy</kbd> copies all keyframes at the current time for the selected targets. Targets without keyframes will not be copied.
- <kbd>Paste</kbd> will overwrite or create copied keyframes at the current time. This works on any animation of the same layer.

## Change curve

This will change the curve type at the current time for all keyframes of selected targets.

- `Leave As-Is`: Will not change the in and out tangent. Useful when the animation was created outside of Timeline.
- `Flat`: Default curve type for float params. Animation will slow down to zero, and re-accelerate again. This will never overshoot.
- `Flat (Long)`: Same as `Flat` but with a longer flat time.
- `Linear`: Abrupt stop and start. Useful for when an object hits something without bouncing.
- `Smooth`: Default curve type for controllers. Attempts to keep the curve speed smooth through the keyframe. May overshoot.
- `Constant`: Change value at the keyframe time without interpolation. Useful for eye movements or "teleportation".
- `Bounce`: Accelerates towards the keyframe, and immediately change direction with the same force. Simulates a bouncing effect.
- `Linear -> Flat`: Linear curve followed by a flat curve. Useful for feet leaving the ground.
- `Flat -> Linear`: Flat curve followed by linear curve.
- `Copy Previous Keyframe`: Default for the last frame of non-looping controller targets. This is a special curve type that will always copy the same values as the previous keyframe. This is useful as you create a non-looping animation from scratch, as this avoids your last frame "going back" to the first frame. This curve type will clear as soon as you change that controller's position or rotation.

## Curves viewer

This is helpful to see what the result curve looks like. Right now, this is only a viewer and no modifications can be done in that component.