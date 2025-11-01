#  Driver Drowsiness Detection System (Flask + OpenCV)

## 1.Project Overview
This project implements a **real-time driver drowsiness detection system** using **computer vision, facial landmarks, and Flask web streaming**.  
The system continuously monitors the driver’s eyes from a live camera feed. When prolonged eye closure is detected, it:  
- Plays an **alarm sound** to alert the driver  
- Sends a **Telegram alert** message to a configured chat for remote monitoring  

This application is deployed as a **Flask web app**, allowing the detection video feed to be streamed on a browser.  

---

## 2.Features
- ✅ **Real-time Eye Tracking** using **Dlib facial landmarks**  
- ✅ **Eye Aspect Ratio (EAR)** calculation for drowsiness detection  
- ✅ **Web Interface** (Flask) to view live camera feed in browser  
- ✅ **Audio Alarm** using `pygame.mixer` when drowsiness detected  
- ✅ **Telegram Integration** → Sends alert messages to supervisors/contacts  
- ✅ **Customizable Thresholds** → EAR threshold and frame checks for sensitivity tuning  

---

## 3.How It Works
1. **Facial Detection** → Dlib’s 68 facial landmark predictor detects eyes.  
2. **Eye Aspect Ratio (EAR)** → EAR is calculated for both eyes.  
3. **Drowsiness Detection** →  
   - If EAR < `0.25` continuously for 25 frames → system triggers alarm.  
4. **Alerts** →  
   - Plays `beep1.mp3` sound.  
   - Sends Telegram message `" Driver Drowsiness Alert!"`.  
5. **Web Output** → Live video feed is streamed at `/video_feed`.  

---

## 4.System Inputs & Outputs
- **Input** → Webcam / external camera feed  
- **Output** →  
  - Audio alarm sound  
  - Telegram alert notification  

---

## 5.Tech Stack
- **Flask** – Web application framework  
- **OpenCV** – Video capture & image processing  
- **Dlib** – Facial landmark detection (68-point predictor)  
- **Imutils** – Utility functions for face landmarks  
- **Scipy** – EAR calculation (Euclidean distance)  
- **Pygame** – Sound alert system  
- **Telegram API** – Remote alert integration  
---

## 6.Conclusion
The **Driver Drowsiness Detection System** successfully integrates **computer vision, audio alerts, and IoT notifications** into a single Flask-based web application.  
By monitoring the driver’s eye movements in real time, the system provides **early warnings against fatigue-induced accidents**.  
The addition of **Telegram alerts** extends the functionality beyond the vehicle, enabling supervisors, family, or fleet managers to remotely monitor driver safety.  

This solution demonstrates how AI, deep learning, and lightweight frameworks like Flask can be applied to **real-world road safety problems**.

---

## 7.Future Enhancements
-  **Yawning Detection** → Extend beyond eyes to detect mouth opening for stronger fatigue analysis.  
-  **Head Pose Estimation** → Track head nodding/drooping for additional accuracy.  
-  **Mobile Push Notifications** → Send alerts via WhatsApp/SMS for fleet integration.  
-  **Cloud Integration** → Store driving logs and fatigue incidents for analysis.  
-  **Edge Deployment** → Optimize for Raspberry Pi / Jetson Nano for in-car embedded systems.  
-  **Multi-Camera Support** → Wider coverage to handle multiple drivers or blind spots.  

---


## Requirements
click==8.1.7  
Flask==2.1.3  
itsdangerous==2.1.2  
Jinja2==3.1.3  
MarkupSafe==2.1.3  
Werkzeug==3.0.1  

