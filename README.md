# Set Tracker

A one-page web app for analyzing a volleyball set from video. It runs entirely in the browser (plain HTML, CSS and JavaScript, no build step, no server).

**Live app:** https://mattryanstl-ops.github.io/setter-tracker/

## What it does

- **Live camera** with a rolling in-memory buffer (30 s to 3 min). Nothing is saved to the device. **Review last set** opens the buffered clip.
- **Continuous live tracking**: with the live camera on and the antennas tapped, the app follows moving balls on every frame and spots each set by itself: the ball coming down into the setter's hands (even if they hide it completely), turning upward, and flying to the target. Each set's results and red line appear right away and are added to **Sets this session** (tap a row to see it again; **Copy all** pastes into Notes or a spreadsheet). Turn it off in Setup with "Track sets automatically while the live camera is on".
- **Load video** opens any clip from the phone.
- **Calibration** from the two antennas (9 m / 29.53 ft apart, 0.8 m above the net).
- **Finds the ball by itself**: after **Review last set** (or after tapping the antennas on a loaded video), the app plays the clip, spots the tossed ball as it comes into view, follows it down into the setter's hands, through the hands and along the set, then shows the results. No ball taps needed. It picks the set by its shape (a long arc along the net that falls with gravity) and the toss as the path that ends where the set begins. **Find the ball** runs it again from the current frame, and "The toss comes from" says which side of the picture the toss enters (right by default).
- **Ball center**: the app finds the center of the ball from its round outline (shown as a circle with cross lines), so taps don't have to be exact. It works when the hands hide part of the ball, using the ball's size from the clear frames.
- **Marking by hand** (if needed): tap the ball frame by frame, or tap a few and use **Auto-track**. Auto-track first finds the ball's center on every frame skipped between your taps, then follows the ball forward.
- **Timer start** is the moment the ball's center changes from moving down to moving up in the setter's hands, measured to a fraction of a frame.
- **Red line**: a red line follows the ball from the setter's hands to where it went (dashed where it runs past the last tracked point to the target). It stays on screen, including back on the live camera, until the next set is found. The **Red line: on/off** button under the video shows or hides it.
- **Outputs**: time from release to the target (default 3 ft inside the antenna), ball height at the target in ± inches against a nominal height (default 8′ 6″), plus angles, speeds, peak height, release height and a gravity check.

No videos, results or personal data leave the phone. Settings are kept in the browser's `localStorage`.

## How to use

1. On the iPhone, open the link in **Safari**. Tap Share → **Add to Home Screen** to get an app icon.
2. Put the phone on a tripod, turned sideways, 25–40 ft back from the net and about level with it, with both antennas in view.
3. Tap **Live camera** and allow camera access.
4. Tap where the left antenna meets the top of the net, then the right one. Check that the red-and-white ticks end at the antenna tips.
5. With automatic tracking on, just run sets: each one shows up by itself in the results and in **Sets this session**. To check one more closely, have the tosser stand just to the right of the camera and tap **Review last set** after the set. The app finds the tossed ball and follows it through the set by itself; this takes about as long as the last 12 seconds of video plus a few seconds.
   - If it misses: scrub to just before the toss and tap **Find the ball**, or choose **Ball**, tap the ball through the setter's hands (the green circle shows the center the app found), then tap **Auto-track**.
6. Read the **Release → target** time and the **Height vs 8′ 6″** in inches. Change the target distance, side and nominal height under "Target and height".

## Known limits

- Distances and heights assume the ball travels close to the net's plane. A set 3 ft off the net, filmed from 30 ft, reads about 10% too big.
- Safari's camera usually gives 30 or 60 fps; the curve fit makes that accurate enough for a set.
- Finding the ball looks for small round things that move. A second ball in the air at the same time, or a ball hidden behind players for long stretches, can confuse it. Step through the frames to check the points.
- Live tracking treats anything that changes against a still background as possible motion, so the phone must not move; a bump makes it start over. It was tested on a simulated camera feed with the ball hidden in the setter's hands and a player moving under the net (all sets found, timing within about 8 ms, height within half an inch), not yet in a real gym.
- Auto-track can lose the ball behind players or hands. Tap the ball and run Auto-track again from that frame.
- Tested on synthetic video (timing within about 6 ms, height within about half an inch), not yet on real gym footage.
