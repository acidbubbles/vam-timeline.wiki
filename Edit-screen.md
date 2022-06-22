![Edit screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-edit.png)

![Edit screen (continued)](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-edit-2.png)

You can configure each animation here.

# Name

## Layer Name

The name of this animation's layer. This will rename the layer for all animations sharing that layer. Learn more in the [layers page](https://github.com/acidbubbles/vam-timeline/wiki/Layers%2C-groups-and-animation-sets).

## Animation Name

The name of the animation. If your animation name contains a `/`, for example, `Idle/Standing`, [sequencing](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen#play-next) will be able to randomize animations within that `Idle` group.

# Speed

## Speed (Global)

The speed of all animations. This is cumulative with local speed and Virt-A-Mate's time scale.

## Speed (Local)

The speed of the current animation. This is cumulative with global speed and Virt-A-Mate's time scale.

# Options

## Loop

Whether the animation should loop. When looping, the last keyframe becomes non-editable, since it will automatically be the same as the first frame.

# Length

This allows resizing the current animation:

- `Crop/Extend (End)`: Adds a keyframe; if resizing smaller than the animation length, will delete keyframes at the end. It will also create a keyframe at the new length's position if one doesn't already exist.
- `Crop/Extend (Begin)`: Adds a keyframe at the beginning and offsets everything else; if resizing smaller than the animation length, will delete keyframes at the beginning.
- `Crop/Extend (Time)`: Moves frames after the current time, effectively spacing keyframes around the current time.
- `Stretch`: Extends all keyframe duration, effectively changing the speed of the animation.
- `Loop`: Adds keyframes by repeating the animation, looping the animation. Reducing the animation length behaves like Crop/Extend (End).

Select a new length (in seconds), and press Apply to make the change. The slider will snap to the [Snap](https://github.com/acidbubbles/vam-timeline/wiki/Options-screen#snap) setting.

# Pose

See the [pose page](https://github.com/acidbubbles/vam-timeline/wiki/Pose) to learn how Timeline allows saving and loading poses, and how to use it in your animations.

- `Save pose`: Overwrites the current pose with the current one.
- `Pose: Include Root`: Whether the `control` node should be saved in the pose.
- `Pose: Include Bones & Controls`: Whether the controllers (head, feet, etc) state should be saved; this includes whether nodes are on or off, parented, their position etc (including for off nodes).
- `Pose: Include Pose Morphs`: Whether to include morphs in the pose (non-default morphs only will be saved).
- `Pose: Use Merge Load`: Whether to keep current morphs; this can be surprising if you have morphs set to their default value, since it will not restore the morph in that case. Setting this to true will reset all pose morphs.
- `Apply saved pose`: Applies to currently saved pose to the model (will not create keyframes).
- `Clear saved pose`: Deletes the pose.
- `Copy current pose`: Copies the current pose to the clipboard of the atom, so you can paste it in another animation; does not allow copy-pasting across atoms.
- `Paste current pose`: Pastes the pose currently in the clipboard, but does not apply it immediately.
- `Apply pose on transition`: Whether the pose should be applied when this Timeline animation is played. If on, this overrides blending (sets blending to zero).

# Advanced

## Weight

Specifies how strongly will this animation affect their targets. A 0.5 weight means Timeline will move the controller or float params 50% of the way every update.

## Audio link

Drives time from the audio clip. Takes precedence over time mode and speed. If the audio clip is not playing, the animation will not play either.

## Ensure Quaternion Continuity

Quaternions represent an "application of a rotation", not a "value of rotation", which is a good thing usually but can give surprising results when animating. This is usually on. The only case when this should be off is if you have an "insolvable quaternion alignment issue" and the animation actually looks okay without it.

Because of the unpredictable nature of sequencing, it is still possible during blending that quaternion continuity will not be respected, resulting in small anomalies at the end of the blending.

## Linked Animation Pattern

The linked animation pattern will stop/play/scrub along with this animation. This can be used to trigger things like audio clips. Now that triggers are supported, this has not much use except or legacy support purposes.