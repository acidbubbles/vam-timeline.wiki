![VamTimeline Controller Plugin](https://raw.githubusercontent.com/acidbubbles/vam-timeline/master/screenshots/advanced.png)

## Playback Controls

See [Playback](https://github.com/acidbubbles/vam-timeline/wiki/Playback)

## Sharing animations between atoms

You can use the Export function to use the animation on another atom. The receiving atom must already have the timeline plugin, and be of the same type. This will overwrite all animations.

Note that unless you have animated the `control` controller, the receiving atom will keep it's position, and the animation will be relative to it.

## Publishing without the plugin

You can bake the animation into the scene. Note that if you already have recorded elements, baking will not make the original animation longer. Also, only controllers will be baked, morphs are not yet supported.