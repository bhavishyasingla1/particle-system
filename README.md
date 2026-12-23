# 3D Particle System

**Move 3,000 glowing particles with your bare hands.** Your webcam tracks your hands and the particles react in 3D. No mouse, no controller.

**[Try it live](https://bhavishyasingla1.github.io/particle-system/)** (needs a webcam)

![A cloud of blue particles with the webcam view in the corner](docs/screenshots/particles.jpg)

## Controls

| Do this | What happens |
|---|---|
| Move one hand through the cloud | Particles scatter around your hand |
| Open palm | Pushes particles away |
| Closed fist | Pulls particles in |
| Move your hand fast | Drags a trail of particles behind it |
| Two hands, closer or further apart | Shrinks or grows the whole cloud |

## Run it on your computer

Browsers only allow the camera on `https` or `localhost`, so start a small local server instead of double-clicking the file:

```bash
git clone https://github.com/bhavishyasingla1/particle-system.git
cd particle-system
python3 -m http.server 8000
```

Open `http://localhost:8000` and allow the camera.

## How it works

- **[Three.js](https://threejs.org/)** draws the 3,000 particles in 3D.
- **[MediaPipe Hands](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker)** finds the points of your hand in the camera picture.
- [`main.js`](main.js) turns hand position, speed and openness into forces on each particle.
- Colour and size change with speed, so fast movement looks brighter.

## Privacy

The camera is only used inside your browser. No video is uploaded or saved.

---

Made by [Bhavishya Singla](https://bhavishyasingla.com). I build things with AI and show you how. [GitHub](https://github.com/bhavishyasingla1) · [LinkedIn](https://www.linkedin.com/in/bhavishyasingla1/)
