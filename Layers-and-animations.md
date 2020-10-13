You can create more than one animation per atom. Each animation will have it's own name and length, for example, "Walking" and "Running". An animation can control a specific list of controllers (e.g. hands, head) and params (e.g. morph, light intensity). Things that are animated are called "targets".

All animations within a layer must have the same targets. If you want to have animations control different targets, you must use different layers. A layer cannot share the same targets as another layer.

Here is an example of typical use of layers:

- The main layer containing full-body animations such as dancing, walking, etc. There is usually a "main layer" like this, and often this will be the only layer.
- A breathing layer containing a "slow breathing" and "rapid breathing" animation, which controls chest rotation, sternum size, and open mouth.

When you play an animation, if a "play next" animation is set up in the [sequence screen](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen), it will automatically switch to that animation after the configured time. This can be used to create a series of animated poses or create randomization within a few similar loops.

You can also create animation groups for randomization by naming them with a prefix, like `Idle/1` and `Idle/2` for example. You'll then be able to randomize animations within that group by choosing `Idle/*` in the "play next" field.

While the animation is playing, switching to another will trigger blending. The blend duration configured in the [sequence screen](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen) will define for how long will the blending last.