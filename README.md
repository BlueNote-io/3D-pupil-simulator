# 3D Pupil Simulator

An interactive 3D face and eye-gaze reference tool built with **Three.js** to help artists, animators, and illustrators visualize how pupil direction, eyeball rotation, and convergence behave in space.

## Features

- **Horizontal & Vertical Gaze (Yaw / Pitch):** Adjust left/right and up/down eye rotation to check how the iris and pupil move across the visible sclera.
- **Convergence (Near / Far):** Simulate inward eye rotation when focusing on a nearby object versus parallel gaze when looking into the distance.
- **Head Yaw:** Separate head rotation from eye movement to study natural gaze compensation.
- **Iris Color Picker & Presets:** Customize the iris color in real time using a color picker or quick swatches.
- **Camera Orbit & Zoom:** Drag to orbit around the head and scroll to zoom in or out, plus a **Centrar mirada** button to reset the view angles.

## How to Run Locally

Serve the files over HTTP rather than opening `index.html` directly, since browsers restrict JavaScript module imports from `file://` URLs.

1. Download or clone the repository.
2. From the repository directory, run:

   ```sh
   python3 -m http.server 8000
   ```
3. Open <http://localhost:8000> in a modern browser. Keep the server running while using the simulator.

No build step is required. The browser needs internet access to load Three.js from unpkg.

## Live Demo

After GitHub Pages is configured to use **GitHub Actions** and the changes are merged to `main`, the simulator will be available at:

<https://bluenote-io.github.io/3D-pupil-simulator/>
