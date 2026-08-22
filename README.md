# Hand Gesture Recognition – Gesture Particle Lab

An interactive, browser-based particle experience controlled with hand gestures. It combines **Three.js** for real-time 3D particles with **MediaPipe Gesture Recognizer** for webcam hand tracking.

No backend, API key, build step, or package installation is required.

## Features

- A cinematic field of 6,000 animated particles
- Six particle forms: Heart, Flower, Saturn, Fireworks, Galaxy, and Sphere
- Real-time webcam gesture recognition for up to two hands
- Gesture-driven expansion, compression, particle pull, shape changes, color changes, bursts, snap explosions, and zoom
- Keyboard controls, so the visual still works without a camera
- Helpful camera-permission and browser-compatibility errors

## Run locally

Do not open `index.html` directly with `file://`; browsers require a secure context for webcam access.

From the project folder, start a local server:

```powershell
python -m http.server 5500 --bind 127.0.0.1
```

Then visit [http://127.0.0.1:5500](http://127.0.0.1:5500) in Chrome or Edge. When prompted, allow camera access.

## Controls

| Input | Action |
| --- | --- |
| Open palm | Expand particles |
| Fist | Compress particles |
| Pinch | Pull nearby particles |
| Snap (thumb + middle-finger contact, then release) | Super explosion |
| Victory sign | Next shape |
| Pointing up | Previous shape |
| Thumb up | Change color |
| Thumb down | Burst |
| Two hands farther apart | Zoom in |
| Two hands closer together | Zoom out |
| Left / Right arrow | Previous / next shape |
| Space | Burst |
| C | Change color |
| S | Test the snap effect |

## Project structure

```text
.
├── index.html   # Page structure and controls
├── style.css    # Interface and visual styling
├── app.js       # Three.js particles and MediaPipe gesture tracking
└── README.md
```

## Technology

- [Three.js](https://threejs.org/) for rendering and particle animation
- [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/gesture_recognizer/web_js) for hand landmarks and gesture recognition
- Browser WebRTC (`getUserMedia`) for webcam access

The JavaScript imports Three.js and MediaPipe from CDNs, so an internet connection is needed when loading the page.

## Troubleshooting

- Use a current version of Chrome or Microsoft Edge.
- Confirm that you opened the app at `http://127.0.0.1:5500`, not from a local file.
- Allow camera access from the browser address bar.
- In Windows, verify camera permissions at **Settings > Privacy & security > Camera**.
- Close other applications that may already be using the webcam, then refresh the page with `Ctrl + Shift + R`.

## License

No license has been specified for this repository yet. Add a `LICENSE` file before distributing or reusing the project under specific terms.
