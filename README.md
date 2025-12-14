# JobBridge SOS Safety Center – Web Prototype

This project is a **web-based interactive prototype** of the **JobBridge Safety Center – SOS Emergency feature**, developed for an academic assignment to demonstrate **API integration with visual and audio interaction techniques**.

The prototype simulates an emergency workflow for gig workers, allowing users to trigger an SOS alert, notify emergency contacts, share location, and initiate a FaceTime-style safety call using browser-based technologies.

---

## 🔍 Key Features

- **SOS Emergency Activation**
  - Long-press SOS button (3 seconds) to prevent accidental triggers
  - Animated visual feedback and countdown (01 → 02 → 03)

- **Emergency Alert Flow**
  - “Calling emergency…” sequence
  - SOS Activated confirmation screen
  - Emergency contacts and support options

- **FaceTime-Style Safety Call (Web Simulation)**
  - In-app video call interface
  - Live camera preview using browser camera
  - Microphone mute, camera toggle, camera flip, speaker (UI simulation)
  - End call control

- **Video & Audio Evidence Recording**
  - Record emergency video evidence
  - Download recorded clip (WebM format)

- **Location Sharing**
  - Uses browser geolocation API to share live coordinates

---

## 🧠 APIs & Technologies Used (Criterion 9)

This prototype uses **standard Web APIs**:

- **MediaDevices API**
  - `getUserMedia()` for camera and microphone access

- **MediaRecorder API**
  - Records video and audio evidence during SOS events

- **HTMLAudioElement**
  - Plays emergency alarm sound during SOS activation

- **Geolocation API**
  - Retrieves and displays the user’s current location

- **Pointer Events**
  - Detects long-press interaction for SOS activation

All APIs require **explicit user permission**, aligning with privacy-by-design principles.

---

## 🎨 Design & Interaction

- Designed to visually match the **JobBridge mobile app prototype**
- iPhone-style UI frame with:
  - Status bar
  - Notch
  - Bottom navigation
- Smooth screen transitions between:
  - Safety Center
  - Calling Emergency
  - SOS Activated
  - FaceTime-style call interface

---

## 🚀 Live Demo (GitHub Pages)

👉 **Live Demo:**  
https://moha3300.github.io/jobbridge-sos-demo/

> ⚠️ Please open using **Google Chrome** and allow **camera & microphone permissions** when prompted.

---

## 🛠️ How to Run Locally

1. Clone or download this repository
2. Open the folder in **VS Code**
3. Install the **Live Server** extension
4. Right-click `index.html` → **Open with Live Server**
5. Allow camera and microphone permissions in the browser

---

## 📌 Notes & Limitations

- This is a **beta prototype** for demonstration purposes
- FaceTime UI is **simulated** (real FaceTime is Apple-only)
- Emergency calls and notifications are **mocked**
- Intended for **academic evaluation**, not production use

---

## 👨‍🎓 Academic Context

- Module: *Human-Computer Interaction / Interaction Design*
- Focus: **Visual & Audio Interaction + API Integration**
- Assessment Criterion: **Criterion 9 – API + Visual/Audio Techniques**

---

## 📜 License

This project is created for **educational purposes only**.
