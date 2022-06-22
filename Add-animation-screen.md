![Add animation screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-animations-add-anim.png)

This screen allows you to create new animations on the current segment and layer.

Accessible from the [add animations screen](https://github.com/acidbubbles/vam-timeline/wiki/Add-animations-screen).

# Create animation

## New animation name

You can select what the new animation name should be. By default, it will automatically select a unique new name from the current animation name by incrementing the number at the end of the animation name.

## Add at position

Where the new animation should be added.

## Options

- `Copy settings`: Uses the current animations duration and options from the `Edit` screen.
- `Copy keyframes`: Creates a complete copy of the current animation.
- `Create on all layers`: Create the animation on every layer of the current segment.
- `Create in other atoms`: Whether to create the animation on other atoms. Note that some options, keyframes and position will not be synchronized.
- `Stay in this screen`: Will not exit the create animation screen, allowing you to create multiple animations quickly.

## Create animation

Will create the animation using the previous options.

# Advanced

## Split at scrubber position

Will crop the current animation between 0 seconds and the current time, and create another animation containing the keyframes from the current time to the last frame. If there is no keyframe at the scrubber position, a new keyframe will be created from the curves value at this point.

## Create Transition

This will create a new animation to transition between the current one and the one configured in the Next Animation configured in the [edit screen](https://github.com/acidbubbles/vam-timeline/wiki/Edit-screen). For this option to be enabled, you must have a next animation configured.

## Merge with next animation

Adds all keyframes from the next animation after the current animation's keyframes.
