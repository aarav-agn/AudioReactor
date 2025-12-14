-----

# 🎵 Sonic Bloom: 3D Audio Visualizer

A high-performance, interactive 3D particle engine that visualizes audio frequencies in real-time. Built with **Three.js** and **Post-Processing (Bloom)**, it transforms microphone input into stunning, neon-glowing mathematical formations.

-----

## ✨ Key Features

  * **Audio Intelligence:** Uses exponential sensitivity math to separate deep Bass (Kick drums) from Treble (Vocals/Snares), creating distinct visual reactions for different instruments.
  * **Neon Aesthetics:** Integrated **UnrealBloomPass** for a cinematic, glowing "cyberpunk" look.
  * **Shape Morphing:** Seamlessly transitions between complex geometries:
      * 🧬 **DNA Helix:** Twists and spins based on bass intensity.
      * 🌊 **Audio Wave:** A classic sine-wave plane that ripples with the music.
      * 🪐 **Saturn:** A planet with a ring system that tilts and rotates.
      * ❤️ **Heart:** A parametric 3D heart shape.
      * 🧊 **Cube:** A scattered volumetric cube.
  * **Interactive Physics:**
      * **Mouse Repulsion:** Move your cursor to push particles away like a force field.
      * **Beat Pulse:** The entire system expands and "pops" on heavy bass drops.
  * **🤖 Auto-DJ Mode:** An intelligent "Auto-Pilot" that detects beat drops and automatically switches shapes to keep the visualizer fresh.

-----

## 🚀 Installation & Setup

**Important:** Browsers block microphone access on local files (`file://`). You **must** run this project through a local server.

### Option A: VS Code (Recommended)

1.  Install the **[Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)** extension.
2.  Right-click `index.html` and select **"Open with Live Server"**.
3.  Allow Microphone access when prompted.

### Option B: Python

Open your terminal in the project folder and run:

```bash
# Python 3
python -m http.server
```

Then open `http://localhost:8000` in your browser.

### Option C: Node.js

```bash
npx serve
```

-----

## 🎮 Controls

| Interaction | Action |
| :--- | :--- |
| **Click Overlay** | Starts the Audio Context & Microphone. |
| **Mouse Hover** | Pushes particles away (Force Field effect). |
| **UI Buttons** | Manually switch between shapes (Sphere, DNA, etc.). |
| **Auto-DJ** | Toggles automatic shape switching on beat drops. |
| **Scroll** | Zoom in/out. |
| **Left Click + Drag** | Rotate the camera view. |

-----

## 🛠️ Configuration

You can tweak the visualizer's performance and look by editing the constants at the top of the `<script>` tag in `index.html`:

```javascript
// Performance vs Visuals
const PARTICLE_COUNT = 22000; // Lower to 10000 if lagging
const PARTICLE_SIZE = 0.12;   // Size of individual dots

// Animation Physics
const MORPH_SPEED = 0.08;     // How snappy the shape transition is
```

## 🧠 How It Works

1.  **Audio Analysis:** The `Web Audio API` captures the microphone stream and performs a Fast Fourier Transform (FFT).
2.  **Frequency Binning:**
      * **Bass:** We calculate the average of the lowest 10 frequency bins and apply an exponential curve (`Math.pow(bass, 3)`). This ensures only "hard" hits trigger the expansion effect.
      * **Treble:** We monitor higher frequencies to drive the color shimmering and jitter.
3.  **Rendering:**
      * Particles are stored in a `BufferGeometry` for GPU acceleration.
      * On every frame, we calculate a `targetPosition` for every particle based on the active shape (e.g., DNA formula).
      * We `Linear Interpolate` (Lerp) the particle current position to the target, adding audio-driven offsets (noise/expansion) in real-time.

## 🤝 Contributing

Pull requests are welcome\! Ideas for contributions:

  * Add support for uploading MP3 files (Drag & Drop).
  * Add more mathematical shapes (Torus, Spiral, etc.).
  * Add a color-picker UI to change the gradient theme.

## 📄 License

This project is open-source and available under the MIT License.