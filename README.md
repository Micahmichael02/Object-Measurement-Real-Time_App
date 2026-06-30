# Real-Time Object Measurement with OpenCV

![Demo](Thumbnail.gif)

A real-time computer vision application that measures the **width and height of objects in centimeters** using a standard **A4 paper as a reference scale**. Built with Python and OpenCV, it supports both live webcam feed and static image input.

---

## How It Works

1. The camera detects an **A4 sheet of paper** (210 mm × 297 mm) placed in the scene.
2. A **perspective warp** is applied to flatten the paper region into a normalized top-down view.
3. Objects placed on the paper are detected via **contour analysis**.
4. The **Euclidean distance** between corner points is used to compute real-world dimensions, scaled against the known A4 dimensions.
5. Measurements are overlaid on the live feed in centimeters.

---

## Requirements

- Python 3.7+
- OpenCV (`cv2`)
- NumPy

Install dependencies:

```bash
pip install opencv-python numpy
```

---

## Project Structure

```text
Real-Time-Object-Measurement/
├── ObjectMeasurement.py   # Main entry point
├── utlis.py               # Helper functions (contour detection, warping, distance)
├── 1.jpg                  # Sample image for static mode
├── Thumbnail.gif          # Demo preview
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Real-Time-Object-Measurement.git
cd Real-Time-Object-Measurement
```

### 2. Configure the mode

Open [ObjectMeasurement.py](ObjectMeasurement.py) and set the `webcam` flag at the top:

```python
webcam = True   # Use live webcam feed
# webcam = False  # Use a static image (set path = '1.jpg' or your image path)
```

### 3. Run the application

```bash
python ObjectMeasurement.py
```

Two windows will appear:

- **Original** — the raw camera/image frame
- **A4** — the warped and annotated measurement view

Press `q` or close the window to exit.

---

## Configuration

| Variable | Default | Description |
| -------- | ------- | ----------- |
| `webcam` | `True` | Toggle between webcam (`True`) and static image (`False`) |
| `path` | `'1.jpg'` | Path to the static image (used when `webcam = False`) |
| `scale` | `3` | Scaling factor applied to A4 dimensions for the warp canvas |
| `wP` | `210 * scale` | Warped canvas width in pixels (maps to 210 mm) |
| `hP` | `297 * scale` | Warped canvas height in pixels (maps to 297 mm) |

---

## Tips for Best Results

- Place a **flat, well-lit A4 sheet** on a plain, contrasting surface.
- Avoid shadows or wrinkles on the paper — they interfere with contour detection.
- Keep the camera **directly above** the paper for an accurate perspective warp.
- Objects should be **fully inside the A4 area** and have clear rectangular edges.
- A **1080p webcam** produces the most accurate readings.

---

## Key Functions (`utlis.py`)

| Function | Description |
| -------- | ----------- |
| `getContours(img, ...)` | Detects and filters contours by area and number of corner points |
| `reorder(myPoints)` | Reorders four corner points into a consistent top-left → bottom-right order |
| `warpImg(img, points, w, h)` | Applies perspective transform to produce a flat top-down view |
| `findDis(pts1, pts2)` | Computes Euclidean distance between two 2D points |

---

## License

This project is released for educational and personal use. Feel free to fork and build upon it.
