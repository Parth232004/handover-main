# SYSTEM_ARCHITECTURE.md
# Sports AI / Physio Intelligence (PhysioSafe)
# Backend Safety Engine - System Architecture

---

## 1. MODULE BREAKDOWN

### 1.1 Core Modules

| Module | File | Purpose | Type |
|--------|------|---------|------|
| Pose Tracker | `pose_tracker.py` | Real-time pose detection and keypoint extraction | Core |
| Safety Rules | `safety_rules.py` | Safety constraint evaluation engine | Core |
| Signal Generator | `signal_generator.py` | JSON signal creation for Unreal | Core |
| Main Entry | `main.py` | Primary application entry point | Entry |
| Demo Mode | `run_demo.py` | Standalone testing with simulated data | Entry |

### 1.2 Support Modules

| Module | File | Purpose | Type |
|--------|------|---------|------|
| Angle Calculator | `angle_calculator.py` | Mathematical angle computation | Utility |
| Pose Validator | `pose_validator.py` | Input validation and error checking | Utility |
| Config Manager | `config_manager.py` | Configuration loading and management | Utility |
| Logger | `logger.py` | Logging and debugging output | Utility |

---

## 2. DATA FLOW DIAGRAM

### 2.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        PHYSIO SAFE SYSTEM                          │
│                  Backend Safety Intelligence Engine                │
└─────────────────────────────────────────────────────────────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
┌───────────────┐      ┌─────────────────┐      ┌─────────────────┐
│   ENTRY POINT │      │   ENTRY POINT   │      │   CONFIG       │
│   main.py     │      │   run_demo.py   │      │   manager.py   │
│  (Real Mode)  │      │  (Demo Mode)    │      │  (Settings)    │
└───────┬───────┘      └────────┬────────┘      └────────┬────────┘
        │                       │                       │
        └───────────────────────┼───────────────────────┘
                                │
                                ▼
                    ┌─────────────────────┐
                    │    POSE CAPTURE    │
                    │   pose_tracker.py  │
                    │  + angle_calc.py   │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │    POSE DATA        │
                    │  - keypoints (x,y)  │
                    │  - joint_angles     │
                    │  - confidence       │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   SAFETY EVAL      │
                    │  safety_rules.py   │
                    │  + pose_validator   │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │  EVALUATION RESULT │
                    │  - is_safe: bool    │
                    │  - violations[]     │
                    │  - safety_score     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │  SIGNAL GENERATOR   │
                    │  signal_generator   │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │   JSON SIGNAL       │
                    │  (Unreal-ready)     │
                    └──────────┬──────────┘
                               │
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
        ▼                       ▼                       ▼
┌───────────────┐      ┌─────────────────┐      ┌─────────────────┐
│  CONSOLE OUT  │      │    LOG FILE     │      │  UNREAL ENGINE │
│   (Display)   │      │  (records.json) │      │    (TCP/UDP)   │
└───────────────┘      └─────────────────┘      └─────────────────┘
```

### 2.2 Detailed Data Flow

```
                                    INPUT LAYER
                                       │
                    ┌──────────────────┴──────────────────┐
                    │                                         │
              Webcam Feed                              Demo Data
                    │                                         │
                    ▼                                         ▼
