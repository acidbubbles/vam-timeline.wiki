## Animations

Animations are the core of Timeline. They are fixed-length series of keyframes and curves for [targets](https://github.com/acidbubbles/vam-timeline/wiki/Targets) such as controls, triggers, morphs and storable float params.

Animation names are important; this drives [syncing](https://github.com/acidbubbles/vam-timeline/wiki/Syncing) across [layers](https://github.com/acidbubbles/vam-timeline/wiki/Layers) and [atoms](https://github.com/acidbubbles/vam-timeline/wiki/Multiple-atoms) and triggers will use the animation names to do [sequencing](https://github.com/acidbubbles/vam-timeline/wiki/Blending-and-Sequencing).

Animation targets are shared on all animations of a given [layer](https://github.com/acidbubbles/vam-timeline/wiki/Layers) within a [segment]([layers](https://github.com/acidbubbles/vam-timeline/wiki/Layers)).