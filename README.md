# 🌌 Particle Morph System

An **interactive particle-based shape morphing simulator** built with **Three.js**, **HTML**, and **MediaPipe**. This project visualizes thousands of particles dynamically morphing into different shapes and responding to **real-time hand gestures** captured via your webcam.

> ✨ Designed to blend creative coding, computer graphics, and human–computer interaction.

---

## 🚀 Features

* 🔮 **Particle Morphing Engine**
  Smoothly transitions thousands of particles between complex shapes.

* ✋ **Hand Gesture Interaction (MediaPipe)**
  Control particles in real time using your hand:

  * Move hand → attract / rotate particles
  * Pinch (index + thumb) → switch shapes
  * Fist → scatter particles

* 🧩 **Multiple Preset Shapes**
  Includes:

  * Galaxy
  * Star
  * Butterfly
  * Rocket
  * Airplane
  * House
  * Game Pad
  * Sphere
  * Cube
  * Flower / Fireworks (procedural)

* 🎨 **High-Performance Rendering**
  Built on **Three.js** with GPU-accelerated rendering for smooth animations.

* 🖥️ **Minimal UI**
  Clean control panel to switch shapes instantly.

---

## 🛠️ Tech Stack

* **Three.js** – 3D rendering & particle system
* **HTML5 / CSS3** – UI & layout
* **JavaScript (ES6+)** – Core logic
* **MediaPipe Hands** – Real-time hand tracking
* **WebGL** – High-performance graphics

---

## 📸 Demo Screenshots

### 🔵 Fireworks / Galaxy Particle Mode

![Fireworks Galaxy](./assets/Screenshot_2026-01-13_020102.png)

### ✈️ Airplane Morph Shape

![Airplane Morph](./assets/Screenshot_2026-01-13_020142.png)

### 🌸 Flower Particle Structure

![Flower Morph](./assets/Screenshot_2026-01-13_020046.png)

> 📁 Place these images inside an `assets/` folder in your repository.

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/particle-morph-system.git
cd particle-morph-system
```

### 2️⃣ Run a Local Server

> MediaPipe requires HTTPS or localhost.

Using VS Code Live Server **(recommended)**:

* Open folder in VS Code
* Right-click `index.html` → **Open with Live Server**

OR using Python:

```bash
python -m http.server
```

Then open:

```
http://localhost:8000
```

---

## 🖐️ Gesture Controls

| Gesture               | Action                     |
| --------------------- | -------------------------- |
| Open Hand             | Attract / rotate particles |
| Pinch (Index + Thumb) | Switch shape               |
| Fist                  | Scatter particles          |

---

## 📂 Project Structure

```text
├── index.html
├── styles.css
├── main.js
├── particles/
│   ├── shapes.js
│   ├── morphEngine.js
│   └── particleSystem.js
├── mediapipe/
│   └── handTracking.js
├── assets/
│   ├── Screenshot_2026-01-13_020102.png
│   ├── Screenshot_2026-01-13_020142.png
│   └── Screenshot_2026-01-13_020046.png
└── README.md
```

---

## 🌱 Future Enhancements

* 🔊 Audio-reactive particles
* 🧠 AI-generated shapes
* 🕶️ WebXR / VR support
* 🎥 Screen recording mode
* 🎛️ Particle parameter controls (GUI)

---

## 🤝 Contributing

Contributions are welcome!

* Fork the repo
* Create a new branch
* Submit a pull request

---

## 📜 License

This project is licensed under the **MIT License**.

---

## ⭐ Acknowledgements

* **Three.js** community
* **MediaPipe Hands** by Google
* Creative coding & generative art inspirations

---

### If you like this project, don’t forget to ⭐ the repository!
