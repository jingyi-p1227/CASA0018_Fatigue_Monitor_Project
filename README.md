# CASA0018 Fatigue Monitor Project
Author: Jingyi Peng 

Github repo: https://github.com/jingyi-p1227/CASA0018_Fatigue_Monitor_Project.git

Edge Impulse project: https://studio.edgeimpulse.com/public/949906/live


## Introduction

The Fatigue Monitor Project is an Edge AI-driven system specifically designed to detect physiological signs of exhaustion in a driver’s face. The primary inspiration for this system stems from the critical need to reduce road traffic accidents, many of which are caused by microsleep or reduced alertness. According to global road safety statistics provided by the World Health Organization, fatigue is a contributing factor in up to 20% of all vehicle collisions (World Health Organization, 2022), yet advanced safety monitoring remains a premium feature inaccessible to most drivers with older or budget-friendly vehicles.

<div align="center">
  <img src="./Report/images/fatigue_driving.png" width="80%"><br>
  <em>Figure 1: Illustration of driver fatigue, a major contributing factor to vehicle collisions.</em>
</div><br>

This project aims to bridge this safety gap by developing a low-cost, retrofittable solution using affordable hardware such as the Raspberry Pi (Raspberry Pi Ltd., 2026). By utilising deep learning models to identify prolonged eye closure in real time, the system provides immediate warnings. The key challenge addressed by this project is to move away from expensive, centralised cloud systems (Shi et al., 2016) and towards decentralised, privacy-focused edge devices that can be easily installed in any vehicle, thereby saving lives.


## Application Overview

The Fatigue Monitor Project is architected as a high-performance Edge AI feedback loop, designed to run locally on the Raspberry Pi 5 platform. The physical system integrates a Raspberry Pi 5 single-board computer with an IMX708 Camera Module, connected via a dedicated CSI-2 high-speed serial interface. This hardware choice ensures a high-bandwidth data stream essential for real-time video processing.


<div style="display: flex; justify-content: center; align-items: center; gap: 15px;">
  <!-- left -->
  <div style="width: 45%;">
    <img src="./Report/images/prototype_1.png" style="width: 100%;" alt="Hardware Setup 1">
  </div>
  <!-- right -->
  <div style="width: 45%; display: flex; flex-direction: column; gap: 15px;">
    <img src="./Report/images/prototype_2.png" style="width: 100%;" alt="Hardware Setup 2">
    <img src="./Report/images/prototype_3.png" style="width: 100%;" alt="Hardware Setup 3">
  </div>
</div>
<div align="center" style="margin-top: 15px;">
  <em>Figure 2: Physical prototype of the Raspberry Pi 5 integrated with the IMX708 Camera Module.</em>
</div><br>


The software application follows a structured three-stage process to convert raw images into safety interventions:

- **Data Acquisition**: The system captures high-resolution video frames on a Raspberry Pi. The camera is positioned at eye level to ensure clear capture of the driver’s eyes under various cockpit lighting conditions.

- **Image Preprocessing**: The system retains RGB color information to enhance feature extraction. Each raw frame is cropped and resized to a resolution of 96x96 pixels, generating an input layer containing 27,648 features, optimized specifically for the inference engine.

- **Inference and Feedback**: The core model of the system is a MobileNetV2 0.35 neural network. To minimize reliance on external peripherals, the system utilizes the Raspberry Pi’s onboard ACT LED as the primary alert indicator. When the model detects a “closed-eye” state with high confidence, it triggers a dedicated GPIO signal, causing the onboard LED to flash rapidly, thereby providing the driver with an immediate, low-latency visual warning.



## Data

To ensure the model remains robust in cluttered, real-world vehicle interiors, I manually captured a custom dataset consisting of 1,400 images. This dataset contains 700 “eyes_open” images and 700 “eyes_closed” images. The data collection strategy prioritized diversity and categorized the data into seven real-world driving scenarios. 

- **Lighting Constraints**: The data includes low-light environments simulating night driving, where the only light source is the screen’s glow reflecting on the face.

- **Postural Variations**: Images capture angles mimicking the act of checking the rearview mirror, as well as postures simulating fatigue, such as resting the chin on the chest or leaning the head back against the headrest. 

