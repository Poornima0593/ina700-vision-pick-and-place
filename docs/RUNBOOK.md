<!-- markdownlint-disable MD013 -->
# INA700 — working copy, lab-PC guide

> **Note:** this is the full lab runbook from the project. The separate Raspberry Pi guides it mentions (`PI4_QUICKSTART.md`, `PI4_CHEATSHEET.md`, `PI4_README.md`) are not part of this repository. The final setup uses the browser dashboard, `scripts/dashboard_web.py`.

**What this is.** The PC-side runbook adapted to the lab Pi working copy. The archive is
`pi4_working.tar.zip`; extracting it gives the folder `pi4_working.tar` (not a tar file).
The same camera, calibration, offline checks and robot-link tools can be used from a PC.
The default weights are the ncnn export, with ONNX as an alternative. Run from the extracted
folder root; the scripts resolve repository paths from their own location.

**What it produces.** One saved camera frame becomes one line per part:

```text
slot;x;y;z;angle;
```

Millimetres, in `wobjS`, `+x` to the right of the image, `+y` up the image. That line is the whole
product. Everything else in this package exists to prove one of its three steps — **see, measure,
send** — on the machine in front of you, in an order where a mistake costs a printed line instead
of a broken part.

| | |
| --- | --- |
| Package | `pi4_working.tar` — the lab Pi working copy, usable from a PC |
| Scripts | 22 tools plus 14 test files in `scripts\` |
| Live detector | `runs\obb\obb_train\weights\best_ncnn_model\` (default), `best.onnx` (alternative) |
| Offline gate | `scripts\verify_pos_code.py` → `11 of 11 checks passed`, exit 0 |
| Test suite | With shipped teaching: 15 failed, 398 passed, 7 skipped; with teaching moved aside: 413 passed, 7 skipped (§2) |
| Marker | a printed black square, measured with a steel rule: **100.0 mm** |
| Shipped but machine-specific | `data\calibration.json` is a lab-PC reference; `data\angle_teach.json` is lab Pi teaching. Re-calibrate and re-teach on your machine. |

## The whole idea in five sentences

A Basler camera looks down at a printed sheet. Five part shapes lie on it — circle, square,
hexagon, triangle, star — and a black square marker is printed on the sheet too. The marker's four
corners give a homography, which turns every pixel into millimetres in the robot's `wobjS` frame.
An OBB YOLO model finds each part and its heading, the heading is folded to the shape's symmetry,
and each part becomes one text line with its tray slot, position, pick height and angle. A Python
listener sends those lines over TCP; the RAPID program on the robot picks each part and drops it
into a mould pocket.

## How to use this guide

This is a runbook, not a description. Read the section that matches where you are, run it, then
move on. The order below is the order that keeps a bad calibration from becoming a bad pick.

| If you are... | Read | What you get |
| --- | --- | --- |
| at a desk, nothing plugged in yet | §1, then §2, then §3 | a YES/NO answer on whether this install is sane, in about ten minutes |
| in front of the camera and the robot | §5, in the order given | a calibrated frame, a coordinate check, then one real pick |
| debugging something | §9 | the symptom, its cause, and the one-line fix |
| finished for the day | §8 | the seven things to send back, which decide the next fix |
| unsure what a file does | §10 | one line per file, and whether you need it |
| changing the code | §12 | what this working copy changes, and the checks to run |

```text
§1 prerequisites -> §2 install -> §3 desk proofs -> §5.1 calibrate -> §5.2 CheckAll -> §5.3 one pick -> §7 log -> §8 send back
```

Nothing in this guide is optional in the cell.

**Two machines, one page.** Every command block appears twice when the form differs:

- the ```bat block is the **\[Windows\]** form - lab PC, Command Prompt, backslashes,
  `.venv\Scripts\python.exe`;
