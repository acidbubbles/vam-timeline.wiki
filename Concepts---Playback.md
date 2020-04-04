{StorableNames.Scrubber}: Displays and controls the animation time. It will snap to the value defined in the {AtomAnimationSettingsUI.ScreenName} screen, by default

{StorableNames.Play}: Starts the animation from zero.

{StorableNames.Stop}: When playing, pauses the animation at the current time. When stopped, resets the time to zero.

{StorableNames.FilterAnimationTarget}: Filters which frames are affected by {StorableNames.PreviousFrame}, {StorableNames.NextFrame}, {StorableNames.ChangeCurve}, Cut/Delete, Copy and the Display text.

{StorableNames.PreviousFrame} / {StorableNames.NextFrame}: Navigates between all frames or the frames of the filtered animation target.

Note that if you have setup the VamTimeline.Controller, all linked atoms will play, stop and scrub together, even when within a single atom's playback controls.