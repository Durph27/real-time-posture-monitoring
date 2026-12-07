# Real-Time Posture Monitoring

A Python desktop app that uses a webcam to monitor seated posture and remind you when you hunch forward or lean backward for too long. The dashboard shows your live camera feed, pose landmarks, shoulder baseline, and current posture.

## Demo

### Good posture

The green status shows that the current posture is close to the calibrated baseline. The blue horizontal line marks the baseline shoulder height.

![Dashboard showing good posture, pose landmarks, and the shoulder baseline](Documents/demo/good-posture.png)

### Hunched posture alert

When forward hunching persists past the configured delay, the app opens an alert. This screenshot shows the optional screen blur enabled.

![Hunched posture alert over the blurred dashboard](Documents/demo/hunched-posture-alert.png)

### Leaning backward alert

The app shows a separate reminder when it detects sustained backward leaning.

![Leaning backward alert over the blurred dashboard](Documents/demo/leaning-backward-alert.png)

### Reminder settings

Set the delay, enable or disable audio and primary-screen blur, and optionally choose an audio file. When sound is enabled without an audio file, the app uses a repeating system beep.

![Settings dialog showing alert timing, audio, and screen blur options](Documents/demo/reminder-settings.png)

## Getting started

You'll need Python and a webcam. The commands below are for Windows PowerShell. Run them from the repository root.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install opencv-python mediapipe PySide6
.\.venv\Scripts\python.exe application.py
```

The repository includes the MediaPipe model file, `pose_landmarker_full.task`. If the file is missing, the app downloads it when monitoring starts.

## Using the app

1. Face the webcam with your head and both shoulders in view.
2. Sit upright for about three seconds while the app calibrates automatically at startup. Click **Start Monitoring** to restart a stopped session.
3. Use the **Threshold sensitivity** slider to control how much movement the app tolerates. Higher sensitivity flags smaller changes.
4. Open **Settings** to change the reminder delay or enable audio and screen blur. The default delay is five seconds.
5. Click **Recalibrate** if you move your chair or webcam. Use **Hide to Background** to keep monitoring from the system tray, or **Stop Monitoring** to release the camera.

## How detection works

OpenCV captures webcam frames, and MediaPipe Pose Landmarker estimates body landmarks. The app compares shoulder height, nose-to-shoulder distance, shoulder width, and face width against the calibration baseline. A drop in shoulder height or a shorter nose-to-shoulder distance can indicate forward hunching. A reduction in both apparent widths indicates backward leaning. PySide6 handles the dashboard, settings, and reminders.