- the ```bash block under it is the **\[Pi\]** form - Raspberry Pi 4 over SSH, forward slashes,
  `.venv/bin/python` (or `python3`), working folder `~/Documents/pi4`.

A command that is the same on both is printed once and said to be identical. The three Pi guides that
ship next to this file are `PI4_QUICKSTART.md` (setup, step by step), `PI4_CHEATSHEET.md` (commands)
and `PI4_README.md` (explanation and diagnosis); this guide is the PC side of the same package.

## Contents

| Section | What it answers |
| --- | --- |
| [§1 Before you start](#1-before-you-start) | the exact prerequisites, and the two surprises in this package |
| [§2 Install](#2-install-then-prove-it-in-one-line) | CPU torch, requirements, ncnn, pip check and the measured test baseline |
| [§3 Desk proofs](#3-desk-proofs--no-camera-no-robot-about-two-minutes-each) | no camera, no robot: eleven checks, a rehearsal, a timing run, the maths |
| [§4 Sample frame and layout](#4-sample-frame-and-package-layout) | the one image every desk proof uses, and where everything sits |
| [§5 In the cell](#5-in-the-cell-in-this-order) | calibrate this camera, prove the millimetres, one real pick |
| [§6 Robot link](#6-robot-link-pc-side) | the wire format and the three PC-side settings |
| [§7 Log every run](#7-log-every-run) | the table that turns three runs into a diagnosis |
| [§8 What to send back](#8-what-to-send-back) | the evidence, and why each piece matters |
| [§9 Troubleshooting](#9-troubleshooting) | grouped by where the failure lives |
| [§10 What is in here](#10-what-is-in-here) | file by file, and what you can ignore |
| [§11 Every flag](#11-every-flag) | the command line of every tool on one page |
| [§12 What this working copy changes](#12-what-this-working-copy-changes) | default weights, TCP diagnostics and browser tools |
| [§13 Other guides in this folder](#13-other-guides-in-this-folder) | Pi setup, commands and diagnosis |
| Cheat sheet | every command in this guide, in the order you need them |

## Map — which file answers what

Read this instead of opening every guide in the folder. One row per general need.

| You need | Read | Where in it |
| --- | --- | --- |
| Set the Pi up from nothing | PI4_QUICKSTART.md | Steps 1-6, in order |
| Install the Python stack (torch, requirements, ncnn, `pip check`) | PI4_QUICKSTART.md | Step 2, then "If pip says No space left on device" |
| One command, no explanation | PI4_CHEATSHEET.md | Sections 1-3 |
| The dashboard in a browser instead of a window | PI4_README.md | Section 5.9, "Browser dashboards" |
| Start the dashboard from the folder root with one command | PI4_CHEATSHEET.md | Section 2, `./run_dashboard.sh new` |
| Something is broken, or an error message is on screen | PI4_README.md | Section 7, the symptom table |
| Move the archive onto the Pi (pendrive, mail, copy over SSH) | PI4_README.md | Section 4 |
| SSH from the Windows PC (terminal, VS Code, PyCharm) | PI4_README.md | Sections 5.3, 5.5, 5.6 |
| Prove the model meets the 3 s gate | PI4_QUICKSTART.md | Step 3, or PI4_CHEATSHEET.md section 2 |
| Prove the copy arrived intact | PI4_README.md | Section 6 |
| See what was shipped, file by file | PI4_README.md | Sections 1-2 |
| Robot link, TCP errors, `Errno 99` / `Errno 98` | PI4_CHEATSHEET.md | Section 2, then PI4_README.md section 7 |
| Health checks, environment, tests (and the 15-failure baseline) | PI4_CHEATSHEET.md | Section 3 |
| The same material for a PC, no Pi involved | README.md | the lab-PC guide |
| What this working copy changes against the released archive | PI4_README.md | Section 8, "What this working copy changes" |

Rule of thumb: steps live in PI4_QUICKSTART.md, commands in PI4_CHEATSHEET.md, explanation and diagnosis in PI4_README.md.

---

## 1. Before you start

**What this gets you:** you know which hardware this package needs, where to put it, and the two things that surprise people.

Everything the scripts need is installed once, in §2. This section is the checklist that decides
whether §2 can succeed at all — read it before typing an install command, because two of the
failures in §9 are caused by a prerequisite, not by Python.

### 1.1 What you need, in one table

| Need | Version or detail | Why it is needed | How to check it |
| --- | --- | --- | --- |
| Windows | 10 or 11, 64-bit | the pinned `torch` and `pypylon` wheels are Windows-x64 builds | `ver` prints a 64-bit version |
| Python | **3.12 or 3.14**, 64-bit, on `PATH` | built and tested on **3.14.4**; the pins in `requirements.txt` are for that range | `python --version` |
| pip and venv | bundled with Python — nothing to install | every library lives inside `.venv\` | `python -m venv --help` |
| Internet | once, during install only | package installation needs it; robot TCP and browser access use the lab network | offline desk checks work without it |
| Free disk | room for the extracted archive and a virtual environment | install into a writable folder | check the drive before installing |
| Basler camera | USB 3 port, `pypylon` wheel | any live run: `live_pick.py` without `--image`, `basler_live.py`, `dashboard.py --camera` | `scripts\basler_live.py` (§3) |
| Pylon Viewer | optional, and **closed** while a script runs | it holds the camera open, so your script sees zero frames | close it, or `tasklist` for it |
| Robot network | this PC must own the listener address used by RAPID, TCP **5000** | `--send` (§6) | `ipconfig` shows the address |
| Firewall rule | allow `python.exe` on TCP 5000, private profile | without it the link opens on one side only | §6, step 2 |
| RobotStudio | only for `CheckAll` and the place program | §5.2 | not needed for §2 or §3 |
| NVIDIA GPU | not needed for the CPU installation below | measure inference on the actual machine | `scripts\bench_infer.py` |

There is no compiler, no CUDA toolkit and no Visual Studio requirement: every library here ships
as a prebuilt wheel.

### 1.2 Which parts of the package need which hardware

| You want to run | Camera | Robot | Display |
| --- | --- | --- | --- |
| §2 install, `pytest`, §3.1–§3.5 | no | no | no |
| `calibrate.py --live`, `live_pick.py` live, `basler_live.py` | yes | no | no |
| `live_pick.py --send` | yes | yes, listening | no |
| `dashboard.py` | optional (`--folder` reads saved frames) | optional (`--send`) | yes |
| `verify_positions.py` | optional (`--image`) | not moved by the PC | no |

Only the camera and the robot need the cell. Everything in §3 runs on a laptop with nothing
plugged in, which is why §3 comes first.

### 1.3 Installing Python for the first time

If `python --version` already prints 3.12 or 3.14, skip this.

1. Download the 64-bit installer from python.org for 3.12 or 3.14.
2. On the first installer screen tick **Add python.exe to PATH** — without it every command below
   fails with `'python' is not recognized`.
3. Choose **Install Now**, then close and reopen the Command Prompt so it picks up `PATH`.

If typing `python` opens the Microsoft Store instead of running, the Store alias is winning: turn
off *App execution aliases → python.exe* in Windows Settings, or use the full path to the
interpreter for the venv step (`C:\Python314\python.exe -m venv .venv`) — after that, every
command in this guide uses `.venv\Scripts\python.exe` and cannot be affected again.

### 1.4 Machine-specific files and the environment

| File | What ships | What to do on another machine |
| --- | --- | --- |
| `data\calibration.json` | reference calibration measured on the lab-PC camera | run `python scripts\calibrate.py --live` for your camera height and mount |
| `data\angle_teach.json` | lab Pi teaching from 2026-11-01, sign -1 | re-run `teach_angle.py` for your arm and gripper; see §2 for its effect on tests |
| `.venv\` | not shipped | create it in §2 |

Without valid angle teaching the pipeline fails closed: `send_blocked()` / `pick_blocked()`
prevent an untaught pick. Do not trust another machine's calibration or teaching.

### 1.5 Unzip into an empty folder

**What this gets you:** the package extracted into one folder that every later command points at, with nothing on the machine overwritten.
```bat
tar -xf pi4_working.tar.zip
cd pi4_working.tar
```

The same commands are identical on the Pi - run them as written.

`tar` is present on Windows 10 and 11, so this needs no extra tool. In PowerShell the same is
`Expand-Archive pi4_working.tar.zip -DestinationPath .`, in Explorer it is right-click → **Extract
All**.

**Extract into an empty folder, never on top of an older copy.** Two extractions merged into one
folder is the cause of `this folder mixes files from two different zips` and of `AttributeError:
module 'verify_positions' has no attribute 'format_table'`: an old `scripts\*.py` survives next to
a new one and the newest file is not the one that runs.

### 1.6 One warning about folders

Stay inside the package root — the folder that holds `scripts\`, `data\` and `runs\`.
The scripts find the weights, the sample frame and `data\calibration.json` through
`pipeline.REPO_ROOT`, so they work from any current directory — but two things follow your shell,
not the package:

- the `--image data\…` shortcuts in this guide, which are relative paths;
- the artifacts `verify_out\`, `VisionCheck.mod` and `overlay_*.png` (the overlay defaults to
  `data\captured_frames\overlay_<name>.png`), whose paths are relative to where you are standing.

Running `python calibrate.py` from **inside** `scripts\` is different again: the import path
breaks (`ModuleNotFoundError: No module named 'calibrate'`) and the output folders appear under
`scripts\`. Run from the root, always.

---

## 2. Install, then prove it in one line

**What this gets you:** one Python environment is installed and proven, with a known-good pytest baseline to compare against.

**Before the first Pi download**, point pip at the SD card instead of the tmpfs. On the Pi, `/tmp` is a RAM disk of roughly half the RAM, so a large wheel dies with `[Errno 28] No space left on device` even when `df -h /` shows plenty of room. Run `mkdir -p ~/tmp` and `export TMPDIR=~/tmp` in the same shell first; `--no-cache-dir` saves a further copy. The full card is in PI4_QUICKSTART.md, section 2.
In a normal **Command Prompt**, from the extracted folder root:
```bat
cd /d D:\pi4_working.tar
python -m venv .venv
.venv\Scripts\python.exe -m pip install --upgrade pip
.venv\Scripts\python.exe -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m pip install ncnn
.venv\Scripts\python.exe -m pip check
.venv\Scripts\python.exe -c "import torch, ultralytics, cv2, numpy, pypylon; print(torch.__version__, torch.cuda.is_available(), ultralytics.__version__, cv2.__version__)"
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
cd ~/Documents/pi4
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip install ncnn
.venv/bin/python -m pip check
.venv/bin/python -c "import torch, ultralytics, cv2, numpy, pypylon; print(torch.__version__, torch.cuda.is_available(), ultralytics.__version__, cv2.__version__)"
```
Install torch and torchvision from the CPU index **before** requirements, so ultralytics does
not pull in a CUDA stack. `requirements.txt` pins ncnn (`ncnn==1.0.20261020`), so the `-r` line
already installs it; the separate `python -m pip install ncnn` line above is a harmless no-op
kept so an older copy of the file still works. It matters because the default weights are
`best_ncnn_model` and ultralytics' ncnn backend imports the package.
`pip check` should print `No broken requirements found`. A CPU-only install prints `False`
for CUDA; that is expected. Stop on an import error and read §9.1.

Run from the repository root (using the venv interpreter on Windows):
```bat
.venv\Scripts\python.exe -m pytest scripts -q
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
.venv/bin/python -m pytest scripts -q
```
This is the Windows equivalent of `python -m pytest scripts -q` in an active venv.
With the shipped `data/angle_teach.json`, the measured result is **15 failed, 398 passed,
7 skipped**: 5 failures in `scripts/test_live_pick.py`, 7 in `scripts/test_pipeline.py`,
and 3 in `scripts/test_verify_positions.py`. All 15 are angle-sign assertions: the shipped
teaching uses sign -1 while these tests assume the repository default sign.

Moving the teach file aside gives **413 passed, 7 skipped**. This is the **per-machine teach
file, not a code bug**; re-teaching on your own machine writes a new file. To prove the clean
baseline, move `data/angle_teach.json` to `data/angle_teach.json.bak`, run the same command,
and restore it afterwards. Do not discard the real arm's teaching.

---

## 3. Desk proofs — no camera, no robot, about two minutes each

**What this gets you:** five commands either pass or name the exact thing that is broken, before any hardware is involved.

Run these before touching hardware. Each one either prints `PASS`, `of 3`, or `11 of 11`, or it
names the exact thing that is broken — so a failure here is a message, not an investigation.

```bat
.venv\Scripts\python.exe scripts\verify_pos_code.py
.venv\Scripts\python.exe scripts\rehearse_grade1.py
.venv\Scripts\python.exe scripts\bench_infer.py --limit 2
.venv\Scripts\python.exe scripts\calibrate.py data\captured_frames\calibration_frame.png
.venv\Scripts\python.exe scripts\live_pick.py --image data\captured_frames\calibration_frame.png
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
.venv/bin/python scripts/verify_pos_code.py
.venv/bin/python scripts/rehearse_grade1.py
.venv/bin/python scripts/bench_infer.py --limit 2
.venv/bin/python scripts/calibrate.py data/captured_frames/calibration_frame.png
.venv/bin/python scripts/live_pick.py --image data/captured_frames/calibration_frame.png
```

### 3.1 `verify_pos_code.py` — eleven PASS/FAIL checks

**What this gets you:** eleven named checks over the camera, calibration, teach file and robot link, in one screenful.

The important one, and the gate the assignment is graded on. It derives the calibration **from the
frame's own marker** and never reads `data\calibration.json`, so a stale or foreign calibration
file cannot fake a pass.

| Artifact it writes | What it is |
| --- | --- |
| `verify_out\report.txt` | the eleven checks — **send this one back** |
| `verify_out\VisionCheck.mod` | the RAPID module §5.2 uses |
| `verify_out\table.txt` | the millimetre table |
| `verify_out\overlay.png` | the frame with the boxes drawn on it |

It ends with lines like these:

```text
  7  PASS  angle rule              turning: square, hexagon, triangle, star, offset +0.0 deg, 8 rows agree
 11  PASS  overlay                 2448x2048, 8 boxes drawn, never mutates the frame

