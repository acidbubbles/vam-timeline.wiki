# Playing audio

To play audio, you can use built-in VaM triggers (using either an AudioSource atom, or the Person atom's HeadAudioSource).

## Audio sync and audio scrubbing

To keep audio in sync when scrubbing, you can use "live" triggers. Live triggers will run even when Timeline is not playing; also, when scrubbing a small clip of the audio will play so you can easily hear what the audio clip position will be. You can either [create audio triggers](https://github.com/acidbubbles/vam-timeline/wiki/Add-remove-targets-screen#add-audio-track) or toggle the live option in the [targets screen](https://github.com/acidbubbles/vam-timeline/wiki/Targets-screen#trigger-targets).

## Drive Timeline from audio

To make absolutely sure the audio will not be late, you can drive Timeline animations time from an audio clip. This means that if the audio clip is not playing, the animation will not play. This can be configured in the [edit screen](https://github.com/acidbubbles/vam-timeline/wiki/Edit-screen#audio-link).

## Avoiding early/late audio

Use real time in [options](https://github.com/acidbubbles/vam-timeline/wiki/Options-screen#time-mode) to make sure slow computers keep up with audio.