![Bulk screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-bulk.png)

Accessible from the [more screen](https://github.com/acidbubbles/vam-timeline/wiki/More-screen).

This screen can be used for making changes on multiple keyframes at once.

## Selection Range

Select a start and end time using the selection sliders. The sliders will snap at keyframes of selected targets.

You can also move the scrubber or use the next/previous frame buttons and click on the "Start/End at current time" button.

The display will show your selection, and which keyframes are selected. The start and end times are inclusive.

## Delete, Cut, copy and paste frame(s)

Same as the options in the playback controls, but apply on the selected range.

## Change curve

Same as the change curve option in the playback controls, but apply on the selected range.

## Offset controllers...

This is a very powerful option that lets you offset all keyframes of controllers. This can be useful to move or rotate the whole animation or a subset of the animation at once. One example is if you parent or unparent something, the animation will be relative to a different point. You can use this to move the whole animation back to the desired point. Another example is for mocap, where one of the controllers was not aligned right. You can adjust the alignement on the whole animation.

Click on <kbd>Start offset controllers mode...</kbd>, make the changes you need without changing the time, and press apply when you're done.

- `Move relative to root` will offset the whole Timeline animation. Choose this mode, move the root controller, and apply.
- `Pivot` allows you to reorient an animation. For example, imagine the right hand pushing forward. If you use the pivot mode to rotate the hand sideways, it'll then push sideways.
- `Offset` mode will move the hand sideways but it'll still move forward. Pivot mode is useful when you need to reorient and realign controllers, and offset is useful if the movement is right but the position/angle is wrong, such as misaligned mocap recordings.