11 of 11 checks passed
```

| Exit code | Meaning |
| --- | --- |
| `0` | all eleven checks passed |
| `1` | a check failed, and its line names it |
| `2` | the frame would not read at all |

Options: `--image path\to\frame.png` scores your own frame instead of the shipped one;
`--conf 0.10` when a shape is faint; `--out folder` moves the four artifacts.

### 3.2 `rehearse_grade1.py` — the grade-I dry run

**What this gets you:** three shapes sent and read back through a fake pendant, with no robot attached.

Picks the most confident circle, hexagon and triangle from the sample frame, folds each angle,
sends three lines to a **fake pendant** listening on a real loopback socket, and decodes each line
back. This is the whole grade-I path with the robot replaced by a socket.

Ends with:

```text
found 3 of 3 shape(s) | sent 3 | read back intact 3
```

A missing shape prints e.g. `triangle: not in this frame` and exits 1 — that means the frame is
wrong, not the code. `--shapes` changes which three it rehearses; `--host`/`--port` move the fake
pendant.

### 3.3 `bench_infer.py` — inference time against the 3 s gate

**What this gets you:** a per-frame inference time and a verdict against the 3000 ms exam gate.

Prints mean, p50 and p95 inference time. The **3 s gate applies to inference alone**, not to a
whole pick cycle.

Over budget prints `OVER THE GATE … nothing stopped` and the run still exits 0. That is
deliberate: a measurement that aborts measures nothing.

| Where | Warm inference (historical laptop measurements) |
| --- | --- |
| dev laptop, GPU | 44–52 ms (first call ≈19 s of model load) |
| laptop, CPU only | 16.6–18.2 s per frame |

Use the shipped default ncnn directory, which this tree accepts directly:
```bat
.venv\Scripts\python.exe scripts\bench_infer.py --model runs\obb\obb_train\weights\best_ncnn_model --limit 3
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
.venv/bin/python scripts/bench_infer.py --model runs/obb/obb_train/weights/best_ncnn_model --limit 3
```
The ONNX alternative is `runs\obb\obb_train\weights\best.onnx`. The historical laptop
CPU-only measurement above used `.pt` weights; anything above 3 s on the Pi is a **blocker**,
not a warning, even though the benchmark still exits 0.

`--repeat 5` averages five passes per frame; `--frames folder` scores your own folder.

### 3.4 `calibrate.py` on the sample frame — the maths, printed

**What this gets you:** the calibration maths shown on a frame whose answer you already know.

This is the only desk proof that turns pixels into millimetres, and it is also what makes §3.5
possible: it writes `data\calibration.json`, and `live_pick.py` reads that file.

On the shipped frame it must print exactly this:

```text
marker id     0, 100.00 mm
centre px     (1304.51, 1083.53)
sides px      [455.46, 454.27, 463.96, 452.12]
mm_per_px     0.219081  (scalar method, for comparison)
rotation      +1.238 deg
trapezoid     2.6% spread, removed by the homography
frame         1 quarter turn(s) removed, so +x = image right and +y = image up
```

**What must match:** the seven lines above, digit for digit, because they describe a fixed PNG.
If `marker id` reads anything other than `0, 100.00 mm`, the marker detection failed and nothing
downstream is trustworthy.

**What may drift:** nothing on this frame. Per-part positions in §3.5 can move a millimetre and
confidences about 0.1 between library versions; that is a version, not a fault.

**Guard:** nothing may sit on top of the marker. A covered marker returns zero detections, and
then the failure looks like a camera problem when it is a staging problem.

`--marker-mm 100` states the printed size explicitly; `--out path` writes the file elsewhere.
`live_pick.py --scalar` selects the older scalar mapper; calibration itself has no `--scalar` flag.

### 3.5 `live_pick.py --image …` — the same maths, end to end

**What this gets you:** the exact robot line this package would send, printed and not transmitted.

The fifth command in the block above walks the whole chain: frame in, one command line per shape
out, nothing sent anywhere. It needs the `data\calibration.json` that §3.4 just wrote.

```text
frame        data\captured_frames\calibration_frame.png (2448x2048)
calibration  …\data\calibration.json  method homography
marker       centre (1304.51, 1083.53) px, mm_per_px 0.219081, trapezoid 2.6%, rotation +1.238 deg
frame axes   image right -> ( +21.8,   -0.0) mm   image down  -> (  +0.4,  -22.4) mm  (+x right, +y up is the documented frame)
angle        offset +0.0 deg   turning: square, hexagon, triangle, star   (every other shape sends 0)
```

Then one row per part, nearest the marker first:

```text
star     0.84  (    99.8,     -4.9) mm  r    99.9  angle   -2.99 ->   -2.99  |  5;99.8;-4.9;10.0;-3.0
circle   0.84  (   -10.8,    117.5) mm  r   118.0  angle  -21.34 ->    0.00  |  1;-10.8;117.5;10.0;0.0
triangle 0.82  (   -17.3,   -122.7) mm  r   123.9  angle  314.82 ->  -45.18  |  4;-17.3;-122.7;10.0;-45.2
```

Eight rows in total on this frame. **Read four things:**

| Line | Must be |
| --- | --- |
| `frame axes` | right → about `(+22, 0)`, down → about `(0, -22)` — image right is `+x`, image up is `+y` |
| row count | 8 — one per part, no more, no fewer |
| `;10.0;` | in every line: the pick height. If a row shows another number, `PICK_Z_MM` moved |
| `angle` | a real number folded to the shape symmetry (circle `0.0`). A `-` instead means the pixels could not be read and the box angle was used |

Positions may differ by a millimetre and confidences by about 0.1 between library versions.
The example angles were measured on 2026-10-30; the shipped lab Pi teaching can change their
sign and offsets. Check your own teaching before changing the angle rule.

`--no-overlay` writes no image; the default writes `data\captured_frames\overlay_<name>.png`.

### 3.6 What the angle can and cannot do

**What this gets you:** you know how far the reported angle can be trusted, per shape, before it reaches the pocket.

Measured with `measure_accuracy.py` (54 val frames, 158 matched shapes): folded angle error p95 is
square **5.5°**, hexagon **28.0°**, triangle **55.3°**, star **30.9°**, circle 0°; centre error p95
is 2.9–6.3 mm.

**As boxes, only the square carries a usable heading.** The other three are near their symmetry
limit: their box angle is folded mod 90, and 120 or 72 does not divide 90. Their heading now comes
from the part's own contour instead — `pipeline.ANGLE_SOURCE` is `square: "box"`,
`hexagon`/`triangle`/`star`: `"outline"`, `circle: None` — which measures **0.5–0.6°** on
synthetic rotations. All shapes but the circle turn the robot.

Two knobs are taught in the cell, never computed here: `pipeline.ANGLE_SIGN` (+1.0, the handedness
of the wrist's `\Rz`) and `pipeline.SHAPE_OFFSET_DEG` (a per-shape pocket reference). The rule that
separates them: a constant error at every heading belongs in `SHAPE_OFFSET_DEG`; an error that
grows with the heading belongs in `ANGLE_SIGN`.

The turn is applied **once, at the pick**. `PROC PlaceAt(robtarget pTarget)` takes no angle,
because the cup was already turned before the part was gripped; repeating it lands every part a
second turn past the pocket.

`pocket.py` prints what a pocket accepts at a given clearance:

| Clearance | Square | Hexagon | Triangle | Star |
| --- | --- | --- | --- | --- |
| 0.5 mm | 1.6° | 2.3° | 1.3° | 0.9° |
| 1 mm | 3.3° | 4.9° | 2.6° | 2.0° |
| 2 mm | 6.9° | 11.0° | 5.4° | 4.0° |

Every turning shape needs a taught heading; the pocket absorbs only a small residue.

---

## 4. Sample frame and package layout

**What this gets you:** you can find any file in the package and know why it is there.

### 4.1 The one frame every desk proof uses

`data\captured_frames\calibration_frame.png` — 2448×2048, one marker plus all five shapes. Every
command in §3 runs on it, so you can rehearse the whole desk check with no camera in the room.

`overlay_calibration_frame.png` is written next to it by `live_pick.py` and shows which corner
became which number. Check it against the real sheet before trusting any row in the cell.

### 4.2 Where everything sits

There is **no `best.pt`** in this folder. The default weights resolve to `runs/obb/obb_train/weights/best_ncnn_model`; `best.onnx` and a `best.pt` are used only as fallbacks when they happen to exist.
| Path | What it holds |
| --- | --- |
| `README.md` | this file |
| `requirements.txt` | pinned libraries including `ncnn`; install CPU torch first (§2) |
| `pytest.ini` | keeps pytest out of `data\`, `dist\`, `runs\` and hidden folders |
| `scripts\` | 22 tools plus 14 test files, in one flat folder |
| `rapid\` | controller-side RAPID modules, including `updated_robo.mod`, `mainmodule_working.mod` and generated `VisionCheck.mod` |
| `data\captured_frames\` | the sample frame, and any frame you save |
| `runs\obb\obb_train\weights\` | `best_ncnn_model\` (default) and `best.onnx` (alternative) |
| `verify_out\` | created by `verify_pos_code.py`; safe to delete |
| `.venv\` | created by §2; never ships, never needed by anyone else |

**One rule**: the folder you extract is the folder you run from. Copying single files between PCs
is how the lab ran an old `camera.py` twice (§12).

---

## 5. In the cell, in this order

**What this gets you:** a calibrated camera, proven millimetres, and one real pick - in the order that keeps a mistake cheap.

Three steps, strictly in order: calibrate the camera, prove the millimetres with the robot, then
pick once. Skipping step two does not save time; it moves the error into a pick.

### 5.1 Calibrate this camera

**What this gets you:** this camera, at this height, produces millimetres you can prove.

**Before you run it:** the marker must be flat, whole, in view, at the same height as the parts,
taped down, and with nothing lying on top of it.

Leave it taped. `wobjS` is taught at the marker centre, so moving the marker moves the origin of
every coordinate — including ones you already checked.

```bat
.venv\Scripts\python.exe scripts\calibrate.py --live
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
.venv/bin/python scripts/calibrate.py --live
```

`--live` grabs a frame and looks for the marker in it. If it is not found it takes another, up to
10 frames (`LIVE_ATTEMPTS = 10` in `scripts/calibrate.py`), printing `attempt 2/10: no marker,
retrying`. There is no key press and no preview, so the staging has to be right before you press
Enter. If all 10 miss it prints `no marker in 10 frames - last frame saved as calib_fail.png` and
exits 1.

Accept the run only if all four of these hold:

| Line | Acceptable |
| --- | --- |
| `marker id` | `0, 100.00 mm` — the black square as ruled, never the file's nominal size |
| `sides px` | four sides within about 1% (a couple of percent is perspective, not error) |
| `trapezoid` | under 5% (2.6% in good sessions, 4.0% in the first one) |
| `frame` | `1 quarter turn(s) removed, so +x = image right and +y = image up` |

It writes `data\calibration.json` and prints the absolute path. Re-run it whenever the camera
moves, the sheet is replaced, or the print is re-cut: a calibration is valid for one camera in one
position, and **never copy that file between PCs**.

If it refuses with `no frame_upright`, or `frame axes` shows right → `(0, +21)`, the file is older
than this package. Regenerate it.

**The tape-measure check.** Put one part 100 mm right of the marker centre and 50 mm above it:
that row must read `(100, 50)` within ±5 mm. Repeat about 200 mm out at a corner; the homography
stays within ~5 mm there. `--scalar` is the method that drifts, and the gap between the two runs is
exactly what the homography buys you.

### 5.2 Prove the millimetres with the robot — nothing is picked

**What this gets you:** the printed coordinate is confirmed against the arm without moving to a pick.

```bat
.venv\Scripts\python.exe scripts\verify_positions.py --image data\captured_frames\calibration_frame.png
.venv\Scripts\python.exe scripts\verify_positions.py
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
.venv/bin/python scripts/verify_positions.py --image data/captured_frames/calibration_frame.png
.venv/bin/python scripts/verify_positions.py
```

The first uses the saved frame, the second grabs one live frame. Both print the millimetre table
(slot, x, y, z, angle, confidence, radius, wire line) and write **`VisionCheck.mod`** at the package
root.

In RobotStudio:

1. **Add Existing Module** into the *same task* as the pick-and-place program (`rapid\updated_robo.mod`,
   or `rapid\mainmodule_working.mod` on the lab's own taught data). It uses `wobjS`, `toolss` and the
   pick frame `oPick`/`cnfPick`/`ejPick` and declares none of them, so it will not compile anywhere
   else. Add it **before** removing `MainModule`, or it has nowhere to get `wobjS` from.
2. Run **`CheckAll`**: each point hovers 50 mm above, drops to 10 mm, waits 2 s, lifts.
3. **Watch the cup.** It must come down on the part the table names.

The vacuum is never set, so a wrong coordinate costs a hop, not a crash.

Options: `--safe-z 80` for a taller travel, `--no-rapid` for the table only, `--rapid name.mod` to
write the module somewhere else. If the gripper cannot rotate at all, replace the two-line
`pTarget := RelTool([[nX, nY, nPartZ], oPick, cnfPick, ejPick], 0, 0, 0 \Rz:=nAng);` assignment in
`CheckPoint` with `pTarget := [[nX, nY, nPartZ], oPick, cnfPick, ejPick];`. That skips only the
rotation; deleting the statement would leave the hover target above the part, so the check would
never come down.

The module is generated, never edited. Re-run the tool after anything moves.

### 5.3 One real pick, then three

**What this gets you:** one safe pick, then a repeatable cycle.

```bat
.venv\Scripts\python.exe scripts\live_pick.py
.venv\Scripts\python.exe scripts\live_pick.py --send --host <this-pc-ip>
.venv\Scripts\python.exe scripts\dashboard.py --camera --send --host <this-pc-ip> --record
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
.venv/bin/python scripts/live_pick.py
.venv/bin/python scripts/live_pick.py --send --host <this-pi-ip>
.venv/bin/python scripts/dashboard.py --camera --send --host <this-pi-ip> --record
```

The first line is the whole safety net: it looks and prints, and moves nothing. `--send` pushes one
frame's rows and exits; the robot then takes one line per yellow-button press.

`--record` makes the **Save frame** button write the picture at full 2448×2048 into
`data\captured_frames`. Press it once per part worth keeping; nothing is captured otherwise.

**Rules for the first pick.** One part on the sheet. The line read out loud before it is sent. The
yellow button as the only trigger. A hand near the e-stop.

The robot picks at `[[x, y, z], oPick, cnfPick, ejPick]` in `wobjS` and applies `+angle` with
`RelTool` — rotation happens at the pick, not above the place slot.

---

### 5.4 Browser dashboards

**What this gets you:** the same live view and picks from a browser, on the PC or on a phone on the same network.

The browser dashboard works without a desktop on the camera machine. From that machine's
repository root, run:
```bat
python scripts\dashboard_web.py --camera --send --host <listener-address>
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
python3 scripts/dashboard_web.py --camera --send --host <listener-address>
```
Open `http://<camera-machine-address>:8080` in the PC browser. `--host` must be an address
owned by the camera machine on the robot network, not a remote robot address. Start this
first, then the RAPID program within 30 s. When the camera machine is a headless Pi, this
is the route to use over SSH; see PI4_QUICKSTART.md for the Pi setup.