- **Physical Obstructions**: Images were captured while wearing glasses, scarves, and face masks covering the lower half of the face. Additionally, occlusion gestures such as resting the head or chin on the hand were included to simulate real-world driving behavior. 

- **Microexpressions**: To prevent misclassification, the dataset intentionally includes half-asleep squinting and yawning expressions as a safety measure.  

- **Background and Aesthetics**: Hairstyles, clothing, and backgrounds vary continuously to force the model to focus on ocular features rather than the environmental background.


<br>
<div align="center">
  <div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 6px; width: 100%;">
    <!-- Eyes Closed (15 images) -->
    <img src="./Report/images/dataset_examples/eyes_closed.6l9brqea.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9ci9bk.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9ckn5p.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9d0um1.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9djfpk.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9eptk9.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9equp5.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9esobg.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9f2opo.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9f3mb7.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9f10lv.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9f188h.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9fk9jq.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9fm1fp.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_closed.6l9fnt82.jpg" width="15.5%" style="border-radius: 4px;">
    <!-- Eyes Open (15 images) -->
    <img src="./Report/images/dataset_examples/eyes_open.6l9bgk5d.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9bh2fn.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9c6oh7.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9c7e9t.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9c8u1q.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9crr73.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9d8h66.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9dglja.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9e3vc4.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9eg9k1.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9ej1sc.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9ejoce.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9el51l.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9fch9v.jpg" width="15.5%" style="border-radius: 4px;">
    <img src="./Report/images/dataset_examples/eyes_open.6l9fhb5s.jpg" width="15.5%" style="border-radius: 4px;">
  </div>
  <br>
  <em>Figure 3: A set of 30 representative sample images from the whole dataset. It demonstrates data across various categories, including variations in lighting, eyewear, clothing, and head pose.</em>
</div><br>


## Model

This project utilizes the MobileNetV2 0.35 neural network architecture, implemented through the following Impulse Design pipeline within the Edge Impulse platform:

<div align="center">
  <img src="./Report/images/impulse_design.png" width="90%" alt="Impulse Design Flow">
  <br>
  <em>Figure 4: The Impulse Design pipeline, illustrating the flow from raw image data to transfer learning and final output features.</em>
</div><br>

*   **Preprocessing**: To strike a balance between real-time performance and feature integrity, all input images were uniformly resized to 96×96 pixels. The “fit to longest side” resizing mode was selected to ensure that key eye features would not suffer geometric distortion due to variations in the aspect ratio of the original input images.
*   **Transfer Learning**: This project utilizes a pre-trained MobileNetV2 model. MobileNetV2’s reverse residual architecture maintains high inference efficiency even when processing 27,648 input features ($96 \times 96 \times 3$). To reduce the model size, a width scaling factor of 0.35 was selected to ensure compatibility with the limited hardware resources of the Raspberry Pi 5.
*   **Output Features**: The model’s output layer is a fully connected layer with two nodes. It uses the Softmax function to generate probability scores for the two classes, “eyes_closed” and “eyes_open,” which are directly fed into the early warning logic.


## Experiments

The experimental phase was divided into three progressive stages designed to evaluate the feasibility of deploying the system from the model performance to the physical edge.

### 1. Cloud-Based Parameter Tuning
Preliminary tests using the Edge Impulse Live Classification tool verified the model’s response to real-time inputs. During this phase, I experimented with the model’s sensitivity by varying ambient light intensity and the distance between the subject and the camera. To quantitatively measure performance, I focused on the confusion matrix and recall metrics. I iteratively adjusted the number of training epochs and the learning rate in Edge Impulse platform to minimize misclassifications, such as instances where the model failed to detect eye-closure events due to motion blur or shadows.

### 2. Browser-Based Validation
To test the model in a controlled yet realistic environment, I exported it as a WebAssembly library. I developed a custom JavaScript-based browser interface to evaluate the integration of the inference engine with a functional alert system.

*   **Parameter Testing**: I implemented and tested an 80% confidence threshold for the “eyes closed” category to ensure the stability of the alerts.

