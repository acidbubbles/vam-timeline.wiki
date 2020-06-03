![VamTimeline Controller Plugin](https://raw.githubusercontent.com/acidbubbles/vam-timeline/master/screenshots/timeline-edit.png)

The playback controls are on every screen, though not all buttons are always displayed, depending on whether they can be used in the current screen.

Note that if you have setup the [Floating UI](https://github.com/acidbubbles/vam-timeline/wiki/Floating-UI), all linked atoms will play, stop and scrub together, for the selected atom.

## Scrubber

Displays and controls the animation time. It will snap to the value defined in the [Animation Settings](https://github.com/acidbubbles/vam-timeline/wiki/Animation-Settings) screen, by default

## Frame Nav

Navigates between all frames or the frames of the selected animation target. The middle button snaps to the closest second.

## Play

Starts the animation, or resumes it if paused.

## Stop

When playing, pauses the animation at the current time. When paused, resets the time to zero.

## Dope Sheet

This shows you all animated targets, and for each, where are the keyframes. You can click on a target to filter it, or on a keyframe to jump to that time.

Selected frames will affect `Previous Frame`, `Next Frame`, `Change Curve` (in [Edit](https://github.com/acidbubbles/vam-timeline/wiki/Edit)), `Cut / Delete Frame`, `Copy Frame` and show the curves for those targets.