For a view-only page that never sends anything to the robot:
```bat
python scripts\web_view.py
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
python3 scripts/web_view.py
```
Open the same browser address. Stop other camera programs before starting either page.
**Warning:** only one program can open the camera; anyone who can reach the dashboard page
can press Pick, so keep it on the lab network.

---

## 6. Robot link (PC side)

**What this gets you:** you know the wire format and the three settings that decide whether anything arrives.

The robot is the **client**: RAPID does `SocketReceive \Str:=… \Time:=WAIT_MAX`
against the PC, then parses one line.

```text
3;123.4;-45.6;10.0;30.0
```

| Field | Meaning |
| --- | --- |
| `slot` | 1 circle, 2 square, 3 hexagon, 4 triangle, 5 star — **tray** order, not the model's class order |
| `x, y` | mm in `wobjS`, offsets from the **marker centre**; `+x` image right, `+y` image up |
| `z` | always `10.0`: every part stands 10 mm tall and the height is measured from the sheet, so it is not counted twice. For a gripper offset change `PICK_Z_MM` in `scripts\pipeline.py`, never the RAPID |
| `angle` | degrees for `wobjD`; the robot applies `+angle` at the pick with `RelTool`. Advisory: a wrong angle must not jam the part; the pocket absorbs only small residual errors |

