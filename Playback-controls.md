![Playback controls](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-animations.png)

The playback controls allow you to navigate and make edits to the animations. On the top, you will find the tabs, and on the left, the playback controls themselves. On the right is the "screen", which can be accessed using the tabs as well as buttons in italic.

## Tabs

Tabs are the main way to navigate screens. They will update the right side of the panel.

- [Animations](https://github.com/acidbubbles/vam-timeline/wiki/Animations-screen) lets you see and manage all animations and layers
- [Targets](https://github.com/acidbubbles/vam-timeline/wiki/Targets-screen) lets you see all targets and make modifications to them
- [Edit](https://github.com/acidbubbles/vam-timeline/wiki/Edit-screen) lets you configure the animation's name, length, looping, and other options
- [Sequence](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen) lets you configure sequencing and blending
- [More...](https://github.com/acidbubbles/vam-timeline/wiki/More-screen) allows importing and exporting animations and offers more advanced features such as bulk edit and mocap.

When Virt-A-Mate is in play mode, Timeline will be [locked](https://github.com/acidbubbles/vam-timeline/wiki/Lock-screen).

## Frame navigation

- <kbd>&lt; ƒ</kbd> Moves back one frame. When targets are selected in the dope sheet, it will only cycle frames within the selected targets.
- <kbd>-1s</kbd> Moves back one second from the current time.
- <kbd>-.1s</kbd> Moves back one tenth of a second from the current time.
- <kbd>[|]</kbd> Snaps to the closest second.
- <kbd>+.1s</kbd> Moves forward one tenth of a second from the current time.
- <kbd>+1s</kbd> Moves forward one second from the current time.
- <kbd>&gt; ƒ</kbd> Moves forward one frame. When targets are selected in the dope sheet, it will only cycle frames within the selected targets.

## ► All

Starts the current animation and all "default" animations on other layers. Sequenced animations will play if configured.

## ► [Clip]

Starts the current animation, or resumes it if paused. Only affect other layers in the [same set or with the same name](https://github.com/acidbubbles/vam-timeline/wiki/Layers%2C-groups-and-animation-sets), and will play similarly in other atoms. It will not play sequenced animations. Use to work on the current clip.

## ■ Stop

When playing, pauses the animation at the current time. When paused, resets the time to zero.

## Scrubber

Displays and controls the animation time. It will snap to the value defined in the [options screen](https://github.com/acidbubbles/vam-timeline/wiki/Options-screen). By default, `0.1s` increments.

You can also zoom in by using the left and right ends of the black bar with "100%" written on it, as well as move the zoomed area left and right.

On the left, you can switch from Dope Sheet mode to Curves mode.

## Dope sheet mode

This shows you all animated targets and their keyframes, grouped by storable (e.g. all morphs, all controls, all float params of a given plugin etc.).

You can click on a target name to select it, again to deselect it. Selected targets will affect many features of Timeline, such as frame navigation, mocap import, change curve, etc.

You can click on the target type header to select/deselect all targets within that group at once.

You can click on the arrow in the target headers to collapse the list of targets (selected targets will still show when collapsed).

You can also click on a keyframe to select that target and move the scrubber to that keyframe, effectively selecting a single keyframe. Use the <kbd>ctrl</kbd> key to select multiple keyframes at a specific time.

You can right-click on a target controller to select it in VaM.

## Curves mode

This will show the x, y and z curves for controllers, or the value for float params. It is helpful to see what the resulting curve looks like. Right now, this is only a viewer and no modifications can be done in this component. Rotation is not displayed.

![Curves mode](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-curves.png)

## Actions

- <kbd>Del</kbd> deletes all keyframes at the current time for the selected targets.
- <kbd>Cut</kbd> copies and deletes all keyframes at the current time for the selected targets.
- <kbd>Copy</kbd> copies all keyframes at the current time for the selected targets. Targets without keyframes will not be copied.
- <kbd>Paste</kbd> will overwrite or create copied keyframes at the current time. This works on any animation of the same layer.

## Curve type

This will change the curve type at the current time for all keyframes of selected targets.

- `Smooth (Global)`: Attempts to make the curve as smooth as possible. Every keyframe will be affected. Ideal for loops with regular movement.
- `Smooth (Local)`: Default curve type. Attempts to keep the curve speed smooth through the keyframe. Only affects the segments before and after the keyframe. May overshoot. Ideal for most human movements.
- `Linear`: Abrupt stop and start. Useful for when an object hits something without bouncing.
- `Constant`: Change value at the keyframe time without interpolation. Ideal for eye movements or "teleportation".
- `Flat`: The animation will slow down to constant speed, and re-accelerate again. This will never overshoot, and is ideal for the top or bottom of a curve, for example for a smile morph.
- `Bounce`: Accelerates towards the keyframe, and immediately change direction with the same force. Ideal for a bouncing effect.
- `Linear -> Flat`: Linear curve followed by a flat curve. Useful for feet leaving the ground.
- `Flat -> Linear`: Flat curve followed by a linear curve.
- `Copy Previous Keyframe`: Default for the last frame of non-looping controller targets. This is a special curve type that will always copy the same values as the previous keyframe. This lets you create a non-looping animation from scratch, and avoids your last frame "going back" to the first frame. This curve type will clear as soon as you change that controller's position or rotation.