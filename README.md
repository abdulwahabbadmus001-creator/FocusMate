# FocusMate ⏱️

FocusMate is a beautifully designed, high-fidelity offline-first productivity timer designed to help you organize your daily workflow, maintain deep focus, and seamlessly track study or work intervals. Built with premium glassmorphism aesthetics and custom themes, FocusMate uses modern web technologies—including the Web Audio API and HTML5 LocalStorage—to deliver a smooth, responsive, and completely personalized focus experience directly in your browser or Android webview.

---

## 🌟 Key Features & Tangible Benefits

FocusMate goes beyond a simple stopwatch. Here is how each carefully crafted feature helps you tackle tangible tasks and elevate your daily productivity:

### 1. **Multi-Phase Structured Pomodoro Cycle**
* **The Feature:** Automatically routes you through four progressive work/study intervals separated by short restorative breaks, followed by a longer break to prevent mental fatigue.
* **Tangible Benefit:** Ideal for studying complex subjects, writing documentation, or writing code. By structuring your time into focus-rest blocks, it keeps your mind fresh, prevents burnout, and makes daunting, multi-hour projects approachable.

### 2. **Built-in Session Note Logger**
* **The Feature:** An optional input field directly underneath the focus ring lets you write a quick description (e.g., *"Coding Auth Module"* or *"Reading Chapter 3"*) before or during your timer.
* **Tangible Benefit:** When you review your history, you see exactly what task each session was dedicated to. This provides valuable accountability, helping you identify which tangible tasks take the most time and how focused you were during those blocks.

### 3. **High-Fidelity Ambient Sound Chimes (Web Audio API)**
* **The Feature:** A built-in sound engine with an elegant selector in settings offering three high-fidelity ambient chimes:
  * 🍃 **Zen Garden:** A beautiful, peaceful four-tone ascending harmonic chime (`C5`, `E5`, `G5`, `C6`).
  * 🧑‍🚀 **Cosmic:** An ethereal, deep-space warmer chime using custom triangle waves.
  * ⏏️ **Uplift:** A crisp, sparkling digital ascending sequence.
* **Tangible Benefit:** High-quality non-jarring audio cues gently transition your mind out of deep focus without breaking your flow state. Having options allows you to choose the frequency and style that keeps your cognitive environment calm and productive.

### 4. **Dynamic CSS Themes**
* **The Feature:** Switch instantly between custom visual experiences: **Midnight** (cool space-slate), **Forest** (calm organic greens), **Ocean** (deep oceanic blues), **Sunset** (warm solar gold), and **Pomodoro** (vibrant, energizing crimson).
* **Tangible Benefit:** Personalizes your workspace environment. Aligning the visual color temperature with your mood or the time of day (e.g., Forest for morning study, Midnight for late-night focus) reduces screen fatigue and improves cognitive focus.

### 5. **Robust Local History & Statistical Logs**
* **The Feature:** Automatically persists your completed focus sessions locally, complete with icons, durations, dates, precise times, and custom session notes.
* **Tangible Benefit:** Eliminates the guesswork in tracking productivity. You get a clear, retrospective view of your day’s output, allowing you to easily verify task completions and measure study habits over time.

### 6. **Instant Clipboard Export & Streak Tracking**
* **The Feature:** A dedicated dashboard containing daily streak trackers, total productivity hours, and an elegant **"Export Summary"** option that formats your daily work log into a copyable Markdown list.
* **Tangible Benefit:** Perfect for professionals who need to submit daily reports, updates to teammates, or keep a personal developer journal. You can copy-paste your formatted daily FocusMate summary straight into Slack, Teams, or GitHub with a single click.

### 7. **Global Keyboard Shortcuts**
* **The Feature:** Control your flow entirely with lightning-fast hotkeys (if using a keyboard-enabled client):
  * `Spacebar` ➡️ Toggle Play/Pause
  * `R` / `r` ➡️ Reset current timer phase
  * `S` / `s` ➡️ Skip to the next phase
* **Tangible Benefit:** Perfect for power-users and developers. Toggle or skip phases instantly without moving your hands away from your keyboard, maintaining your cognitive momentum.

### 8. **Android Native Support Toggles**
* **The Feature:** Custom switches in settings for toggling Wakelock (Keep Screen Awake), haptic vibrations on device completion, and Sound notification overrides.
* **Tangible Benefit:** Ensures the applet runs flawlessly inside mobile containers or Android wrappers, preventing the phone screen from sleeping during crucial study sessions and providing physical tactile confirmation when a phase concludes.

---

## 🛠️ Built With

* **HTML5 Canvas & CSS3 Grid/Flexbox** (Responsive design optimized for both mobile screens and desktop monitors).
* **Vanilla JavaScript (ES6+)** (Zero external heavy dependencies, ensuring instant page-load speed).
* **Web Audio API** (Surgically generates synthetic sound waves dynamically, ensuring zero assets to download and premium, low-latency playback).
* **FontAwesome 6 Symbols & Google Fonts** (Crisp vector icons and polished modern typography).

---

## 🚀 How to Run Locally

Since FocusMate is lightweight and self-contained, you can run it instantly with no compilation steps required for the web frontend:

1. Clone or download this repository.
2. Open `index.html` (or `app/src/main/assets/index.html`) directly in any modern web browser (Chrome, Safari, Firefox, or Edge).
3. (Optional) Run a local development server for the absolute best experience with Web Audio:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Or using Node.js
   npx serve .
   ```

---

## 📈 Tips for Maximum Focus

1. **Set a Concrete Goal:** Before starting, type your specific work target into the **Focus Note** input (e.g., *"Resolve issue #42"*).
2. **Eliminate Distractions:** Keep the FocusMate window pinned or visible on your secondary monitor, enabling *Keep Screen Awake* to keep you accountable.
3. **Respect the Breaks:** When the chime rings, stand up, stretch, or grab a glass of water. FocusMate is designed to build healthy long-term work habits!

*Stay focused, build consistently, and achieve your goals with FocusMate.*
