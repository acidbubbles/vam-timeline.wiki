![Import/export screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-import-export.png)

Accessible from the [more screen](https://github.com/acidbubbles/vam-timeline/wiki/More-screen).

Allows importing and exporting animations to files.

## Import animation

When you import an animation, if you have an animation with a conflicting name, a new one will be created to avoid overwriting.

## Export animation

`Export to .json` allows creating a `.json` file that can be saved and re-loaded on another atom or scene. This can be used either for creating backup of animations, or re-using animations in other scenes.

- `Pose & all animations` will export the position and mode of all controllers except the root, as well as every animations. This is useful to load something that will work out of the box.
- `All animations` will export all animations, and only the controllers they target. This can be useful when you want to export animations that target a specific subset of controllers, and you don't want it to mess your poses.
- Exporting a single animation will also only export the controllers they target. Typical uses for this would be breathing animations, face animations, finger animations, etc.