# 🤖 AI Hand Control – Mouse Control via Hand Gestures

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.5+-green.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-2.0+-orange.svg)

Control your computer mouse using **real-time hand gestures** captured from your webcam. This project leverages computer vision and machine learning to map finger movements to mouse actions – no physical mouse needed!

---

## 📖 Table of Contents
- [Overview](#overview)
- [Technologies Used](#technologies-used)
  - [MediaPipe Hand Landmarker](#mediapipe-hand-landmarker)
  - [OpenCV](#opencv)
  - [PyAutoGUI & Pynput](#pyautogui--pynput)
  - [Mathematical Foundations](#mathematical-foundations)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
  - [Pipeline](#pipeline)
  - [Hand Landmark Detection](#hand-landmark-detection)
  - [Coordinate Normalization & Mapping](#coordinate-normalization--mapping)
  - [Gesture Recognition Logic](#gesture-recognition-logic)
  - [Smoothing (Exponential Moving Average)](#smoothing-exponential-moving-average)
  - [Scroll Gesture](#scroll-gesture)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Configuration & Tuning](#configuration--tuning)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Future Improvements](#future-improvements)
- [References & Resources](#references--resources)

---

## Overview

This application turns your webcam into a **mouse controller** using only your hand. It detects your hand, tracks 21 key landmarks (fingertips, knuckles, etc.), and interprets specific poses as mouse actions:

| Gesture | Action |
|---------|--------|
| Index finger curled (alone) | Left click |
| Middle finger curled (alone) | Right click |
| Both index & middle curled | Double click |
| Thumb & index pinched (fingers straight) | Move cursor |
| Index & middle straight, close together | Scroll (vertical) |
| Hand fully open | Idle (no action) |

The system runs on a live video stream with **smooth cursor movement** and **visual feedback** – see your hand skeleton and action labels on screen.

---

## Technologies Used

### MediaPipe Hand Landmarker

[MediaPipe](https://developers.google.com/mediapipe) is a framework for building multimodal applied ML pipelines. The **Hand Landmarker** task detects 21 **3D landmarks** of a hand from a single RGB image or video frame.

- The underlying model is a **convolutional neural network** trained on a large dataset of hand images.
- It outputs **x, y, z** coordinates (in image space) for each landmark – we use only the 2D (x, y) in this project.
- The 21 landmarks are indexed as per the [MediaPipe hand topology](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker):

```
0: Wrist
1–4: Thumb (CMC → MCP → IP → TIP)
5–8: Index finger (MCP → PIP → DIP → TIP)
9–12: Middle finger
13–16: Ring finger
17–20: Pinky
```

- The model runs at ~30 FPS on a modern CPU, making it feasible for real-time interaction.

**Why MediaPipe?**  
It provides a **pre-trained, lightweight** solution that works offline and does not require a GPU, while offering high accuracy and robustness to varying lighting conditions.

### OpenCV

[OpenCV](https://opencv.org/) is used for:
- Capturing video frames from the webcam (`cv2.VideoCapture`).
- Image preprocessing (flipping, color conversion).
- Drawing overlays (hand skeleton, text labels) on the frame.
- Displaying the output window.

### PyAutoGUI & Pynput

- **PyAutoGUI** – Controls the mouse cursor (move, click, scroll). It is cross-platform and simple to use.
- **Pynput** – Used specifically for left/right clicks because it gives more precise control over button events (press/release) and avoids occasional conflicts with PyAutoGUI's click delay.

### Mathematical Foundations

Understanding the math behind gesture recognition is key to customizing the system.

#### 1. Distance Between Two Landmarks

Given two landmarks `A` and `B` (each with `x` and `y` coordinates in normalized [0,1] space), the Euclidean distance is:

```
dist(A, B) = sqrt((A.x - B.x)² + (A.y - B.y)²)
```

We use this to determine:
- **Pinch distance** – how close thumb tip is to index tip (for movement).
- **Fingers‑together** condition (for scroll).

#### 2. Angle at a Joint

To detect whether a finger is **curled** or **straight**, we compute the angle at the knuckle (MCP joint) using three points:

- `p1` – knuckle (e.g., index MCP = landmark 5)  
- `p2` – middle joint (PIP = landmark 6)  
- `p3` – fingertip (TIP = landmark 8)

We form two vectors:
```
v1 = p2 - p1  (from knuckle to middle joint)
v2 = p3 - p2  (from middle joint to tip)
```

The angle **θ** at `p2` is given by the dot product:
```
cos(θ) = (v1 · v2) / (|v1| * |v2|)
θ = arccos(cos(θ))
```

- If **θ > 160°** → finger is **straight** (nearly 180°).
- If **θ < 50°** → finger is **curled** (bent sharply).

*(Note: The actual `util.get_angle()` function in the code computes this angle, but you can implement it yourself using `math.atan2` or `math.acos`.)*

#### 3. Exponential Moving Average (Smoothing)

Raw landmark positions can be jittery due to small tracking errors. We apply **exponential smoothing** to the cursor position:
```
smooth_x = smooth_x + (raw_x - smooth_x) * alpha
smooth_y = smooth_y + (raw_y - smooth_y) * alpha
```

- `alpha` ∈ (0,1) controls the smoothing strength:
  - Higher `alpha` → more responsive, less smoothing.
  - Lower `alpha` → smoother but laggier.
- We use `alpha = 0.25` as a good balance.

This is a form of **low-pass filter** that removes high-frequency noise while keeping the cursor responsive to deliberate movements.

#### 4. Scaling for Reachability (Sensitivity)

When mapping the hand's [0,1] coordinates to the screen, we often cannot reach the edges because the hand occupies only a small portion of the camera frame. We add a **sensitivity multiplier** to amplify small hand movements:
```
scaled_x = (raw_x - 0.5) * sensitivity + 0.5
scaled_y = (raw_y - 0.5) * sensitivity + 0.5
```

- `sensitivity = 1.0` → no scaling.
- `sensitivity > 1.0` → smaller hand motion covers more screen area.
- Values are clamped to [0,1] to avoid going off-screen.

---

## Project Structure

```
.
├── hand_landmarker.task          # MediaPipe model file (download separately)
├── main.py                        # Main application script
├── util.py                        # Helper functions (angle calculation, etc.)
├── requirements.txt              # Python dependencies
└── README.md                     # This documentation
```

**Key dependencies** (see `requirements.txt`):
- opencv-python
- mediapipe
- pyautogui
- pynput
- numpy (implicitly used)

---

## How It Works

### Pipeline

```
Webcam Frame 
↓
Flip horizontally (mirror) 
↓
Convert BGR → RGB 
↓
MediaPipe Hand Landmarker (detect_for_video)
↓
Extract landmarks (21 points) 
↓
Gesture recognition (detect function)
├─ Draw skeleton on frame
├─ Identify gesture
├─ Execute mouse action
└─ Display label
↓
Show output frame
↓
Loop until 'q' pressed
```

### Hand Landmark Detection

- MediaPipe's `HandLandmarker` is configured with `running_mode=VIDEO` and `num_hands=1` for performance.
- Each call to `detect_for_video()` returns a `HandLandmarkerResult` containing the landmarks.
- We use the first detected hand (`result.hand_landmarks[0]`).

### Coordinate Normalization & Mapping

- Landmark coordinates are **normalized** (0 to 1) relative to the image width and height.
- To move the mouse, we convert these to screen pixel coordinates:
```
screen_x = landmark.x * screen_width
screen_y = landmark.y * screen_height
```
- With sensitivity scaling, we first scale the normalized coordinates before conversion.

### Gesture Recognition Logic

The `detect()` function processes each frame:

1. **Idle check** – if the hand is open (angle between thumb, index, and middle > 160°), do nothing and return.
2. **Click gestures** – check curl angles of index and middle fingers:
   - `index_curled = angle(landmark[5], [6], [8]) < 50`
   - `middle_curled = angle(landmark[9], [10], [12]) < 50`
   - Based on these flags, perform left click, right click, or double click.
3. **Move** – if thumb–index distance < 0.08 (pinch), call `move_mouse_smooth()` with the index tip.
4. **Scroll** – handled separately by `scroll_gesture()` (see below).

### Smoothing (Exponential Moving Average)

- Global variables `smooth_x`, `smooth_y` store the filtered cursor position.
- Each frame, the raw target is computed, then updated with the EMA formula.
- This reduces micro‑jumps and makes the cursor feel more natural.

### Scroll Gesture

- Condition: index and middle fingers are **straight** (`angle > 160`) and their tips are **close** (`distance < 0.05`).
- The vertical midpoint `y` of the two fingertips is tracked.
- When `prev_scroll_y` exists, the difference (`y - prev_y`) is used to generate a scroll amount:
```
scroll_amount = -diff * 2000
pyautogui.scroll(int(scroll_amount))
```
- The factor 2000 is a tuning constant; adjust for desired scroll speed.
- `prev_scroll_y` is reset when the gesture ends.

---

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ai-hand-control.git
   cd ai-hand-control
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Download the MediaPipe model**
   - The file `hand_landmarker.task` is required. You can download it from the MediaPipe official repository or use the model provided with the MediaPipe package.
   - Place it in the project root directory.

4. **Check your webcam** – ensure it's connected and working (OpenCV will use index 0 by default).

---

## Usage

Run the main script:
```bash
python main.py
```

- A window titled "AI Hand Control" will open showing your webcam feed with hand skeleton overlays.
- Perform gestures in front of the camera:
  - **Move cursor** – pinch thumb and index (keep both straight).
  - **Click** – curl index (left) or middle (right) finger.
  - **Double click** – curl both index and middle.
  - **Scroll** – hold index and middle straight and close together, then move your hand up/down.
- Press `q` to quit.

---

## Configuration & Tuning

All adjustable constants are near the top of `main.py`:

| Variable | Purpose | Typical Range |
|----------|---------|---------------|
| `alpha` | Smoothing factor | 0.1 – 0.5 (higher = more responsive) |
| `SENSITIVITY` | Cursor reach multiplier | 1.0 – 2.5 (increase to reach edges) |
| `min_hand_detection_confidence` | Detection confidence threshold | 0.5 – 0.9 (higher = fewer false detections) |
| `thumb_index_dist` threshold for move | Pinch distance | 0.05 – 0.12 |
| angle thresholds for curl/straight | Curled: < 50°, Straight: > 160° | Adjust based on your hand morphology |
| scroll diff multiplier | Scroll speed | 1000 – 3000 |

**Live adjustment:**  
You can add keyboard shortcuts (as mentioned in the code comments) to change sensitivity on the fly without restarting.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Webcam not opening | Check camera index in `cv2.VideoCapture(0)`; try `1` if you have multiple cameras. |
| No hand detected | Ensure adequate lighting and a clear background. Lower `min_hand_detection_confidence` to 0.5. |
| Cursor jumps or lags | Reduce `alpha` for more smoothing, or increase `SENSITIVITY` if movement is too slow. |
| Clicks fire unintentionally | Increase the curl angle threshold (e.g., `< 60`). |
| Scroll too fast/slow | Adjust the multiplier (currently 2000). |
| Performance issues | Lower the camera resolution (e.g., `cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)`). |

---

## Contributing

Contributions are welcome! Here are ways you can help:

- Add more gestures – e.g., volume control, zoom, drag‑and‑drop.
- Improve robustness – use hand orientation or depth to filter false positives.
- Optimize performance – use threading or GPU acceleration.
- Write tests – mock the camera for automated testing.

Please follow the existing code style and add comments where necessary. Open an issue or pull request on GitHub.

---

## Future Improvements

- **Drag & Drop** – hold a pinch and move (press + release).
- **Volume control** – use thumb‑index distance to change system volume.
- **Gesture customisation** – let users assign actions to specific poses.
- **Multi‑hand support** – use both hands for advanced controls.
- **On‑screen menu** – show available gestures in a GUI overlay.
- **Machine learning** – train a classifier to distinguish more complex gestures.

---

## References & Resources

- [MediaPipe Hand Landmarker Guide](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker)
- [OpenCV Documentation](https://docs.opencv.org/)
- [PyAutoGUI Documentation](https://pyautogui.readthedocs.io/)
- [Pynput Documentation](https://pynput.readthedocs.io/)

---

## License

This project is licensed under the MIT License – see the LICENSE file for details.
