# Gemma 4 Browser Playground (WebGPU & Cloud API Starter)

A complete, single-file HTML/JS starter application demonstrating Google's **Gemma 4 E2B** model running 100% locally in-browser using WebGPU, alongside a secure **Cloud Mode** using the Gemini API.

This project is designed as a zero-setup, beginner-friendly starter template. There are no npm packages to install, no bundlers to configure, and no complex environments to manage. Just one HTML file.

---

## Features

1.  **Gemma 4 Explorer**: A Material-3 style card layout introducing the Gemma 4 model family.
2.  **Toast or Roast Playground**:
    *   **Cloud Mode**: Uses the official Google Generative AI Web SDK to run models (like Gemini 1.5 Flash) via an API Key.
    *   **Local Mode**: Uses **Transformers.js (v4)** to download and run the Gemma 4 E2B model on-device.
    *   **Web Worker Integration**: Runs the AI model on a background browser thread (Web Worker) so the main UI thread never stutters or freezes.
    *   **Performance Metrics**: Shows latency and generation speed (tokens per second) in real-time.

---

## Quick Start (Run Locally in 60 Seconds)

To avoid browser security restrictions (CORS) when loading local files or Web Workers, you must serve the file from a local web server.

### Step 1: Start a Local Server
Open your terminal, navigate to this folder, and run a simple Python server:
```bash
python3 -m http.server 8000
```
*(Alternatively, if you use Node.js, you can run `npx serve`)*

### Step 2: Open in your Browser
Navigate to:
👉 **[http://localhost:8000](http://localhost:8000)**

---

## How to Test Offline (The Stage Demo)

One of the most compelling aspects of this starter is that it can run entirely offline. You can demonstrate this on stage:

1.  Open the app at `http://localhost:8000`.
2.  Switch to **Local Mode (On-Device WebGPU)**.
3.  Click **Download Model** (this will download ~1.1GB of quantized Gemma 4 weights and cache them permanently in your browser's IndexedDB).
4.  **Turn off your Wi-Fi** entirely.
5.  Refresh the page and switch to Local Mode again. Click "Download Model"—it will load instantly from local cache.
6.  Type a prompt and click Toast/Roast. It will perform inference locally on your GPU without any internet connection.

---

## System Requirements

*   **Browser**: Google Chrome 113+ or Microsoft Edge 113+ (which support WebGPU natively).
*   **Hardware**: A laptop with a dedicated or integrated GPU and at least 8GB of RAM.
*   **Checking WebGPU**: You can check if WebGPU is active on your browser by visiting `chrome://gpu` and looking at the **WebGPU** status. If it is disabled, search for "WebGPU" under `chrome://flags` to enable it.
