![Sequence Screen](https://raw.githubusercontent.com/acidbubbles/vam-timeline/master/screenshots/timeline-sequence-animations.png)

This configures how animations change from one to the other.

## Playback Controls

See [Playback](https://github.com/acidbubbles/vam-timeline/wiki/Playback)

## Next Animation

After the current animation is complete, which animation to play next.

## Next Blend After Seconds

After how much time should the `Next Animation` play. For looping animations this can be any value, for non-looping animations this cannot be changed and will automatically be the animation length minus the blend duration.

## Loop

Whether the animation should loop. When looping, the last keyframe becomes non-editable, since it will automatically be the same as the first frame.

## Transition (Sync First/Last Frames)

Sometimes you may want to create non looping animations to transition between two loops. This usually requires keeping the first frame synchronized with the last frame of the previous animation, and the last frame synchronized with the first frame of the next animation. When this option is enabled, these frames will always be synchronized automatically, so you only have to create the intermediate keyframes. 