**Three settings on the PC side.**

1. **Address.** `--host` selects the address this PC binds. Use an address owned by this PC
   on the robot subnet and configure the RAPID client to connect to it on port 5000.
   The examples use `<this-pc-ip>`; adapt them to your cell - the address is the machine that
   listens, never the robot's own `192.168.125.2`. The standalone
   `robot_server.py` demo hardcodes `192.168.125.205`, so edit that address before using
   it on a PC that does not own it.
2. **Firewall.** Allow **port 5000** through Windows Defender Firewall for `python.exe`, on the
   private profile.
3. **Trigger.** One trigger per cycle, no acknowledgement: `WaitDI diYellowBtn, 0; WaitDI diYellowBtn, 1;`
   before `READY`. `live_pick.py --send` pushes **every** row in one burst, so four parts = four
   presses; a press after the burst sends nothing, because the PC has exited. **Jogging never
   connects** — the running program does, once, at `RobotAsClientConnect`.

**One parser detail.** `SocketReceive \Str` may keep the newline, so the RAPID side trims the last
field before `StrToVal`.

**The axis test — do this before sending anything.** Jog `wobjS +X` about 20 mm and watch the camera
view: the cup must move toward the **right of the image**. If it moves down, the code is right and
the robot's `+x` is not. Write that down; it gets flipped once in code, never by re-taping the
marker.

