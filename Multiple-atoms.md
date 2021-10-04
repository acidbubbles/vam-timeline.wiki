When playing an animation, any atoms sharing the same animation name will play and stop in sync. For example, if atom 1 has animations "Anim A" and "Anim B", and atom 2 has animations "Anim B and Anim C", then playing "Anim B" on any of the atoms will play, scrub and stop on both atoms.

If an animation with an animation set is played, other atoms will also switch to that [animation set](https://github.com/acidbubbles/vam-timeline/wiki/Layers%2C-groups-and-animation-sets#animation-sets) if available.

To make it easier to create animations in all atoms at once, you can let Timeline create it for you in the [manage animations screen](https://github.com/acidbubbles/vam-timeline/wiki/Manage-animations-screen).

Sequences will _not_ automatically have all atoms change. If you want to control all sequences in a single atom, you can configure an atom as the `master` in the [sequence screen](https://github.com/acidbubbles/vam-timeline/wiki/Sequence-screen#master-atom-controls-others).

If you have trouble following what's happening on your scene because it's too complex, you may want to try [logging](https://github.com/acidbubbles/vam-timeline/wiki/Logging-screen).

Note that you can disable this behavior in the [options screen](https://github.com/acidbubbles/vam-timeline/wiki/Options-screen#sync-with-other-atoms) if you prefer.