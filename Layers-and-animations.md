Each Atom can have one or multiple animations. Each animation is completely independent.

When you play an animation, if a 'Next Animation' is setup in the [Animation Settings](https://github.com/acidbubbles/vam-timeline/wiki/Animation-Settings) screen, it will automatically switch to that animation after the configured time.

You can also create animation groups for randomization by naming them with a prefix, like `Idle/1` for example. You'll then be able to randomize animations within that group. 

When the animation is playing, switching animation will blend for the Blend Duration configured in [Animation Settings](https://github.com/acidbubbles/vam-timeline/wiki/Animation-Settings).

When the animation is not playing, the plugin controls will update accordingly.

Note that each animation specify it's own controllers and targets. When changing to an animation that doesn't animate a controller, it will stay at it's current position.