**Still only the cell can answer:** whether the first pick lands on its part, whether the
gripper rotates correctly, the sign of the wrist correction, and where the robot turns
between pick and place. Record these alongside the §8 evidence.

---

## 7. Log every run

**What this gets you:** a row per run that turns three runs into a diagnosis.

Three rows are enough to diagnose almost anything.

| run | shape | printed x | printed y | printed angle | tape (x, y) | what the robot did |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |

| Pattern | Diagnosis |
| --- | --- |
| a constant error in every run | an origin problem |
| error growing with distance | scale or frame-rotation problem; compare radius and bearing separately |
| errors that flip sign | an axis problem |

**Grade I is done when** 3 parts are identified, 3 picks are sent, and **at least 2 of 3 land in
the pocket with the right orientation** — the robot turns every shape but the circle, and the pocket absorbs only small residual errors.

Grade II adds 3 parts per cycle, colour, and the printed ≤3 s inference. Not this trip.

---

## 8. What to send back

**What this gets you:** you know exactly which seven pieces of evidence to hand over, and why each one matters.

1. the whole `calibrate.py` printout (marker id, sides, `mm_per_px`, rotation, trapezoid, `frame`);
2. the `frame axes` line from `live_pick.py`;
3. the tape-measure pairs — near and far, §5.1;
4. the `+X` jog result: right, down, or something else;
5. the §7 table, plus anything the pendant printed;
6. `VisionCheck.mod`, and for each point whether the cup came down on the named part;
7. two caliper readings per pocket — the wall-to-part gap and the mouth — because the photos have
   no scale, so the clearance in `pocket.py` is the one number the camera cannot supply.

Items 3, 4 and 7 cannot be reproduced from a laptop; they are why the trip is worth making.

---

## 9. Troubleshooting

**What this gets you:** the symptom you are looking at maps to one cause and one fix.

Find your message in the group that matches where the failure lives. Every row is one cause and
one fix; none of them requires reading the code.

### 9.1 Install, interpreter and paths

| Symptom | Cause / fix |
| --- | --- |
| `'python' is not recognized` or the Microsoft Store opens | Python is not on `PATH`, or the Store alias wins — see §1.3 |
| `pip` sits at `(from versions: none)` or times out on every file | no internet, or a corporate proxy: `pip --proxy http://host:port install …`; install is the only step that needs the network |
| `Activate.ps1 cannot be loaded because running scripts is disabled` | you do not need to activate anything — call `.venv\Scripts\python.exe` directly, as every command here does |
| `ModuleNotFoundError: No module named 'calibrate'` (or `pipeline`) | you ran `python calibrate.py` from inside `scripts\` — run `python scripts\calibrate.py` from the package root |
| `no calibration at …\data\calibration.json …` | expected on a fresh PC — run `scripts\calibrate.py` (§5.1). The path shown is the package folder, where the file is looked for |
| `this folder mixes files from two different zips` | two extractions merged, so `verify_positions.py` is older than `verify_pos_code.py` — extract the newest zip into an empty folder |
| `AttributeError: module 'verify_positions' has no attribute 'format_table'` | same thing, older package — re-extract |
| `calibration JSON has no "frame_upright": true` | older calibration file — regenerate with this package |
| `ImportError` mentioning `socket`, `torch`, `types` or `json` | a file named `socket.py` / `types.py` / `json.py` sits in the package root — remove it |
| `SKIPPED … no display for Tk` | headless session — the GUI tests need a desktop |
| `No usable temporary directory` | `%TEMP%` is unset or read-only — point `TEMP` at a writable folder before running pytest |
| `TypeError: ConfigurationEventHandler.__disown__()` | an old `camera.py` that registers a pypylon handler class — copy the current `scripts\camera.py` |
| PowerShell: `can't open file '…calibrate.py --help'` | a parenthesised path plus argument was passed as one string — build the path into a variable first, or use `cmd /c` |

### 9.2 Camera and frames

| Symptom | Cause / fix |
| --- | --- |
| `no shapes found - move the camera or lower --conf` | nothing was detected; nothing is sent — lights on, `--conf 0.10`, read the overlay |
| `no marker in …` | marker cropped or glared — reframe, kill reflections, check focus. Size alone is not the gate: a downscale test of the reference frame still decoded at a 40 px side |
| zero shapes though parts are visible | a part is **on** the marker, or the frame is a tight crop (a 424×420 crop of a 2048×2448 frame finds nothing at conf 0.10) |
| `No Basler camera detected` | no camera, wrong USB port, or Pylon Viewer is holding it — close Pylon Viewer, check the cable, run `scripts\basler_live.py` |
| `RuntimeError: No Basler camera detected` from `yolo_obb.py` | same, and it only reads `SOURCE = "basler"` at the top of the file — plug the camera in, or change `SOURCE` |
| camera opens but returns no frames | Pylon Viewer still open, or the wrong camera index |
| `frame axes` shows right → `(0, +21)` | quarter-turned frame from an old file — regenerate (§5.1), then re-check the jog |

