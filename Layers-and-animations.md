Each atom has a list of animations, which can be of any length, contain any animated targets (such as the position of a hand, a smile morph, the strength of a light, etc.).

Layers are simply a group of animations that share the same targets. Animations in the same layer can blend from one to another, but only one animation within a layer can be playing at any given time.

Example of layers and animations:

- A breathing layer containing a "slow breathing" and "rapid breathing" animation, which control chest rotation, sternum size and open mouth.
- A main layer could contain sequenced animations such as dancing, walking, etc. There is usually a "main layer", and often this will be the only layer.

When you play an animation, if a 'Next Animation' is setup in the [sequence screen](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen), it will automatically switch to that animation after the configured time.

You can also create animation groups for randomization by naming them with a prefix, like `Idle/1` for example. You'll then be able to randomize animations within that group by choosing `Idle/*` in the Next Animation field.

When the animation is playing, switching animations will blend. The Blend Duration configured in the [sequence screen](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen) will define for how long will the blending last.