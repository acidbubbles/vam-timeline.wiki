## Animations

You can create more than one animation per atom. Each animation will have it's own name and length, for example, "Walking" and "Running". An animation can control a specific list of controllers (e.g. hands, head) and params (e.g. morph, light intensity). Things that are animated are called "targets".

## Blending

While the animation is playing, switching to another will trigger blending. The blend duration configured in the [sequence screen](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen) will define for how long will the blending last. It's kind of a "cross fade".

## Sequencing

You can setup an animation to run after another automatically. When you play an animation, if "play next" is set up in the [sequence screen](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen), it will automatically switch to that animation after the configured time. This can be used to create a series of animated poses or create randomization within a few similar loops.

## Randomized sequencing

You can play any clips by selecting `Randomize`; this will play any animation. Usually, however, you will want to randomized within a _group_.

## Animation groups

You can create a group by prefixing your animation name with `Prefix/`, for example, you could have `Walk/Normal`, `Walk/Slower` and `Walk/Trip`. This allows you to randomize in `Walk/*`, which can be useful to add variety to your animations.

## Layers

A layer allows you to define animations for a group of targets.

All animations within a layer must have the same targets. If you want to have animations that control different targets, you must use different layers. A layer cannot share the same targets as another layer.

Here is an example of typical use of layers:

- The main layer containing full-body animations such as dancing, walking, etc. There is usually a "main layer" like this, and often this will be the only layer.
- A breathing layer containing a "slow breathing" and "rapid breathing" animation, which controls chest rotation, sternum size, and open mouth.

## Same-name Animations

You can create animations on multiple layers and multiple atoms that share the same name; those animations will always play and scrub together.

## Animation sets

You can also setup an animation set in the [sequence screen](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen), this behaves similarly to same-name animations, except that you can have more than one animation of the same set in the same layer. Whenever one animation plays, all layers will switch to the first available animation of that set, if available.