### 9.3 Calibration, coordinates and the robot

| Symptom | Cause / fix |
| --- | --- |
| `OSError: [WinError 10049]` on `--send` or `robot_server.py` | the address is not on this PC's adapters — `ipconfig`, use this PC's address on the robot subnet; `robot_server.py` hardcodes `192.168.125.205` |
| `not sent  no connection within 30.0 s` | the listener bound but nothing connected — no RAPID client, start order wrong, or port 5000 blocked. Start the listener first, then the RAPID program; allow `python.exe` on port 5000 |
| `sent 4;…` lines appear but the robot never moves | the program is not waiting, or the safe-area test rejected the row — check `nX/nY/nZ` against `-200..200` and `0..40`; the pendant shows `Position outside safe area - ignored` |
| only 3 rows where 5 parts lie on the sheet | not all parts in frame, or the marker is covered — `--conf 0.10`, read the overlay, keep the marker flat and clear |
| the cup stops a constant N mm **above** every part | the taught pick frame carries a z (it must be the sheet, z = 0), or the TCP is taught above the cup lip — raise `PICK_Z_MM` by that N |
| the cup presses **into** every part | `nPickDepth` is negative; with `z = 10.0` it must be `0` |
| every x and y swapped, or every y sign wrong | axis problem, not a model problem — do the `+X` jog (§6) before sending anything |
| `CheckAll` runs but the cup is never over a part | `wobjS` origin is not the marker centre (re-teach `wobjS`), or `wobjS` predates a marker move |
| `CheckAll` will not compile: unknown `wobjS` / `oPick` | `VisionCheck.mod` went into a different task — add it to the task that holds the pick-and-place program |
| a shape lands turned by the wrong amount every time | `ANGLE_SIGN` vs `SHAPE_OFFSET_DEG` mixed up — two picks of one shape: same error twice ⇒ per-shape offset, error doubles ⇒ sign |
| the part turns on approach but is straight in the pocket | the pick move has no `\Rz:=nAng`, or two moves carry the turn — the pick is the only move that turns |
| a `-` in the angle column | the part's pixels could not be read, so the box angle was used — light the sheet; a shadowed crop reads black, a blown-out one reads white |

### 9.4 Speed, exports and artifacts

