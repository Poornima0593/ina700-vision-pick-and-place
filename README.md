# Vision-Guided Robotic Pick-and-Place

A camera looks down at a work sheet, an AI model finds each part and its rotation, and an **ABB industrial robot** picks every part and drops it, correctly turned, into its matching mould pocket.

Final project in the course INA700, M.Sc. AI and Automation, University West, Sweden. Runs on a **Raspberry Pi 4** or a PC with a **Basler** industrial camera, and was demonstrated live in the university's automation lab.

![Live detection: a triangle found, with its position in mm and its angle](docs/images/overlay_live.jpg)

## What it does

One camera frame becomes one command line per part, sent to the robot over TCP:

```text
slot;x;y;z;angle;
```

The position is in millimetres in the robot's work object (`wobjS`), and the angle is folded to the shape's symmetry.

1. **See:** a YOLO oriented-bounding-box (OBB) model detects five shapes (circle, square, hexagon, triangle, star) and their heading.
2. **Measure:** the four corners of a printed marker give a homography that turns every pixel into millimetres in the robot frame.
   - Angles come from the part's own outline, which is far more precise than the bounding box for symmetric shapes.
   - Extra checks reject star or square outlines that were mislabelled, magnetic pins mistaken for parts, and white parts.
3. **Send:** a Python TCP server sends each pick command; the RAPID program on the robot picks the part with a vacuum cup and places it into its pocket.

```
 Basler camera ─► YOLO OBB (ncnn / ONNX) ─► shape check, colour, angle from outline
                                                  │
                     marker homography: pixels ─► mm in wobjS
                                                  │
                 Python TCP server (port 5000) ─► ABB controller (RAPID) ─► pick & place
```

## Measured results

| What | Result |
|------|--------|
| Centre position error (p95, 158 shapes in 54 validation frames) | 2.9–6.3 mm |
| Angle from part outline (synthetic rotations) | 0.5–0.6° |
| Inference on a laptop GPU (warm) | 44–52 ms per frame |
| Coordinate check against the robot | within ±5 mm, also about 200 mm out at the corners |

## Features

- **Browser dashboard** (`scripts/dashboard_web.py`): live view, shape and colour filters, a Pick button.
- **Three operating modes** (`grade_levels/`):
  - pick everything;
  - pick by colour;
  - pick by shape and colour, with retries.

  Each mode is a small subclass of one controller, so the core code stays unchanged.
- **Safe commissioning steps:** offline self-checks, a coordinate check that moves the robot without picking, then one real pick.
- **Angle teaching** (`scripts/teach_angle.py`): teaches each shape's pocket orientation in the cell.
- **Offline test suite:** 14 test files (pytest) that run with no camera and no robot.

## Repository structure

```
├── scripts/             Python tools: calibration, detection pipeline, live pick, dashboards, measuring tools
├── grade_levels/        the three operating modes, built on the dashboard
├── rapid/               ABB RAPID robot program (MainModule.mod)
├── runs/obb/.../weights trained YOLO OBB model: ncnn (default) and ONNX
├── data/                calibration and angle-teaching files, two sample frames
├── tests/               offline pytest suite
└── docs/                full lab runbook and images
```

## How to run

```bash
# 1. Install the CPU build of torch first, then the rest
python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt

# 2. Offline checks: no camera, no robot
python scripts/verify_pos_code.py
python -m pytest tests -q

# 3. Run the full pipeline on the sample frame
python scripts/live_pick.py --image data/captured_frames/calibration_frame.png

# 4. In the cell: calibrate, then pick and send to the robot
python scripts/calibrate.py --live
python scripts/live_pick.py --send
```

`data/calibration.json` and `data/angle_teach.json` are specific to the lab setup, so re-calibrate and re-teach on a new camera or robot. Full step-by-step instructions, troubleshooting and every command-line option are in the [lab runbook](docs/RUNBOOK.md).

## Tech stack

Python · Ultralytics YOLO (OBB) · ncnn / ONNX Runtime · OpenCV · homography calibration · Basler pypylon · Raspberry Pi 4 · ABB RAPID · TCP sockets · pytest
