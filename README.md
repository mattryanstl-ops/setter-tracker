# Set Tracker

A one-page web app for analyzing a volleyball set from video. It runs entirely in the browser (plain HTML, CSS and JavaScript, no build step, no server).

**Live app:** https://mattryanstl-ops.github.io/setter-tracker/

## What it does

- **Live camera** with a rolling in-memory buffer (30 s to 3 min). Nothing is saved to the device. **Review last set** opens the buffered clip.
- **Load video** opens any clip from the phone.
- **Calibration** from the two antennas (9 m / 29.53 ft apart, 0.8 m above the net).
- **Ball center**: the app finds the center of the ball from its round outline (shown as a circle with cross lines), so taps don't have to be exact. It works when the hands hide part of the ball, using the ball's size from the clear frames.
- **Ball points**: tap the ball frame by frame, or tap a few and use **Auto-track**. Auto-track first finds the ball's center on every frame skipped between your taps, then follows the ball forward.
- **Timer start** is the moment the ball's center changes from moving down to moving up in the setter's hands, measured to a fraction of a frame.
- **Outputs**: time from release to the target (default 3 ft inside the antenna), ball height at the target in ± inches against a nominal height (default 8′ 6″), plus angles, speeds, peak height, release height and a gravity check.

No videos, results or personal data leave the phone. Settings are kept in the browser's `localStorage`.

## How to use

1. On the iPhone, open the link in **Safari**. Tap Share → **Add to Home Screen** to get an app icon.
2. Put the phone on a tripod, turned sideways, 25–40 ft back from the net and about level with it, with both antennas in view.
3. Tap **Live camera** and allow camera access.
4. Tap where the left antenna meets the top of the net, then the right one. Check that the red-and-white ticks end at the antenna tips.
5. After a set, tap **Review last set**. Scrub to the ball coming down into the setter's hands, choose **Ball**, and tap the ball through the hands (the green circle shows the center the app found before you lift your finger). Once the ball is clear of the hands, tap **Auto-track**.
6. Read the **Release → target** time and the **Height vs 8′ 6″** in inches. Change the target distance, side and nominal height under "Target and height".

## Known limits

- Distances and heights assume the ball travels close to the net's plane. A set 3 ft off the net, filmed from 30 ft, reads about 10% too big.
- Safari's camera usually gives 30 or 60 fps; the curve fit makes that accurate enough for a set.
- Auto-track can lose the ball behind players or hands. Tap the ball and run Auto-track again from that frame.
