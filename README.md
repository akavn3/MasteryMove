# MasteryMove 🏋️⚡

MasteryMove is a high-performance, real-time biomechanics training platform powered by **Coach Apex**—an elite digital biomechanics scientist. Integrating advanced, client-side computer vision with server-side multi-modal analysis, MasteryMove analyzes individual movement patterns to deliver instant corrective feedback and structured athletic appraisals.

<div align="center">
  <img src="./assets/screenshot-dashboard.png" alt="MasteryMove Dashboard Live Tracking" width="800" />
</div>

### <img src="https://cdn.simpleicons.org/youtube/FF0000" alt="YouTube" height="22" /> 🎥 Watch the Demo

<div align="center">
  <a href="https://www.youtube.com/watch?v=Qyx6KGWDEwY">
    <img src="https://img.youtube.com/vi/Qyx6KGWDEwY/maxresdefault.jpg" alt="MasteryMove Demo Video" width="800" />
  </a>
  <br/>
  <a href="https://www.youtube.com/watch?v=Qyx6KGWDEwY">
    <img src="https://img.shields.io/badge/Watch%20on-YouTube-FF0000?logo=youtube&logoColor=white&style=for-the-badge" alt="Watch on YouTube" />
  </a>
</div>

---

## ✨ Key Capabilities

- 🤖 **On-Device Pose Estimation**: Runs high-speed, client-side skeletal tracking (<50ms latency) using standard webcams via **MediaPipe's PoseLandmarker API**. All spatial processing is kept local to ensure complete user privacy.
- 🎯 **Real-Time Flawless Simulator**: Includes a perfectly aligned virtual simulator with continuous motion to demonstrate optimal drill form, completely free of wobbling or unrequested biomechanical defects.

<div align="center">
  <img src="./assets/screenshot-calibration.png" alt="Calibration and Real-Time Feed" width="800" />
</div>

- 🟥🟨🟩 **Genuine Biomechanical Feedback & Precision**: Form metrics are graded genuinely and transparently, instantly reacting to skeletal alignment issues. The precision penalty model explicitly triggers off real-world anomalies (like short depth, elbow flare, and asymmetric shifts):
  - **RED/YELLOW Alerts**: Actionable, direct coaching commands dynamically throttling to correct your form exactly at the point of failure.
  - **GREEN (Flawless)**: Confirms perfect skeletal alignment and trajectory control.
- 🎙️ **Reactive TTS Coach & Multimodal API**: Delivers punchy, conversational physical coaching cues directly over WebSocket utilizing the Gemini Multimodal Live API.

<div align="center">
  <img src="./assets/screenshot-voice-coach.png" alt="Voice Coach Apex Panel" width="400" />
</div>

- 🏆 **Comprehensive Post-Session Appraisals**: Provides deep statistical summaries, range-of-motion metrics, joint asymmetry measurements, and actionable coaching feedback.

---

## 🏃 Supported Exercises & Drills

<div align="center">
  <img src="./assets/screenshot-exercises.png" alt="Supported Drills Selection" width="800" />
</div>

1. **Squats**: Tracks depth (ideal knee flexion peak), forward trunk lean, and horizontal stance asymmetry.
2. **Bicep Curls**: Monitors elbow flare drift and optimal peak concentric contraction.
3. **Overhead Press**: Validates vertical scapular lock, symmetry, and stabilizer activation.
4. **Pushups**: Audits abdominal spine stiffness (preventing sagging hips) and elbow-to-rib proximity.
5. **Warrior II (Yoga)**: Evaluates deep lateral pelvic lunge depth and horizontal arm carriage levels.
6. **Tree Pose (Yoga)**: Measures stability, balance, torso extension, and vertical/hip abduction boundaries.
7. **Downward Dog (Yoga)**: Analyzes thoracic flattening, hip lift vectors, and ankle-extension flexibility.
8. **Cobra Pose (Yoga)**: Checks ground pelvic anchors and scapular retraction heights.
9. **Finger Pinch Drill (Neuromotor)**: Pinpoints unilateral motor coordination and bilateral finger range asymmetry.
10. **Facial Mobility (Rehabilitative)**: Graphs symmetric muscle activation and bilateral nerve responsiveness.

---

## 🛠️ Architecture

MasteryMove is built as a highly optimized full-stack application. For a complete system topology and execution flow, please review the [ARCHITECTURE.md](ARCHITECTURE.md) document.

- **Frontend**: React, Vite, Tailwind CSS, Lucide icons, and Recharts visualization components.
- **Computer Vision**: `@mediapipe/pose` is configured with client-side WebGL canvas redraw loops to optimize frames and minimize CPU overhead.
- **Backend (Node/Express)**: Secure server-side routes proxying calls to Gemini. It processes final performance metrics (reps, precision averages, and angular extremes) to generate rich, personalized coaching summaries.
- **Audio Module**: Dynamic coaching alerts utilize client-side speech synthesis with customized sound-muted controls targeting specific notifications (such as depth validation alerts) to ensure an immersive, personalized workouts.

---

## 💻 System Requirements

### Client Device (Browser)
- **Processor**: Modern multi-core CPU (Client-side MediaPipe ML models are computationally intensive).
- **Memory**: 4GB RAM minimum (8GB recommended).
- **Hardware**: Functioning webcam (for pose tracking) and microphone (optional, for Live Coach voice features).
- **Browser**: Modern web browser with WebGL 2.0 and WebRTC support (e.g., latest Chrome, Edge, Firefox, or Safari).

### Backend Server (Node.js)
- **Node Environment**: Node.js v18 or higher.
- **Compute**: Lightweight (1 CPU core, 512MB RAM minimal), as the server primarily acts as a WebSocket proxy and API router to Gemini. Real-time vision processing is handled by the client.
- **Network**: Outbound internet access to reach Google's Gemini API endpoints.

---

## 🚀 Getting Started

### Prerequisites

To get started, you must have Node.js (version 18 or higher) installed.

### Installation

1. Install the workspace dependencies:
   ```bash
   npm install
   ```

2. Generate your `.env` file from the example template:
   ```bash
   cp .env.example .env
   ```
   Add your premium Gemini AI access key under `GEMINI_API_KEY` to enable the full Coach Apex Live experience and post-workout summary generator.

### Development Server

Start the local development server:
   ```bash
   npm run dev
   ```
The app will run at [http://localhost:3000](http://localhost:3000).

### Build & Deploy

Compile a CJS web-server and bundled frontend package cleanly inside `dist/`:
   ```bash
   npm run build
   npm run start
   ```

---

## 🔒 Privacy & Safety

User webcam footage is processed entirely locally inside your browser sandbox. No video, images, or raw sensor frames are sent to external servers or APIs. Only end-of-session numeric statistics (count, average accuracy, score profiles) are routed to our secure backend endpoints to synthesize your personalized Coach Apex training summary.

**Voice Coaching Privacy**: When you use the Live Coach voice chat feature, your microphone audio is securely streamed to Gemini (Google's) servers to generate real-time conversational feedback. This audio stream is turned off by default and only activates when you explicitly click to turn on the voice coaching feature.
