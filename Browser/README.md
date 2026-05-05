# Web Deployment: Fatigue Monitor

This subdirectory contains the custom web interface designed to bypass the hardware driver deadlocks encountered on the Raspberry Pi 5. 

## Technical Implementation

Unlike the default Edge Impulse testing page, this custom implementation includes a full camera pipeline and a reactive safety.

### 1. Camera Pipeline (`navigator.mediaDevices`)
The script initializes a user-facing camera stream and renders it to a `<video>` element. To match the model's input requirements, each frame is processed as follows:
* **Cropping**: The raw video is center-cropped into a square format.
* **Resizing**: The frame is downsampled to 96x96 pixels using an HTML5 `<canvas>`.
* **Feature Extraction**: Pixel data is extracted via `getImageData` and converted into a raw RGB feature array required by the WASM classifier.

### 2. Inference & Alert Logic
The system runs an inference loop every 250ms (4 frames per second):
* **Classification**: The `classifier.classify(features)` function returns a probability for `EYES_CLOSED`.
* **Custom Threshold**: A safety threshold of 0.8 is implemented. 
* **Actuation**: If the threshold is exceeded, the DOM is manipulated to change the `backgroundColor` to red and trigger the `beep.m4a` audio alert.

---

## File Structure

*   **`index.html`**: The main entry point containing the UI, camera handling, and inference loop[cite: 3].
*   **`server.py`**: A lightweight Python script to serve files over HTTP (required for WASM security policies).
*   **`beep.m4a`**: Custom recorded audio alarm for fatigue notification.
*   **`edge-impulse-standalone.js` / `.wasm`**: The core MobileNetV2 0.35 inference engine.

---

## How to Run

To ensure this project is entirely reproducible[cite: 2], follow these steps:

1. **Enter the directory**:
   ```bash
   cd browser
   ```

2. **Start the local server**: Ensure you have Python 3 installed, then run:
    ```bash
    python3 server.py
    ```

3. **Access the interface**:
   Open your browser and navigate to the port in your terminal.

4. **Grant Permissions**:
   Allow the browser to access your camera and play audio to ensure the alert system functions correctly.

