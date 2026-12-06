# Vision Canvas

Vision Canvas is a holographic-style interface demo with a React web app, an iOS SwiftUI prototype, and a Python terminal prototype. It draws floating panels on a normal screen; it does not create physical holograms.

## Web demo

Requires a recent Node.js release. Run:

```bash
npm ci
npm run dev
```

Open the URL shown by Vite. A camera is needed for hand tracking, and browser support for speech recognition varies. The hand setup demonstrates detection; it does not authenticate people or restrict access. The Assistant uses local keyword responses, and Music generates a sample tone rather than playing recorded tracks. Weather needs browser location permission and network access.

To make a production bundle, run `npm run build`. The build goes into `dist/`.

## Other prototypes

`VisionCanvasNative/` contains an iOS SwiftUI prototype; see its README. `vision_canvas_tui/` contains a Python terminal prototype; see its README. These variants are experimental and have incomplete features. The native project is not configured as a visionOS target.
