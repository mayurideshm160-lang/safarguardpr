# Software Requirements Specification (SRS)

## Driver Drowsiness Analyzer

**Project Name:** Driver Drowsiness Analyzer

**Version:** 1.0

**Prepared By:** Mayuri Deshmukh

**Date:** July 2026

---

# 1. Introduction

## 1.1 Purpose

The purpose of the Driver Drowsiness Analyzer is to develop an AI-based safety system that continuously monitors a driver's facial expressions and detects signs of fatigue such as prolonged eye closure, yawning, and abnormal head movements. When drowsiness is detected, the system immediately alerts the driver using an alarm to reduce the risk of road accidents.

---

## 1.2 Scope

The Driver Drowsiness Analyzer is designed for:

* Cars
* Trucks
* Buses
* Taxi services
* Personal vehicles

The system uses a webcam and Artificial Intelligence techniques including Computer Vision and Facial Landmark Detection to monitor the driver's condition in real time.

Main features include:

* Real-time face detection
* Eye Aspect Ratio (EAR) calculation
* Yawn detection
* Head movement tracking
* Audio alarm generation
* Live monitoring dashboard

---

## 1.3 Objectives

* Detect driver fatigue in real time.
* Prevent accidents caused by drowsy driving.
* Provide immediate warning alerts.
* Increase road safety.
* Assist transport companies in monitoring drivers.

---

# 2. Overall Description

## 2.1 Product Perspective

The Driver Drowsiness Analyzer is a standalone AI application that operates using a webcam connected to a computer or embedded system.

The system processes video frames continuously and identifies fatigue symptoms.

Input:

* Live webcam video

Processing:

* Face Detection
* Eye Detection
* Mouth Detection
* Head Pose Estimation

Output:

* Alarm
* Warning Message
* Drowsiness Status

---

## 2.2 User Classes

| User              | Description                   |
| ----------------- | ----------------------------- |
| Driver            | Uses the system while driving |
| Administrator     | Configures system settings    |
| Transport Company | Monitors driver safety        |

---

## 2.3 Operating Environment

### Hardware

* Laptop/Desktop
* HD Webcam
* Speaker
* Minimum 4GB RAM
* Intel i3 or above

### Software

* Windows 10/11
* Python 3.10+
* VS Code
* OpenCV
* MediaPipe
* Dlib
* NumPy
* SciPy
* Pygame

---

# 3. Functional Requirements

## FR1: User Login (Optional)

The administrator can log into the application.

Input:

* Username
* Password

Output:

* Access Granted

---

## FR2: Camera Initialization

The application starts the webcam automatically.

Input:

* Camera Device

Output:

* Live Video Stream

---

## FR3: Face Detection

The system detects the driver's face in every frame.

Input:

* Webcam Frame

Output:

* Face Bounding Box

---

## FR4: Eye Detection

The system identifies both eyes using facial landmarks.

Output:

* Left Eye
* Right Eye

---

## FR5: Eye Closure Detection

The Eye Aspect Ratio (EAR) is calculated.

If EAR remains below the threshold for a specified duration:

Output:

"Drowsiness Detected"

---

## FR6: Yawn Detection

The system measures mouth opening.

If mouth opening exceeds the threshold:

Output:

"Yawning Detected"

---

## FR7: Head Movement Detection

The application detects excessive head tilting or nodding.

Output:

"Head Movement Alert"

---

## FR8: Alarm System

If fatigue is confirmed:

Actions:

* Play alarm sound
* Display warning message
* Continue until driver becomes alert

---

## FR9: Live Dashboard

The dashboard displays:

* Camera Feed
* Driver Status
* EAR Value
* Mouth Aspect Ratio (MAR)
* Alert Status
* FPS

---

## FR10: System Exit

The user can safely exit the application.

---

# 4. Non-Functional Requirements

## Performance

* Frame rate: 20–30 FPS
* Detection delay: Less than 1 second
* Low CPU usage
* Real-time processing

---

## Reliability

* Continuous monitoring
* Stable detection
* Automatic recovery after temporary face loss

---

## Security

* No cloud storage
* Video processed locally
* User privacy maintained

---

## Usability

* Simple interface
* Easy to operate
* Automatic monitoring
* Minimal user interaction

---

## Maintainability

* Modular Python code
* Easy updates
* Easy model replacement

---

## Portability

Supports:

* Windows
* Linux
* Raspberry Pi (optional)

---

# 5. System Requirements

## Minimum Hardware

* Intel Core i3
* 4 GB RAM
* Webcam
* Speaker

Recommended:

* Intel i5/i7
* 8 GB RAM
* HD Webcam

---

## Software Requirements

* Python 3.10+
* OpenCV
* MediaPipe
* NumPy
* SciPy
* Dlib
* Pygame
* VS Code

---

# 6. Use Case Diagram

**Actors:**

* Driver
* Administrator

**Use Cases:**

* Start Application
* Open Camera
* Detect Face
* Detect Eye Closure
* Detect Yawning
* Detect Head Movement
* Trigger Alarm
* View Live Monitoring
* Stop Application

---

# 7. Data Flow Diagram (DFD)

### Level 0

```
Driver
   │
   ▼
Webcam
   │
   ▼
Driver Drowsiness Analyzer
   │
   ├── Face Detection
   ├── Eye Detection
   ├── Yawn Detection
   ├── Head Movement Detection
   │
   ▼
Decision Module
   │
   ├── Normal
   └── Drowsy
            │
            ▼
      Alarm System
```

---

# 8. Input Requirements

* Live webcam video
* Driver facial landmarks
* Eye position
* Mouth position
* Head orientation

---

# 9. Output Requirements

* Live camera display
* Driver status (Alert / Drowsy)
* Eye Aspect Ratio (EAR)
* Mouth Aspect Ratio (MAR)
* Warning notification
* Audio alarm
* FPS counter

---

# 10. Constraints

* Adequate lighting is required.
* The driver's face should remain visible to the camera.
* Performance may decrease with sunglasses, masks, or poor camera quality.
* Stable webcam connection is required.

---

# 11. Future Enhancements

* Mobile application integration
* Cloud-based driver monitoring
* GPS location tracking
* SMS or emergency alerts to fleet managers
* Driver fatigue history and analytics
* AI model improvements for better accuracy
* Night vision camera support
* Voice assistant alerts
* Steering wheel behavior analysis

---

# 12. Conclusion

The **Driver Drowsiness Analyzer** is an AI-powered safety application designed to reduce road accidents by detecting driver fatigue in real time. Using computer vision and facial landmark analysis, it identifies signs such as eye closure, yawning, and head movement, then immediately alerts the driver through an audio warning. The system enhances road safety, supports accident prevention, and can be extended with advanced features for smart transportation and fleet management.
