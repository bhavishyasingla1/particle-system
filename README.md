# Interactive 3D Particle System

A real-time, interactive 3D particle simulation controlled by hand gestures. This project combines **Three.js** for high-performance 3D rendering with **MediaPipe Hands** for computer vision-based hand tracking.

## 🌟 Features

*   **3D Particle Engine**: Renders 3,000+ interactive particles with organic, "breathing" idle animations.
*   **Hand Tracking**: Uses your webcam to track hand positions and landmarks in real-time.
*   **Physics-Based Interactions**:
    *   **Repulsion/Attraction**: Open your hand to repel particles; close it to attract them.
    *   **Wake/Drag**: Move your hand quickly to create a wake effect, dragging particles along with your movement.
    *   **Expansion**: Use two hands to expand or contract the entire particle sphere (like zooming in/out).
*   **Dynamic Visuals**: Particle colors and sizes shift dynamically based on interaction states (speed, hand openness).

## 🛠️ Technologies Used

*   **[Three.js](https://threejs.org/)**: 3D library for WebGL rendering.
*   **[MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)**: Machine learning solution for high-fidelity hand and finger tracking.
*   **HTML5/CSS3**: Structure and styling for the overlay UI.
*   **Vanilla JavaScript**: Core application logic.

## 🚀 Getting Started

### Prerequisites

*   A modern web browser (Chrome, Firefox, Edge, Safari) that supports WebGL and camera access.
*   A webcam.

### Installation & Usage

1.  **Clone or Download** the repository to your local machine.
2.  **Serve the files**: Due to browser security restrictions on camera access and module loading, you **cannot** simply open `index.html` directly from your file system (`file://`). You must serve it via a local web server.

    **Using Python (easiest):**
    ```bash
    # Run this command in the project directory
    python3 -m http.server
    ```
    Then open `http://localhost:8000` in your browser.

    **Using VS Code Live Server:**
    *   Install the "Live Server" extension.
    *   Right-click `index.html` and select "Open with Live Server".

3.  **Allow Camera Access**: When prompted by the browser, allow access to your webcam.

## ✋ Controls & Gestures

| Gesture | Action | Description |
| :--- | :--- | :--- |
| **One Hand Move** | **Interact** | Move your hand through the cloud to disrupt particles. They react to your hand's position and velocity. |
| **Open Palm** | **Repel** | Keep your fingers open (flat palm) to push particles away (Force Field effect). |
| **Closed Fist** | **Attract** | Close your fingers (make a fist) to pull particles towards your hand (Gravity Well effect). |
| **Two Hands** | **Resize** | Move two hands apart to **expand** the particle sphere. Move them together to **contract** it. |
| **Hand Open/Close** | **Color** | The openness of your hand also dynamically shifts the hue of the particles. |

## ⚙️ Customization

You can tweak the simulation parameters in `main.js`:

*   **`PARTICLE_COUNT`**: Adjust the number of particles (default: 3000).
*   **`interactionRadius`**: Change how far the hand influence reaches (default: 500).
*   **`power`**: Adjust the strength of the attraction/repulsion force (default: 15).
*   **`spring`**: Control how quickly particles return to their original idle positions (stiffness).

## 📝 License

This project is open-source and available for personal and educational use.
