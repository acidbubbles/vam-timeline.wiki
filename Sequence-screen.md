![Lock screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-sequence.png)

This determines how the animations will sequence and blend.

# Options

## Master (atom controls others)

This is an atom-level setting (affects all animations). When selected, whatever sequences are playing on this atom will affect all other atoms sharing the same animation names. Note that this checkbox does not affect whether playing an animation also affects other atoms (this happens by default), it only affects animations launched through sequencing.

## Auto Play On Load

When loading the scene, if enabled, the animation will start playing immediately. This also affects which animation within a layer will be played what "Seq" (play all) is invoked.

# Sequencing

## Play next

After the current animation is complete, which animation in the current to play next. If animations contain the character `/`, you'll be able to select random animations within groups starting with the same prefix.

## Play next in (seconds)

After how much time should the `Next Animation` play. For looping animations this can be any value. For non-looping animations, this cannot be changed and will automatically be the animation length minus the blend duration.

You can change the value to 0 and the animation will loop forever.

## Prevent trigger interruptions

When checked, using the "Play ANIM" trigger will be ignored while this animation is playing. Useful for transition animations launched by collision triggers.

## Blend-in Duration

The time it will take when playing this animation to transition from the current one.

## Preserve loops

When playing an animation using a trigger or automatic sequencing, loops will only play when the previous loop has completed. That that when loop 1 reaches the keyframe 0, loop 2 will start, ensuring they will loop in sync.

## Randomize time range (seconds)

Adds between 0 and the specified time to the "Play next in" option. For example, if "Play next in" is set to 2 seconds, and you configure 4 seconds here, that means the animation will loop for a random duration between 2 seconds and 6 seconds. If the "Preserve loops" checkbox is ticked, it will randomize complete loops.

# Transition (auto keyframes)

Sometimes you may want to create non-looping animations to transition between two loops. This usually requires keeping the first frame synchronized with the last frame of the previous animation, and the last frame synchronized with the first frame of the next animation. When this option is enabled, these frames will always be synchronized automatically, so you only have to create the intermediate keyframes. This option is usually enabled automatically using the [add animations/layers screen](https://github.com/acidbubbles/vam-timeline/wiki/Add-animations-screen).

## Loop

See [Loop](https://github.com/acidbubbles/vam-timeline/wiki/Edit-screen#loop).

## Sync first frame with previous

The first keyframe will always be overridden by the first animation that has it's "Play next" set to this animation.

## Sync last frame with next

The last keyframe will always be overridden by the animation configured in "Play next".

# Links

## Linked Animation Pattern

The linked animation pattern will stop/play/scrub along with this animation. This can be used to trigger things like audio clips. Now that triggers are supported, this has not much use except or legacy support purposes.