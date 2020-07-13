![Edit screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-edit.png)

This configures the animation.

# Playback

## Speed (Global)

The speed of all animations. This is cumulative with local speed and Virt-A-Mate's time scale.

## Speed (Local)

The speed of the current animation. This is cumulative with global speed and Virt-A-Mate's time scale.

## Weight

Specifies how strongly will this animation affect their targets. A 0.5 weight means Timeline will move the controller or float params 50% of the way every update.

# Name

## Layer Name

The name of this animation's layer. This will rename the layer for all animations sharing that layer.

## Animation Name

The name of the animation. If your animation name containers a `/`, for example `Idle/Standing`, sequencing will be able to randomize animations.

# Options

## Loop

Whether the animation should loop. When looping, the last keyframe becomes non-editable, since it will automatically be the same as the first frame.

## Ensure Quaternion Continuity

Quaternions represent an "application of a rotation", not a "value of rotation", which is a good thing usually but can give surprising results when animating. This is usually on. The only case when this should be off is if you have an "insolvable quaternion alignement issue" and the animation actually looks okay without it.

## Auto Play On Load

When loading the scene, if enabled, the animation will start playing immediately. This also affects which animation within a layer will be played what "Seq" (play all) is invoked.

# Length

## Animation Length

This allows resizing the current animation:

- `Crop/Extend End`: Adds a keyframe; if resizing smaller than the animation length, will delete keyframes. If you only have two keyframes, it will move the last one.
- `Crop/Extend Begin`: Adds a keyframe at the beginning and offsets everything else; if resizing smaller than the animation length, will delete keyframes. If you only have two keyframes, it will move the last one.
- `Crop/Extend At Time`: Moves frames before and after the current time, effectively spacing keyframes around the current time.
- `Stretch`: Extends all keyframe duration, effectively changing the speed of the animation.
- `Loop`: Adds keyframes by repeating the first ones, looping the animation.

Select a new length (in seconds), and press Apply to make the change.

# Sequencing

## Next Animation

After the current animation is complete, which animation in the current to play next. If animations contain the character `/`, you'll be able to select random animations within groups starting with the same prefix.

## Next Blend After Seconds

After how much time should the `Next Animation` play. For looping animations this can be any value, for non-looping animations this cannot be changed and will automatically be the animation length minus the blend duration.

## Blend Duration

How much time should this animation take to blend to another. This is the out blending, not the in blending.

## Transition

Sometimes you may want to create non looping animations to transition between two loops. This usually requires keeping the first frame synchronized with the last frame of the previous animation, and the last frame synchronized with the first frame of the next animation. When this option is enabled, these frames will always be synchronized automatically, so you only have to create the intermediate keyframes. This option is usually enabled automatically using the [add animations/layers screen](https://github.com/acidbubbles/vam-timeline/wiki/Add-animations-screen).

# Links

## Linked Animation Pattern

The linked animation pattern will stop/play/scrub along with this animation. This can be used to trigger things like audio clips. Now that triggers are supported, this has not much use except or legacy support purposes.