┌────────────────────────────────────────────────┐  ┌─────────────────────────┐
│              pose_tracker.py                   │  │      run_demo.py        │
│  ┌────────────┐   ┌────────────┐   ┌────────┐  │  │  ┌───────────────────┐  │
│  │ cv2.Video  │──▶│  MediaPipe │──▶│ Extract│  │  │  │ Generate Test    │  │
│  │  Capture   │   │    Pose    │   │Keypoints│  │  │  │ Pose Data         │  │
│  └────────────┘   └────────────┘   └────┬───┘  │  │  └─────────┬─────────┘  │
│                                          │       │  │            │           │
└──────────────────────────────────────────┼───────┘  └────────────┼───────────┘
                                           │                      │
                                           ▼                      ▼
                              ┌────────────────────┐    ┌───────────────────┐
                              │    POSE DATA       │    │   SIMULATED POSE  │
                              │    DICTIONARY      │    │      DATA          │
                              └─────────┬──────────┘    └─────────┬──────────┘
                                        │                        │
                                        └────────────┬───────────┘
                                                     │
                                                     ▼
                                    ┌────────────────────────────┐
                                    │    angle_calculator.py     │
                                    │  ┌──────────────────────┐  │
                                    │  │ calculate_angle()    │  │
                                    │  │ - Vector math        │  │
                                    │  │ - Atan2 for angles   │  │
                                    │  │ - Degree conversion  │  │
                                    │  └──────────────────────┘  │
                                    └─────────────┬──────────────┘
                                                  │
                                                  ▼
                                    ┌────────────────────────────┐
                                    │     ANGLE DICTIONARY       │
                                    │  {left_elbow: 45.2,        │
                                    │   right_knee: 95.5, ...}   │
                                    └─────────────┬──────────────┘
                                                  │
                                                  ▼
                                    ┌────────────────────────────┐
                                    │     safety_rules.py        │
                                    │  ┌──────────────────────┐  │
                                    │  │ evaluate_pose()      │  │
                                    │  │ - Load rules         │  │
                                    │  │ - Check thresholds   │  │
                                    │  │ - Generate violations│  │
                                    │  │ - Calculate score    │  │
                                    │  └──────────────────────┘  │
                                    └─────────────┬──────────────┘
                                                  │
                                                  ▼
                                    ┌────────────────────────────┐
                                    │   EVALUATION RESULT        │
                                    │  {is_safe: true,           │
                                    │   violations: [],          │
                                    │   safety_score: 1.0}       │
                                    └─────────────┬──────────────┘
                                                  │
                                                  ▼
                                    ┌────────────────────────────┐
                                    │   signal_generator.py     │
                                    │  ┌──────────────────────┐  │
                                    │  │ create_signal()      │  │
                                    │  │ - Format JSON        │  │
                                    │  │ - Assign priority    │  │
                                    │  │ - Add metadata       │  │
                                    │  └──────────────────────┘  │
                                    └─────────────┬──────────────┘
                                                  │
                                                  ▼
                                    ┌────────────────────────────┐
                                    │      JSON SIGNAL           │
                                    │  (Ready for Unreal)        │
                                    │  {signal_type: "SAFE",     │
                                    │   priority: 0,            │
                                    │   action_required: ...}   │
                                    └────────────────────────────┘
```

---

## 3. INPUT → PROCESSING → OUTPUT

### 3.1 Input Sources

| Source | Type | Format | Description |
|--------|------|--------|-------------|
| Webcam | Real-time | cv2 frame | Live video stream from camera (main.py) |
| Test Data | Simulated | JSON/dict | Predefined pose data for testing (run_demo.py) |
| Config File | Static | JSON | Safety thresholds and system settings |

### 3.2 Processing Stages

| Stage | Module | Operation | Output |
|-------|--------|-----------|--------|
| 1. Capture | pose_tracker.py | Frame grab from webcam | Raw frame |
| 2. Detect | pose_tracker.py | MediaPipe pose detection | Pose landmarks |
| 3. Extract | pose_tracker.py | Keypoint coordinate extraction | (x,y) coordinates |
| 4. Calculate | angle_calculator.py | Joint angle computation | Angle values |
| 5. Validate | pose_validator.py | Input sanity checks | Valid/Invalid flag |
| 6. Evaluate | safety_rules.py | Rule-based safety check | Pass/Fail + violations |
| 7. Generate | signal_generator.py | JSON formatting | Final signal |

### 3.3 Output Targets

| Target | Format | Purpose |
|--------|--------|---------|
| Console | Text/ANSI | Real-time display |
| Log File | JSON | Persistent records |
| Unreal Engine | JSON via TCP/UDP | External integration |
| File System | JSON | Data export |

---

## 4. DEPENDENCY MAPPING

### 4.1 Module Dependencies (Topological Order)

```
┌─────────────────────────────────────────────────────────────────┐
│                        DEPENDENCY GRAPH                        │
└─────────────────────────────────────────────────────────────────┘

    main.py ─────────────┐
         │               │
         ▼               ▼
    run_demo.py    config_manager.py
         │               │
         ▼               ▼
    ┌────────────────────────────────────┐
    │         pose_tracker.py            │
    │  (depends on: angle_calculator)   │
    └───────────────┬────────────────────┘
                    │
                    ▼
    ┌────────────────────────────────────┐
    │       angle_calculator.py          │
    └───────────────┬────────────────────┘
                    │
                    ▼
    ┌────────────────────────────────────┐
    │        pose_validator.py          │
    │  (depends on: pose_tracker)        │
    └───────────────┬────────────────────┘
                    │
                    ▼
    ┌────────────────────────────────────┐
    │         safety_rules.py            │
    │  (depends on: pose_validator)     │
    └───────────────┬────────────────────┘
                    │
                    ▼
    ┌────────────────────────────────────┐
    │       signal_generator.py          │
    │  (depends on: safety_rules)        │
    └───────────────┬────────────────────┘
                    │
                    ▼
    ┌────────────────────────────────────┐
    │           logger.py                │
    └────────────────────────────────────┘
