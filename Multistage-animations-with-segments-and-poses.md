This guides explains how to create animations that have multiple stages. I find this is a good technique when you need separate animations, each with their own pose. This guide will suggest best practices, but feel free to adapt to your own needs and preferences.

The result will be similar to scenes like [Succubus' Pet](https://hub.virtamate.com/resources/succubus-pet-female-pov-futa-facial-peeing.19478/) or [The Boss](https://hub.virtamate.com/resources/the-boss-female-pov-futa.9911/).

# What you'll need

- [Timeline 6](https://hub.virtamate.com/resources/timeline.94/)
- [VAMOverlays](https://hub.virtamate.com/resources/vamoverlays.2438/) (for transitions and subtitles)
- [Embody](https://hub.virtamate.com/resources/embody.6513/) (for possession)
- [Keybindings](https://hub.virtamate.com/resources/keybindings.4400/) is recommended to quickly navigate Timeline and toggle Embody on and off quickly.

# Planning

First of all, it's always good to have a vague idea of what you're trying to do. The more you tweak and increase the complexity of your scene, the harder it will be to make big changes. For example, here's our plan for this guide's scene:

1. We'll have a male (Tom) and a female (Sarah) who are meeting up. The male waves at Sarah and says "Sarah? Is that you?". Sarah is looking away.
2. Sarah is now facing Tom, and responds with "Tom! What a nice surprise!"
3. Sarah puts her hand on Tom's chest and says "You know I had quite a crush on you?"

We'll keep animations to a minimum, enough to show the features and make the scene feel more alive, but we won't make animations for transitions, they will fade to black.

# Basic setup

We'll add what we need to get started.

1. Add two person atoms and name them Tom and Sarah. For the basics, refer to [VaM's wiki](https://hub.virtamate.com/wiki/person_atom_basics/). Take care of moving the first one away before creating the second, so they don't collide.
2. We'll add VAMOverlays right away; add an Empty atom, rename it to Overlays. Load VAMOverlay's asset, select it in the asset drop down. Now add the VAMOverlays plugin. We're good to go!
3. Add Timeline to both Tom and Sarah's Plugin tab.
4. In the Edit tab for both atoms, change the segment name to Intro.
5. We'll make Tom the "master". What that means is that when Tom animation changes, it will also change Sarah's. This is much simpler than trying to keep transitions in sync, especially if we use randomization. Go to Tom's Timeline UI, in the Sequence tab, and toggle Master on.
6. Also in Tom's Timeline, at the bottom of the Sequence tab, you'll find the VAMOverlays section. Select Overlays in the drop down, and toggle "Fade on transition". This will automatically trigger fade out and fade it with the correct timing.
7. We will also add Embody. Go to Tom's Plugins tab, and add Embody. In the Presets, select Passenger. This will force the point of view to Tom's during the animation.
8. Finally, add a UIButton atom to start the scene. There should be two triggers. First, on atom Tom, storable plugin#0_VamTimeline.AtomPlugin, Play Segment Intro. Second, still on atom Tom, storable plugin#1_Embody, Active, on.

You can also optionally add a CustomUnityAsset for the environment, add a floor, adjust lights, etc; but for this guide, we will only focus on the animation structure.

Now if you click on the button, you'll see through Tom's eyes (in VR too) and the animation will play, even though nothing moves. You can stop the animation by going to Tom's Timeline UI and pressing Stop twice; the first Stop will stop progression, the second stop will reset the animation.

# Building the first segments

To begin, we will create a draft of how the animation will play out. This will help us try out timing, get a feel for the different poses and how they feel. From there we'll be able to animate them separately.

You can now position Tom and Sarah the way you want them; Tom facing Sarah, and Sarah looking away. Once you're happy with the pose, you can save it to Timeline. Go to both atom's Timeline UI, in the Pose tab, and select Save pose.

Let's add a second segment right away. Go to Tom's Timeline UI, and select the "+" next to Animations on the top left. Select Create segment, and toggle on the Copy settings option; this will carry things over to the new animations. Name the segment Surprise, and click Create. Do the same on Sarah's Timeline. Move them into the desired pose, facing each other, and in both atom's Pose tab, click on Save pose.

If you switch from one segment to another, you should see both atoms moving into position right away. Both segments should have one animation called Main.

We now need to transition from the first to the second segment. Select Tom, select the Intro segment, and go to the Sequence tab. In the Play next field, select Segment: Surprise, and in the Play next in slider, enter 5. This means that after playing the Intro animation for 5 seconds, the Surprise segment will play.

You can try it now, click on your UIButton!

Now's a good time to save your work. Remember, VaM has no undo, so don't lose an hour of work, save often!

Because we use VAMOverlays, we also get subtitles, which is pretty cool. Let's add them now; on Tom's Timeline, click on the "+" next to Targets, and click on "Add triggers track". Now go to the Targets tab, click on the small "v" at the right of "Triggers 1", and rename the triggers track "Subtitles". Now click on "Create trigger", and add Overlays / plugin#0_VAMOverlays / Set and show subtitles / "Sarah? Is that you?".

Copy that keyframe, move to the Surprise segment, and paste. Now you can click Edit triggers and just change the text to "Tom! What a nice surprise!"

With what you learned, try adding the third segment "Crush". Remember to add the segment on both atoms, configure the sequence on the Surprise segment, and paste the triggers track.