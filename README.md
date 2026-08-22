# Gesture Particle Lab — Fixed Build

This version keeps the original Three.js particle experience but fixes the fragile camera/MediaPipe setup.

## What was fixed

- Pinned `@mediapipe/tasks-vision` to `1.0.1` instead of using `@latest`.
- Uses the package's ESM entry point explicitly.
- Pins the MediaPipe WASM path to the same version as the JS package.
- Keeps the gesture model URL explicit.
- Adds clear camera/secure-context errors.
- Handles browser camera permission errors.
- Supports both `result.landmarks` and `result.handLandmarks`.
- Prevents the animation loop from dying when a MediaPipe frame throws.
- Stops the webcam cleanly when the page is closed.
- Keeps keyboard controls working even when the camera is off.
- Adds a visible keyboard hint.

## Run it correctly

Do **not** double-click `index.html`.

From this folder, run:

```powershell
python -m http.server 5500 --bind 127.0.0.1
```

Then open:

```text
http://127.0.0.1:5500
```

If Windows asks for camera permission, allow it.

## Controls

- `←` Previous shape
- `→` Next shape
- `Space` Burst
- `C` Change color
- Open palm → expand
- Fist → compress
- Pinch → pull particles
- Victory → next shape
- Pointing up → previous shape
- Thumb up → color
- Thumb down → burst
- 🫰 Snap (thumb + middle finger contact → release) → super explosion
- Two hands farther apart → zoom in
- Two hands closer together → zoom out

## If the camera still does not start

1. Use Chrome or Edge.
2. Open the project at `http://127.0.0.1:5500`.
3. Click the camera icon in the browser address bar and allow camera access.
4. In Windows, check **Settings → Privacy & security → Camera**.
5. Close other apps that may have exclusive control of the webcam.
6. Hard-refresh with `Ctrl + Shift + R`.

No API key is required. MediaPipe performs the gesture recognition in the browser.
