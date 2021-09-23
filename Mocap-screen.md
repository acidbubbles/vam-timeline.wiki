![Mocap screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-mocap.png)

Accessible from the [more screen](https://github.com/acidbubbles/vam-timeline/wiki/More-screen).

Imports a Virt-A-Mate recorded animation (e.g. scene animation, or motion capture) as a timeline animation. Because recorded animations are just a series of specific positions and rotations, there is no perfect way to translate this to curves.

# Import scene animation

## Resize animation to match import

Whether to import keyframes until the animation length has been reached or to resize the current animation so all recorded keyframes of the scene animation can be imported.

## Import scene animation (mocap)

Imports the scene animation for the selected targets (controllers only).

# Manage scene animation

## Clear & record selected

Starts recording the selected controls using VaM's scene animation, and import it when stopping.

## Clear atom's scene animation

Will delete the scene animation, useful for cleanup after import to reduce the scene size.