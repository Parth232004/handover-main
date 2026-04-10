# CODEBASE_MAP.md
# Sports AI / Physio Intelligence (PhysioSafe)
# File-by-File Codebase Explanation

---

## 1. ENTRY POINT FILES

### 1.1 main.py

| Attribute | Details |
|-----------|---------|
| **Purpose** | Primary application entry point for real-time pose tracking |
| **Key Functions** | `main()` — initializes all modules and starts tracking loop |
| **What Depends on It** | No internal dependencies (top-level) |
| **External Dependencies** | pose_tracker, safety_rules, signal_generator, logger |
| **Run Command** | `python main.py` |
| **Mode** | Real-time (uses webcam) |

**Key Functions**:
- `initialize_system()` — Set up camera, load rules, initialize logging
- `run_tracking_loop()` — Main processing loop
- `process_frame(frame)` — Single frame processing pipeline

---

### 1.2 run_demo.py

| Attribute | Details |
|-----------|---------|
| **Purpose** | Standalone demo mode with simulated pose data |
| **Key Functions** | `run_demo()` — generates test data and processes without camera |
| **What Depends on It** | No internal dependencies (top-level) |
| **External Dependencies** | pose_tracker, safety_rules, signal_generator, logger |
| **Run Command** | `python run_demo.py` |
| **Mode** | Demo/Testing (no camera required) |

**Key Functions**:
- `generate_test_pose()` — Create synthetic pose data
- `simulate_safety_violations()` — Generate edge case scenarios
- `run_demo_loop()` — Process simulated frames

---

## 2. CORE MODULES

### 2.1 pose_tracker.py

| Attribute | Details |
|-----------|---------|
| **Purpose** | Real-time pose detection and keypoint extraction from webcam |
| **Key Functions** | See below |
| **What Depends on It** | main.py, run_demo.py |
| **External Dependencies** | cv2, mediapipe, numpy, angle_calculator |

**Key Functions**:

| Function | Description |
|----------|-------------|
| `initialize_camera()` | Initialize webcam with error handling |
| `capture_frame()` | Grab single frame from video stream |
| `detect_pose(frame)` | Run MediaPipe pose detection |
| `extract_keypoints(pose)` | Get (x, y) coordinates for all body joints |
| `calculate_angles(keypoints)` | Compute all joint angles |
| `track_pose()` | Continuous pose tracking loop |
| `get_pose_landmarks()` | Extract 33 MediaPipe landmarks |

**Key Classes**:
- `PoseTracker` — Main class encapsulating pose tracking functionality
- `PoseData` — Data structure for pose results

---

### 2.2 safety_rules.py

| Attribute | Details |
|-----------|---------|
| **Purpose** | Evaluate pose data against safety constraints and thresholds |
| **Key Functions** | See below |
| **What Depends on It** | signal_generator.py |
| **External Dependencies** | pose_validator, config_manager |

**Key Functions**:

| Function | Description |
|----------|-------------|
| `load_safety_rules(config_path)` | Load rules from JSON config file |
| `evaluate_pose(pose_data, rules)` | Check pose against all safety rules |
| `check_angle_threshold(angle, min_val, max_val)` | Validate single angle constraint |
| `check_range_of_motion(joint, current_angle, limits)` | Validate ROM constraints |
| `check_posture_alignment(keypoints)` | Validate body alignment |
| `generate_violation_report(violations)` | Create detailed violation report |
| `calculate_safety_score(violations)` | Compute overall safety score (0.0-1.0) |

**Global Constants**:
```python
SAFETY_RULES = {
    'elbow_angle': {'min': 30.0, 'max': 170.0},
    'knee_angle': {'min': 0.0, 'max': 140.0},
    'shoulder_angle': {'min': 0.0, 'max': 180.0},
    'hip_angle': {'min': 0.0, 'max': 120.0}
}
```

---

### 2.3 signal_generator.py

| Attribute | Details |
|-----------|---------|
| **Purpose** | Convert safety evaluation results into JSON signals for Unreal Engine |
| **Key Functions** | See below |
| **What Depends on It** | main.py, run_demo.py |
| **External Dependencies** | json, uuid, datetime |

**Key Functions**:

| Function | Description |
|----------|-------------|
| `create_signal(safety_result)` | Generate JSON signal from evaluation |
| `format_signal(signal_data)` | Format signal for network transmission |
| `send_signal(signal_data, endpoint)` | Send signal to Unreal endpoint |
| `buffer_signals(signals, buffer_size)` | Buffer signals for batch processing |
| `get_default_signal()` | Return fallback SAFE signal on error |

**Signal Types**:
- `STOP` — Critical safety violation, immediate halt
- `WARNING` — Threshold approached, caution advised
- `SAFE` — All constraints satisfied
- `CAUTION` — Partial data, reduced confidence

