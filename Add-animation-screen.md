![Add animation screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-animations-add-anim.png)

This screen allows you to create new animations on the current segment and layer.

Accessible from the [add animations screen](https://github.com/acidbubbles/vam-timeline/wiki/Add-animations-screen).

From here you can add new animations and layers. You can also copy, split and merge animations.

# Add animations

## Create new

This will create a empty animation. The first keyframe will use the current target values (regardless of the keyframes, so you can choose any time between keyframes).

## Create new (carry settings)

Same as Create new, except most settings (loop, length, speed, etc) will be carried over to the animation copy.

## Create copy

Copies every keyframes and all settings of the current animation to a new one.

## Split at scrubber position

Will crop the current animation between 0 seconds and the current time, and create another animation containing the keyframes from the current time to the last frame. If there is no keyframe at the scrubber position, a new keyframe will be created from the curves value at this point.

## Merge with next animation

Adds all keyframes from the next animation after the current animation's keyframes.

## Create Transition

This will create a new animation to transition between the current one and the one configured in the Next Animation configured in the [edit screen](https://github.com/acidbubbles/vam-timeline/wiki/Edit-screen). For this option to be enabled, you must have a next animation configured.

## Add options

Those options will affect any animations created using the previous buttons.

- New animation name: You can select what the new animation name should be. By default, it will automatically select a unique new name from the current animation name by incrementing the number at the end of the animation name.
- Add at position: Where the new animation should be added.
- Auto-create in other atoms: If other atoms do not have the animation name already, it will be created in all other atoms.

# Add layers

## Create new layer

This will create a new empty animation in a new layer.

## Split selection to new layer

This will create a new layer, and split all animations of the current layer, moving the selected targets to the new animations.