```

### 4.2 External Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| opencv-python | 4.5+ | Webcam capture and image processing |
| mediapipe | 0.8+ | Pose detection and landmark extraction |
| numpy | 1.20+ | Mathematical operations and arrays |
| python-json-logger | 2.0+ | Structured JSON logging |

### 4.3 Import Dependencies by File

```
main.py:
├── import pose_tracker
├── import safety_rules
├── import signal_generator
├── import logger
└── import config_manager

run_demo.py:
├── import pose_tracker
├── import safety_rules
├── import signal_generator
└── import logger

pose_tracker.py:
├── import cv2
├── import mediapipe
├── import numpy
└── import angle_calculator

angle_calculator.py:
└── import numpy

safety_rules.py:
├── import pose_validator
└── import config_manager

signal_generator.py:
└── import json

pose_validator.py:
└── import numpy
```

---

## 5. ARCHITECTURE DECISION RULES

### 5.1 Design Principles

1. **Separation of Concerns**: Each module handles one responsibility
2. **Input Validation**: All external inputs validated before processing
3. **Graceful Degradation**: System continues on partial failures
4. **JSON-First**: All inter-module communication uses JSON
5. **Logging Everything**: Every operation logged for debugging

### 5.2 Error Handling Strategy

- **Pose Detection Failure**: Return CAUTION signal, continue processing
- **Camera Failure**: Exit gracefully with error code 1
- **Invalid Angles**: Skip frame, log warning, continue
- **Signal Generation Failure**: Return default SAFE signal
- **Config Load Failure**: Use hardcoded default values

### 5.3 Performance Targets

| Metric | Target |
|--------|--------|
| Frame Processing Time | < 50ms |
| Pose Detection Latency | < 100ms |
| Signal Generation Time | < 10ms |
| Memory Usage | < 500MB |
| CPU Usage (idle) | < 10% |

---

## 6. SYSTEM BOUNDARIES

### 6.1 What This System Does

- Captures real-time video from webcam
- Detects human pose using MediaPipe
- Calculates joint angles from pose keypoints
- Evaluates angles against safety rules
- Generates JSON signals for external consumption
- Logs all operations for debugging

### 6.2 What This System Does NOT Do

- Does NOT control Unreal Engine directly
- Does NOT store persistent user data
- Does NOT perform audio processing
- Does NOT handle network authentication
- Does NOT provide UI/visualization (only console output)

---

## 7. EXTENSION POINTS

### 7.1 Adding New Safety Rules

Location: `safety_rules.py`
```python
# Add new rule to SAFETY_RULES dictionary
SAFETY_RULES['new_joint_angle'] = {
    'min': 0.0,
    'max': 150.0,
    'description': 'New joint constraint'
}
```

### 7.2 Adding New Signal Types

Location: `signal_generator.py`
```python
SIGNAL_TYPES = ['STOP', 'WARNING', 'SAFE', 'CAUTION', 'NEW_TYPE']
```

### 7.3 Connecting to Unreal

Location: `signal_generator.py` → `send_signal()` function
- Modify endpoint URL
- Implement TCP/UDP socket connection

---

*End of SYSTEM_ARCHITECTURE.md*