| Symptom | Cause / fix |
| --- | --- |
| `OVER THE GATE … nothing stopped` from `bench_infer.py` | the measurement worked and the machine is slower than 3 s inference — record the number; it is a blocker on the Pi, even though the script exits 0 |
| `No registered plugin EP device found for 'CUDAExecutionProvider'` | harmless — ONNX Runtime falls back to CPU |
| TensorRT / OpenVINO errors | not installed by design — NCNN and ONNX are the supported exports |
| `verify_out\` or `overlay_*.png` landed in an odd place | those artifacts follow your shell, not the package — run from the package root |
| the table looks stale after an edit | old `scripts\*.py` still on disk — `findstr /n "ANGLE_SIGN" scripts\pipeline.py` (two lines), then `python -m pytest -q` (see §2) |
| `yolo_obb.py` starts a download | you overrode `--model` / `MODEL_PATH` with a bare name, so Ultralytics fetches it instead of using the shipped weights |

If the fault is not listed, save the exact message and the run evidence from §8.

---

## 10. What is in here

**What this gets you:** every file has a one-line purpose, and you know which ones you can ignore.

### 10.1 The tools you run, in the order you meet them

| Path | What it is |
| --- | --- |
| `scripts\verify_pos_code.py` | **eleven PASS/FAIL checks, no camera, no robot** (§3.1) |
| `scripts\rehearse_grade1.py` | grade-I dry run with a fake pendant on a loopback socket |
| `scripts\bench_infer.py` | per-frame inference ms against the 3 s gate; over budget warns, never stops |
| `scripts\calibrate.py` | marker calibration: four ArUco corners → homography in mm, millimetre frame, symmetry folds, `calibration.json` |
| `scripts\verify_positions.py` | **the coordinate check**: mm table plus `VisionCheck.mod`; moves the cup, never picks |
| `scripts\live_pick.py` | **the lab tool**: one frame → one command line per shape, nearest-to-marker first; prints, never guesses; `--send` talks to the robot |
| `scripts\dashboard_web.py` | browser dashboard, including Pick; see §5.4 |
| `scripts\web_view.py` | view-only browser page; never sends to the robot |
| `scripts\dashboard_new.py` | newer Tk dashboard |
| `scripts\dashboard.py` | Tk screen: rows, shape and colour filters, worker threads, real calibration, `--camera`, `--send`, `--record` |

### 10.2 The measuring and hardware tools

| Path | What it is |
| --- | --- |
| `scripts\measure_accuracy.py` | centre and folded-angle error per shape against the val labels |
| `scripts\pocket.py` | the rotation window a pocket accepts, and the chamfer each measured error would need |
| `scripts\basler_live.py` | preview and save frames from the Basler |
| `scripts\yolo_obb.py` | ad-hoc detection demo; `SOURCE` at the top chooses Basler, webcam, file or folder |
| `scripts\robot_server.py` | minimal TCP server demo — a robot-side client can connect in; hardcodes `192.168.125.205:5000` |

### 10.3 The supporting code

| Path | What it is |
| --- | --- |
| `scripts\pipeline.py` | hardware-free core: `Detection`, `FrameSource`, `ShapeDetector`, `Transport`/`TcpTransport`, `PickCommand`, `PickCycle`, `colour_of`, `pick_angle`, `refine` |
| `scripts\camera.py` | Basler `FrameSource` used by `--camera` |
| `scripts\test_*.py` | the offline tests (see §2 for the teaching-dependent baseline), one file per tool |

### 10.4 Training and data (not needed on the lab PC)

| Path | What it is |
| --- | --- |
| `scripts\prepare_dataset.py` | build `data\dataset\` from the annotated folders |
| `scripts\optimized_anno_img.py` | the annotator that produced those labels |
| `rapid\` | controller-side RAPID modules, including `updated_robo.mod`, `mainmodule_working.mod` and generated `VisionCheck.mod` |
| `runs\obb\obb_train\weights\` | `best_ncnn_model\` (default) and `best.onnx` (alternative) |

---

## 11. Every flag

**What this gets you:** any flag of any tool, on one page, without opening the source.

| Script | Flags |
| --- | --- |
| `calibrate.py` | `[image]` `--live` `--marker-mm` `--id` `--out` |
| `live_pick.py` | `--image` `--calibration` `--conf` `--model` `--scalar` `--angle-offset` `--overlay` `--no-overlay` `--send` `--host` `--port` `--allow-fallback` (risky: with `--send` it also sends angled parts whose template fit failed, so their angle is unverified) |
| `verify_positions.py` | `--image` `--calibration` `--model` `--conf` `--safe-z` `--rapid` `--no-rapid` `--angle-offset` `--overlay` `--no-overlay` |
| `verify_pos_code.py` | `--image` `--model` `--conf` `--out` |
| `dashboard_web.py` | `--web-port` `--send` `--host` `--port` `--camera` `--folder` `--record` `--angle-offset` `--model` `--imgsz` |
| `web_view.py` | `--port` `--raw` `--model` `--conf` |
| `dashboard.py` | `--send` `--host` `--port` `--camera` `--folder` `--record` `--angle-offset` |
| `bench_infer.py` | `--model` `--frames` `--limit` `--repeat` `--budget-ms` |
| `rehearse_grade1.py` | `--image` `--model` `--conf` `--shapes` `--host` `--port` `--timeout` |
| `measure_accuracy.py` | `--model` `--labels` `--images` `--calibration` `--conf` `--max-px` `--limit` `--pocket-deg` |
| `pocket.py` | `--size-mm` `--gap-mm` `--chamfer-mm` `--clearance-mm` `--error-deg` |

`--angle-offset` is a *taught* number, not a derived one: it is the last degree of error a square in
the square pocket reports, and it is applied before the symmetry fold. `ANGLE_SIGN` and
`SHAPE_OFFSET_DEG` in `scripts\pipeline.py` are the other two knobs, and §3.6 says which symptom
belongs to which.

### 11.1 The tools with no flags

`basler_live.py`, `yolo_obb.py`, `robot_server.py`, `camera.py` and `pipeline.py` take no arguments.
`prepare_dataset.py` and `optimized_anno_img.py` use paths set at the top of their files;
the dataset is not shipped here.

### 11.2 The suite

**What this gets you:** the shipped tests run against your own install, so the failures you see are the known ones and not your machine.
```bat
.venv\Scripts\python.exe -m pytest -q
.venv\Scripts\python.exe -m pytest -q -k angle
.venv\Scripts\python.exe -m pytest -q --lf
```

**\[Pi\]** the same commands over SSH, from `~/Documents/pi4`:

```bash
.venv/bin/python -m pytest -q
.venv/bin/python -m pytest -q -k angle
.venv/bin/python -m pytest -q --lf
```

From the package root. Running pytest inside `scripts\` also works for the suite, but the CLIs then
look for `scripts\data\…`; the code walks up one level, and `REPO_ROOT` in `scripts\pipeline.py` is
where that decision lives.

---

## 12. What this working copy changes

**What this gets you:** you know what differs from the upstream package and which checks to re-run.

This is the lab Pi's working tree, not the old PC release. The pipeline already chooses
`best_ncnn_model` by default and reports friendly TCP bind errors (including `Errno 99`
when an address is not on the listener machine). `dashboard_web.py` and `web_view.py` add
browser access. Calibration and angle teaching ship as machine-specific references;
the angle teaching explains the measured test results in §2.

Use §3's offline checks and rehearsal to verify the copy, then measure inference on the
actual machine. Do not infer a successful install from an old release's test count.

---

## 13. Other guides in this folder

**What this gets you:** you know which of the four guides answers what, and when to switch.

| File | What it answers |
| --- | --- |
| `PI4_QUICKSTART.md` | Pi setup, installation, inference gate, calibration and measured tests |
| `PI4_README.md` | Pi deployment, browser access and troubleshooting |
| `PI4_CHEATSHEET.md` | Pi commands, robot link and health checks |
| `README.md` | full PC-side runbook |
| `README_lean_lab_pc.md` | companion PC-side runbook |

---

## Cheat sheet

Every command in this guide, in the order you need them, from the package root.

| # | \[Windows\] | \[Pi\] | What it proves |
| --- | --- | --- | --- |
| 1 | `python -m venv .venv` | `python3 -m venv .venv` | a clean interpreter for this package |
| 2 | `.venv\Scripts\python.exe -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu` | `.venv/bin/python -m pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu` | CPU torch first |
| 3 | `.venv\Scripts\python.exe -m pip install -r requirements.txt` | `.venv/bin/python -m pip install -r requirements.txt` | pinned requirements next |
| 3a | `.venv\Scripts\python.exe -m pip install ncnn` | `.venv/bin/python -m pip install ncnn` | backend needed by default weights |
| 3b | `.venv\Scripts\python.exe -m pip check` | `.venv/bin/python -m pip check` | consistent environment |
| 4 | `.venv\Scripts\python.exe -m pytest scripts -q` | `.venv/bin/python -m pytest scripts -q` | teaching-dependent baseline (§2) |
| 5 | `.venv\Scripts\python.exe scripts\verify_pos_code.py` | `.venv/bin/python scripts/verify_pos_code.py` | eleven checks, exit 0 = all eleven |
| 6 | `.venv\Scripts\python.exe scripts\rehearse_grade1.py` | `.venv/bin/python scripts/rehearse_grade1.py` | three shapes through a fake pendant |
| 7 | `.venv\Scripts\python.exe scripts\bench_infer.py --limit 2` | `.venv/bin/python scripts/bench_infer.py --limit 2` | inference ms against the 3 s gate |
| 8 | `.venv\Scripts\python.exe scripts\calibrate.py data\captured_frames\calibration_frame.png` | `.venv/bin/python scripts/calibrate.py data/captured_frames/calibration_frame.png` | the maths on a known frame |
| 9 | `.venv\Scripts\python.exe scripts\calibrate.py --live` | `.venv/bin/python scripts/calibrate.py --live` | this camera, this position |
| 10 | `.venv\Scripts\python.exe scripts\verify_positions.py` | `.venv/bin/python scripts/verify_positions.py` | the millimetres, with the robot |
| 11 | `.venv\Scripts\python.exe scripts\live_pick.py` | `.venv/bin/python scripts/live_pick.py` | one frame, printed lines, no motion |
| 12 | `.venv\Scripts\python.exe scripts\live_pick.py --send --host <this-pc-ip>` | `.venv/bin/python scripts/live_pick.py --send --host <this-pi-ip>` | one real pick |
| 13 | `.venv\Scripts\python.exe scripts\dashboard.py --camera --send --host <this-pc-ip> --record` | `.venv/bin/python scripts/dashboard.py --camera --send --host <this-pi-ip> --record` | the same, with a screen and saved frames |

`--host` is always the machine that listens, never the robot: `192.168.125.2` is the ABB default and binding it fails with Errno 99. Use this machine's own address, or `0.0.0.0` to listen on every interface.
