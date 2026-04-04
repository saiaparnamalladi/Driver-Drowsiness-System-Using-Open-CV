# Real-Time Driver Drowsiness Detection System (Adaptive EAR-Based)

A real-time, computer vision-based system designed to detect driver drowsiness using facial landmark analysis and adaptive Eye Aspect Ratio (EAR). The system monitors eye closure, head movement, and fatigue patterns to trigger alerts and prevent accidents.

This project is supported by the research work:  
[Adaptive EAR-Based Driver Fatigue Monitoring System](research/paper.pdf)
---

## Overview

Driver fatigue is a major contributor to road accidents, especially during long-distance and night driving. This system provides a **non-intrusive, low-cost, and real-time solution** using a webcam and lightweight image processing techniques.

Unlike traditional systems that rely on fixed thresholds, this implementation uses:

* Personalized calibration
* Temporal fatigue tracking
* Multi-condition alert logic

---

## Features

* **Adaptive 5-Second Calibration**

  * Computes baseline EAR for each user
  * Sets threshold dynamically (85% of baseline)
  * Improves accuracy across different users

* **Eye Closure Detection (EAR Method)**

  * Detects prolonged eye closure (> 2 seconds)
  * Differentiates normal blinking from drowsiness

* **Head Drop / Face Disappearance Detection**

  * Detects when the face is not visible (> 2 seconds)
  * Captures nodding off or inattention

* **2-Minute Sliding Window Analysis**

  * Logs fatigue events over time
  * Triggers high alert when ≥ 5 events occur

* **Multi-Level Alert System**

  * Immediate alert for critical conditions
  * Persistent alert for repeated fatigue patterns

* **Audio Alert System**

  * Uses `assets/Alarm.wav` to notify the driver

---

## System Workflow

1. **Initialization**

   * Loads webcam, face detector, and landmark predictor

2. **Calibration Phase (First 5 Seconds)**

   * User keeps eyes open
   * System calculates baseline EAR
   * Threshold = 0.85 × baseline

3. **Real-Time Monitoring**

   * Detects face and extracts eye landmarks
   * Computes EAR for each frame

4. **Event Detection**

   * Eye closure using frame-based counters
   * Head disappearance using face detection

5. **Decision Layer**

   * Immediate alert:

     * Eye closure ≥ 2 seconds
     * Face missing ≥ 2 seconds
   * High-level alert:

     * ≥ 5 fatigue events within 2 minutes

---

## Technical Details

### Eye Aspect Ratio (EAR)

[
EAR = \frac{||p2 - p6|| + ||p3 - p5||}{2 \cdot ||p1 - p4||}
]

* Remains stable when eyes are open
* Drops significantly during eye closure

---

### Calibration

* Duration: 5 seconds
* Baseline EAR = average EAR during calibration
* Threshold = 0.85 × baseline

This adaptive approach improves robustness across users and reduces false positives .

---

### Detection Logic

* Eye closure threshold: ~2 seconds (frame-based)
* Head disappearance threshold: ~2 seconds
* Fatigue condition: ≥ 5 events in 120 seconds

The system uses counters and a sliding window mechanism for reliable detection .

---

## Project Structure

```bash id="l3k9sd"
Driver-Drowsiness-System-Using-Open-CV/
│── assets/
│   └── Alarm.wav
│
│── research/
│   └── paper.pdf
│
│── main.py
│── requirements.txt
│── README.md
│── LICENSE.md
│── .gitignore
```

---

## Installation

```bash id="a7k2dn"
git clone https://github.com/saiaparnamalladi/Driver-Drowsiness-System-Using-Open-CV.git
cd Driver-Drowsiness-System-Using-Open-CV
pip install -r requirements.txt
```

---

## Usage

```bash id="q8z7pl"
python main.py
```

* Ensure your webcam is connected
* Keep your eyes open during the first 5 seconds (calibration)
* The system will begin monitoring automatically
* An alarm will trigger if drowsiness is detected

---

## Requirements

### Hardware

* Webcam (720p recommended)
* Minimum 4GB RAM
* CPU (no GPU required)

### Software

* Python 3.10
* OpenCV
* dlib
* NumPy
* SciPy
* imutils
* pygame

---

## Performance

Based on experimental evaluation:

* Accuracy: ~95%
* Precision: 100%
* Recall: 90%
* F1 Score: 94.7%
* False Alarm Rate: 0%
* Response Time: ~2.1 seconds 

The system demonstrates reliable real-time performance under practical conditions.

---

## Advantages

* Low-cost and accessible
* Works in real time on standard hardware
* Personalized detection improves accuracy
* Reduces false alarms using temporal validation
* No intrusive sensors required

---

## Limitations

* Performance may decrease in low-light conditions
* Requires visible face (affected by occlusions)
* Calibration assumes the user is alert
* Does not include yawning or gaze detection

---

## Future Improvements

* Night vision or infrared integration
* Yawning and gaze tracking
* Deep learning-based enhancement
* Dynamic recalibration
* Larger dataset evaluation

---

## License

This project is licensed under the MIT License.

---
