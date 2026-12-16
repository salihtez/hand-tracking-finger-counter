# Hand Tracking & Finger Counter

A computer vision project: Real-time hand tracking and raised-finger counting with **Python**, **OpenCV** and Google's **MediaPipe Hand Landmarker**.

<p align="center">
  <img src="images/Image_00.png" alt="Demo" width="50%">
</p>

## What it does

- Captures live video from your webcam
- Detects up to two hands and their 21 landmarks (joints)
- Draws the hand skeleton on the video
- Tells whether each hand is **left or right**
- Counts raised fingers using the distance between fingertips and the wrist, so it still works when the hand is rotated

[Watch the demo video](demo/demo.mp4)

## Getting started

1. Clone or download this repository
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `hand_tracking_finger_counter.ipynb` in Jupyter and run the cells from top to bottom.

The Hand Landmarker model (`hand_landmarker.task`) is downloaded automatically on the first run.
Press `q` or `Esc` in the video window to quit.

## How the finger counting works

- **Four fingers:** a finger counts as raised if its tip is farther from the wrist than its middle joint.
- **Thumb:** raised if its tip is farther from the pinky base than its lower joint.

The notebook explains this step by step with pictures, and its "Code Graveyard" section shows an older x/y-comparison approach and why it fails when the hand is rotated.

## Limitations

- Distances are measured in the 2D image plane, so a hand pointing straight at the camera can be miscounted.
- The thumb rule is a simple heuristic.

## Credits

- Hand landmark detection by [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) (Google)
- Video capture and drawing with [OpenCV](https://opencv.org) [](https://pypi.org/project/opencv-python/)
