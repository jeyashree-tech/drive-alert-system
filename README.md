# RoadWatch Driver Monitor

A privacy-focused, browser-only prototype that uses a webcam and MediaPipe facial landmarks to alert on prolonged eye closure, yawning, and looking away.

## Run it

Webcams require a secure context. From this folder, start a local server and visit the displayed address:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a modern desktop browser and allow camera access. The included `vendor/` directory contains the vision model and runtime, so no internet connection is required.

## Notes

- All frame analysis occurs locally in the browser; this app does not upload or store video.
- The session log only remains in the current page session.
- This is a prototype safety aid, not a substitute for a driver remaining alert or for a certified automotive safety system.
# drive-alert-system
