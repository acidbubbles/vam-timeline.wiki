![Add segment screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-animations-add-segment.png)

This screen allows you to create a new segment.

Accessible from the [add animations screen](https://github.com/acidbubbles/vam-timeline/wiki/Add-animations-screen).

# Create segment

## New animation name

The name of the default animation to create on the new segment.

## New layer name

The name of the layer to create on the new segment.

## New segment name

The name of the segment to create.

## Add at position

Where to create the segment animations, relative to other segments.

## Options

- `Create in other atoms`: Whether to create the animation on other atoms. Note that some options, keyframes and position will not be synchronized.
- `Stay in this screen`: Will not exit the create animation screen, allowing you to create multiple animations quickly.

## Create new segment

Will create the segment, layer and animation using the previous options.

# Advanced

## Create copy of segment

Will copy all animations and layers of the current segment into the new segment.

## Convert anim to segment

Will create a new segment containing the current animation.

## Create transition segment

Will create a new segment containing all targets of all layers of the current segment. Typically used to make transitions.

# More

## Create shared segment

If you need to have animations that can run independently of the currently playing segment, you can use [shared segments](https://github.com/acidbubbles/vam-timeline/wiki/Add-shared-segment-screen).