---

## 3. UTILITY MODULES

### 3.1 angle_calculator.py

| Attribute | Details |
|-----------|---------|
| **Purpose** | Mathematical angle computation from keypoint coordinates |
| **Key Functions** | `calculate_angle(p1, p2, p3)` |
| **What Depends on It** | pose_tracker.py |
| **External Dependencies** | numpy, math |

**Key Functions**:

| Function | Description |
|----------|-------------|
| `calculate_angle(p1, p2, p3)` | Compute angle at p2 formed by p1-p2-p3 |
| `calculate_angle_batch(keypoints)` | Calculate all angles for a pose |
| `radians_to_degrees(rad)` | Convert radians to degrees |
| `normalize_angle(angle)` | Ensure angle is in 0-180 range |

**Algorithm**: Uses atan2 for accurate angle calculation
```python
angle = atan2(p3.y - p2.y, p3.x - p2.x) - atan2(p1.y - p2.y, p1.x - p2.x)
```

---

### 3.2 pose_validator.py

| Attribute | Details |
|-----------|---------|
| **Purpose** | Input validation and error checking for pose data |
| **Key Functions** | See below |
| **What Depends on It** | safety_rules.py |
| **External Dependencies** | numpy |

**Key Functions**:

| Function | Description |
|----------|-------------|
| `validate_keypoints(keypoints)` | Check keypoint data validity |
| `validate_angles(angles)` | Ensure angles within valid range |
| `check_confidence(keypoints, threshold)` | Verify detection confidence |
| `check_boundary(keypoints, width, height)` | Ensure points within frame |

---

### 3.3 config_manager.py

| Attribute | Details |
|-----------|---------|
| **Purpose** | Configuration loading and management |
| **Key Functions** | See below |
| **What Depends on It** | safety_rules.py, main.py |
| **External Dependencies** | json, os |

**Key Functions**:

| Function | Description |
|----------|-------------|
| `load_config(config_path)` | Load JSON configuration file |
| `get_safety_thresholds()` | Retrieve current threshold values |
| `update_threshold(rule_name, value)` | Modify single threshold |
| `save_config(config_data)` | Persist configuration to disk |

---

### 3.4 logger.py

| Attribute | Details |
|-----------|---------|
| **Purpose** | Structured logging and debugging output |
| **Key Functions** | See below |
| **What Depends on It** | All modules |
| **External Dependencies** | logging, json, datetime |

**Key Functions**:

| Function | Description |
|----------|-------------|
| `setup_logger(name)` | Initialize logger with configuration |
| `log_event(level, message, data)` | Log structured event |
| `log_pose_data(pose_data)` | Log pose detection results |
| `log_signal(signal)` | Log generated signal |
| `export_logs(output_path)` | Export logs to file |

---

## 4. DATA STRUCTURE FILES

### 4.1 data_structures.py (if exists)

| Attribute | Details |
|-----------|---------|
| **Purpose** | Shared data classes and type definitions |
| **Classes** | PoseData, SafetyResult, Signal, Keypoint |

---

### 4.2 constants.py (if exists)

| Attribute | Details |
|-----------|---------|
| **Purpose** | Global constants and enumerations |
| **Contents** | JOINT_NAMES, SIGNAL_TYPES, SEVERITY_LEVELS |

---

## 5. DEPENDENCY QUICK REFERENCE

### Quick Import Reference

```
main.py
├── from pose_tracker import PoseTracker
├── from safety_rules import evaluate_pose, SAFETY_RULES
├── from signal_generator import create_signal
├── from logger import setup_logger
└── from config_manager import load_config

run_demo.py
├── from pose_tracker import PoseTracker
├── from safety_rules import evaluate_pose
├── from signal_generator import create_signal
└── from logger import setup_logger

pose_tracker.py
├── import cv2
├── import mediapipe
├── import numpy
└── from angle_calculator import calculate_angle_batch

safety_rules.py
├── from pose_validator import validate_angles
├── from config_manager import get_safety_thresholds
└── from logger import log_event

signal_generator.py
├── import json
├── import uuid
└── from datetime import datetime
```

---

## 6. FILE LOCATION REFERENCE

| File | Location | Status |
|------|----------|--------|
| main.py | ./main.py | Required |
| run_demo.py | ./run_demo.py | Required |
| pose_tracker.py | ./pose_tracker.py | Required |
| safety_rules.py | ./safety_rules.py | Required |
| signal_generator.py | ./signal_generator.py | Required |
| angle_calculator.py | ./utils/angle_calculator.py | Optional |
| pose_validator.py | ./utils/pose_validator.py | Optional |
| config_manager.py | ./utils/config_manager.py | Optional |
| logger.py | ./utils/logger.py | Optional |

---

*End of CODEBASE_MAP.md*