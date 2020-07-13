Targets are things you can animate.

## Free controllers

Controllers are the green/red boxes you move around, which control position and rotation of atoms (such as a hand, or the position of a chair). You can turn rotation or position off, which will stop their animation.

If you define a parent, but still keep the controllers on, Timeline make their animation relative to it. For example, if the right hand moves in a circular fashion around an object and is parented to it, moving that object will keep the hand animation around it.

Controllers actually animate position vectors (x, y and z) as well as quaternions (a representation of rotation). You'll only see the position vectors in the curves viewer.

## Morphs

Morphs are animated using the "float param" target. They will appear under the storable "geometry" if the _animatable_ checkbox is checked.

## Float params

Float params are numeric values. They will show up as a single line in the curve viewer. Examples of such params as light intensity, skin specular, scale, morph values, hair length, etc. 

## Triggers

Triggers are a way to change the value of any storable in Virt-A-Mate. That includes booleans (on/off, e.g. collisions enabled), floats (see Float Params), actions (such as playing an audio clip), strings (such as which asset to load in an asset bundle) and colors (such as skin color).

Triggers will have a start event, a transition and an end event. Start events will run whenever the animation enters the keyframe, and it will end whenever the next keyframe is reached. For looping animations that have a single trigger, the end event will only be called when switching to another animation.

If you'd like two have a trigger end at the middle _and_ other triggers in between, you can create multiple trigger tracks.