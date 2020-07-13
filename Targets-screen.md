![Targets screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-targets.png)

This is where you will spend most of your time in Timeline. This screen shows all targets, their values, and means to change them.

If the checkbox is checked, it means there is a keyframe at that time. If it's not, it means the value is interpolated. Check the checkbox to create a keyframe at the current time, with the current value. Uncheck it to delete the keyframe and revert to the interpolated value.

Note that if you have selected targets, only those targets will be shown, making it easier to work on a subset of your targets without scrolling. To see everything while having a selection, uncheck the "Fitler unselected targets" checkbox.

## Trigger targets

You can create multiple trigger tracks. Each track will invoke the start, transition and end triggers based on that track's keyframe.

## Controller targets

To animate controllers, simply move the scrubber to the desired time, and move the controller in the desired position. Make sure you have enabled them in [add/remove targets screen](https://github.com/acidbubbles/vam-timeline/wiki/Add-remove-targets-screen).

Note that changing controllers position and rotation in the "Move" tab or by loading a pose will not be detected automatically. You can use the [advanced keyframe tools screen](https://github.com/acidbubbles/vam-timeline/wiki/Advanced-keyframe-tools-screen) to keyframe all targets at once, or simply uncheck and check the box.

By selecting the small arrow, you can open the controller properties directly.

When in this screen, selecting controllers will show their path in game. This can be very useful to preview what the animation look like, but remember that physics may affect the actual path.

## Float param targets

You can modify the slider directly to create a keyframe. You can select the small arrow to open advanced options, such as the ability to increase range or select the default value.
