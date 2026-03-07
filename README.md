# DriveSafe 🚗📱

**DriveSafe** is a proactive mobile application designed to enhance road safety by monitoring vehicle speed in real-time. By utilizing the device's built-in GPS and sensory hardware, DriveSafe actively tracks your current speed and delivers immediate audio-haptic feedback—triggering both a loud alarm and physical vibration—the moment a predefined speed limit is exceeded.

## 🌟 Key Features

* **Real-Time Speed Detection:** Accurately calculates current vehicle speed using mobile GPS and location services.
* **Instant Haptic Alerts:** Triggers the device's vibration motor to physically alert the driver of overspeeding, keeping eyes on the road.
* **Audio Alarms:** Sounds a distinct warning alarm alongside the vibration to ensure the alert is not missed, even in noisy environments.
* **Customizable Speed Limits:** (Optional/Planned) Allows the user to set specific speed thresholds based on local traffic laws or personal safety preferences.
* **Background Monitoring:** Continues to track speed and provide alerts even when the app is running in the background or the screen is off.

## 🛠️ Tech Stack

*(Update this section based on what you used to build it!)*

* **Frontend/Framework:** [e.g., Flutter / React Native / Android Native (Kotlin/Java)]
* **Hardware Integration:**
* Location Services / GPS API (for speed calculation)
* Haptic Feedback / Vibrator API
* Audio / Media Player API



## 🚦 How It Works

1. **Initialize:** The user launches DriveSafe and grants necessary location and notification permissions.
2. **Track:** The app continuously pings the device's GPS hardware to calculate the current speed in real-time (km/h or mph).
3. **Compare:** The current speed is constantly checked against the defined safe speed limit.
4. **Alert:** If the vehicle exceeds the limit, the app instantly triggers the mobile device to vibrate heavily and play a warning alarm.
5. **Normalize:** The alerts cease once the vehicle's speed drops back down to a safe level.

## 🚀 Quick Start Guide

### 1. Clone the Repository

```bash
git clone https://github.com/Parth-1503d/DriveSafe.git
cd DriveSafe

```

### 2. Install Dependencies

*(Add specific installation commands for your framework here, e.g., `flutter pub get` or `npm install`)*

```bash
# Example
npm install

```

### 3. Run the Application

*(Add run commands, e.g., `flutter run` or `npx react-native run-android`)*

```bash
# Example
npx react-native run-android

```

## 📱 Permissions Required

To function correctly, DriveSafe requires the following device permissions:

* `ACCESS_FINE_LOCATION` (Required for accurate speed tracking)
* `ACCESS_BACKGROUND_LOCATION` (Required to monitor speed while screen is off)
* `VIBRATE` (Required for haptic alerts)

---

**Author:** Parth

---
