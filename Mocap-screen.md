![Mocap screen](https://acidbubbles.github.io/vam-timeline/screenshots/timeline-mocap.png)

## Import Recorded Animation

This imports a Virt-A-Mate recorded animation (e.g. motion capture) as a timeline animation. Because recorded animations are just a series of specific position, there is no perfect way to translate this to curves.

- `Keyframe Reduction`: Inspired from the paper [Keyframe Reduction Techniques for Motion Capture Data by Onder et al.](https://www.researchgate.net/publication/4343370_Keyframe_Reduction_Techniques_for_Motion_Capture_Data), this tries to break down the largest delta between the curve and the actual position. This will result in only the most useful keyframes being created.
- `N fps`: Simply creates a keyframe every N seconds, e.g. `10 fps` means a frame every 0.1 second.