*   **Trigger Mechanism**: I wrote scripts to coordinate hardware outputs. If the probability remains above the threshold for an extended period, the browser triggers a red-screen visual alert and a high-decibel audio alert. This experiment was crucial for validating the feedback loop prior to migration to the Raspberry Pi 5.
  

### 3. Iterative Hardware Deployment
The final experiments involved deploying the model locally on the Raspberry Pi 5. I developed three Python scripts to evaluate different capture and inference methods to overcome system latency:
*   **v1**: A standard SDK implementation using the default Linux runner.
*   **stable**: A refined script utilizing Picamera2 for direct hardware-level frame capture.
*   **final_gate**: A sophisticated approach designed to decouple the camera stream from the inference engine using MJPEG piping. 

These experiments were specifically designed to pinpoint where the hardware resource contention occurred within the Linux driver stack.



## Results and Observations

The synthesis of this project’s results indicates that the deep learning model performed well, though it is currently limited by hardware architectural adjustments.

### 1. Synthesis of Quantitative Results
The deep learning model performed well during validation. The MobileNetV2 0.35 architecture achieved a 97.22% validation accuracy and an F1 score of 0.98. 

<div align="center">
  <img src="./Report/images/confusion_matrix.png" width="85%" alt="Training Metrics and Confusion Matrix">
  <br>
  <em>Figure 5: Edge Impulse training metrics and confusion matrix showing high recall and stable feature clusters.</em>
</div><br>

*   **Reliability**: The most significant result was the 98.7% recall for open eyes, which ensures the device remains non-intrusive for the driver during normal operation. 
*   **Safety**: A 96% recall for closed eyes confirms the system's reliability as a safety tool. 

In browser-based testing, these metrics are converted into precise alerts. When the duration of eye closure frequently exceeds the threshold, the system triggers both a red alert and a voice prompt.

<div align="center">
  <img src="./Report/images/web_alarm_screenshot.png" width="80%" alt="Web Browser Alarm Interface">
  <br>
  <em>Figure 6: The custom web interface triggering a red-screen visual alert and audio alarm upon detecting fatigue.</em>
</div><br>

### 2. Raspberry Pi 5 Deployment Challenges
This project did not achieve a flawless local deployment on the Raspberry Pi 5. After repeated debugging, I discovered that the system consistently froze during the Model Runner initialization process.
*   **Root Cause**: Observations indicate a deadlock. The new PiSP and libcamera stack on the Raspberry Pi 5 are incompatible with the traditional V4L2/GStreamer pipeline used by the Edge Impulse SDK.
*   **Observations**: This leads to resource contention, where the inference engine and the camera driver compete for exclusive access to the ISP, causing the entire process to freeze.



## Conclusion

The Fatigue Monitor Project successfully demonstrated the feasibility of using lightweight deep learning for real-time driver safety. Through iterative testing, the MobileNetV2 0.35 model proved highly capable of accurate fatigue detection, achieving a 97.22% validation accuracy across diverse edge cases. 
This performance was validated through a custom WebAssembly browser interface, which successfully executed the real-time visual and audio alerts. 

Although the latest Raspberry Pi 5 hardware presented unique integration deadlocks due to the new PiSP architecture, the project provided a valuable learning experience in Edge AI deployment, embedded system debugging, and technical analysis. Future work will focus on migrating the inference engine to a native C++ environment using libcamera-apps to fully utilize the Pi 5's hardware acceleration capabilities.



## Bibliography

1. World Health Organization. (2022). *Road traffic injuries*. [online] Available at: https://www.who.int/news-room/fact-sheets/detail/road-traffic-injuries.
   
2. Raspberry Pi Ltd. (2026). *Raspberry Pi Documentation*. [online] Available at: https://www.raspberrypi.com/documentation/.

3. Shi, W., Cao, J., Zhang, Q., Li, Y. and Xu, L. (2016). 'Edge Computing: Vision and Challenges', *IEEE Internet of Things Journal*, 3(5), pp. 637-646. Available at: https://doi.org/10.1109/JIOT.2016.2579198.


## Declaration of Authorship

I, AUTHORS NAME HERE, confirm that the work presented in this assessment is my own. Where information has been derived from other sources, I confirm that this has been indicated in the work.


*Jingyi Peng*

28/04/2026

Word count: 
