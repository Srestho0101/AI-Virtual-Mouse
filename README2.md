# AI Virtual Mouse

Control your computer mouse using hand gestures and a webcam.

This project uses **MediaPipe Tasks**, **OpenCV**, and **PyAutoGUI** to detect hand landmarks in real time and perform mouse actions such as cursor movement, clicks, and scrolling.

## Features

* Real-time hand tracking
* Smooth mouse cursor movement
* Left click gesture
* Right click gesture
* Scroll mode gesture
* Hand landmark and skeleton visualization
* Idle mode detection

## Requirements

* Python 3.10+
* Webcam

## Installation

Clone the repository:

```bash
git clone https://github.com/faezehhesam/AI-Virtual-Mouse.git
cd AI-Virtual-Mouse
```

Install dependencies:

```bash
pip install opencv-python mediapipe pyautogui pynput numpy
```

Make sure the following model file exists in the project directory:

```text
hand_landmarker.task
```

## Usage

Run the application:

```bash
python main.py
```

Press **Q** to quit.

## Gestures

| Gesture                                    | Action            |
| ------------------------------------------ | ----------------- |
| Open hand                                  | Idle mode         |
| Thumb close to index finger                | Move mouse cursor |
| Bent index finger                          | Left click        |
| Bent middle finger                         | Right click       |
| Index and middle fingers open and touching | Scroll mode       |

## Project Structure

```text
AI-Virtual-Mouse/
│
├── main.py
├── util.py
├── hand_landmarker.task
├── .gitignore
└── README.md
```

## Technologies

* MediaPipe Tasks
* OpenCV
* PyAutoGUI
* NumPy
* Pynput

## License

This project is intended for educational and learning purposes.
