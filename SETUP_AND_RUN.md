# SETUP_AND_RUN.md
# Sports AI / Physio Intelligence (PhysioSafe)
# Setup and Run Guide

---

## 1. ENVIRONMENT SETUP

### 1.1 System Requirements

| Requirement | Specification |
|-------------|---------------|
| **Operating System** | macOS 10.14+, Ubuntu 18.04+, Windows 10+ |
| **Python Version** | Python 3.8 or higher |
| **RAM** | 4GB minimum (8GB recommended) |
| **Storage** | 500MB for dependencies |
| **Camera** | Webcam required for real mode (optional for demo) |

### 1.2 Python Environment Setup

#### Step 1: Check Python Version
```bash
python3 --version
# Expected output: Python 3.8.x or higher
```

#### Step 2: Create Virtual Environment (Recommended)
```bash
# Create virtual environment
python3 -m venv venv

# Activate on macOS/Linux
source venv/bin/activate

# Activate on Windows
venv\Scripts\activate
```

#### Step 3: Upgrade pip
```bash
pip install --upgrade pip
```

---

## 2. DEPENDENCIES INSTALLATION

### 2.1 Core Dependencies

Install all required packages:

```bash
pip install opencv-python>=4.5.0
pip install mediapipe>=0.8.0
pip install numpy>=1.20.0
```

### 2.2 Verify Installation

```bash
# Test OpenCV
python -c "import cv2; print(f'OpenCV version: {cv2.__version__}')"

# Test MediaPipe
python -c "import mediapipe; print(f'MediaPipe version: {mediapipe.__version__}')"

# Test NumPy
python -c "import numpy; print(f'NumPy version: {numpy.__version__}')"
```

### 2.3 Full Dependency List

```
opencv-python==4.8.1.78
mediapipe==0.10.9
numpy==1.24.3
```

---

## 3. PROJECT STRUCTURE VERIFICATION

### 3.1 Expected File Structure

Ensure your project has the following files:

```
handover/
├── main.py                    # Main entry point (real mode)
├── run_demo.py               # Demo mode entry point
├── pose_tracker.py          # Pose detection module
├── safety_rules.py          # Safety evaluation module
├── signal_generator.py      # Signal generation module
├── angle_calculator.py     # Angle computation utility
├── pose_validator.py        # Input validation utility
├── config_manager.py        # Configuration utility
├── logger.py                # Logging utility
├── config/
│   └── safety_rules.json    # Safety thresholds config
├── requirements.txt         # Python dependencies
└── README.md               # Project documentation
```

### 3.2 Verify Files Exist

```bash
# List all Python files
ls -la *.py

# Check for config directory
ls -la config/
```

---

## 4. COMMANDS TO RUN

### 4.1 Real-Time Mode (With Webcam)

This mode uses your webcam to capture real pose data:

```bash
# From project directory
python main.py
```

**Expected Output**:
```
[2024-11-13 10:15:23] INFO: PhysioSafe Safety Engine v1.0 starting...
[2024-11-13 10:15:23] INFO: Initializing camera...
[2024-11-13 10:15:24] INFO: Camera initialized successfully
[2024-11-13 10:15:24] INFO: Loading safety rules from config...
[2024-11-13 10:15:24] INFO: Safety rules loaded: 8 rules active
[2024-11-13 10:15:24] INFO: Starting pose tracking loop...
[2024-11-13 10:15:25] INFO: Frame 1 - Pose detected (confidence: 0.92)
[2024-11-13 10:15:25] INFO: Angles calculated: left_elbow=45.2°, right_elbow=47.8°
[2024-11-13 10:15:25] INFO: Safety evaluation: PASS (safety_score: 1.0)
[2024-11-13 10:15:25] INFO: Signal generated: SAFE | priority: 0 | processing: 8.3ms
...
```

**To Stop**: Press `Ctrl+C` in terminal

---

### 4.2 Demo Mode (No Camera Required)

This mode uses simulated data for testing without webcam:

```bash
# From project directory
python run_demo.py
```

**Expected Output**:
```
[2024-11-13 10:20:00] INFO: === DEMO MODE STARTED ===
[2024-11-13 10:20:00] INFO: Generating simulated pose data...
[2024-11-13 10:20:00] INFO: Processing test frame 1
[2024-11-13 10:20:00] INFO: Pose simulated: confidence=0.90
[2024-11-13 10:20:00] INFO: Angles: left_elbow=45.2, right_elbow=47.8
[2024-11-13 10:20:00] INFO: Safety evaluation: PASS (safety_score: 1.0)
[2024-11-13 10:20:00] INFO: Signal: SAFE | frame: 1 | processing: 5.2ms
[2024-11-13 10:20:01] INFO: Processing test frame 2
[2024-11-13 10:20:01] WARNING: Simulated knee angle violation - 145.0° > 140.0°
[2024-11-13 10:20:01] INFO: Safety evaluation: WARNING (safety_score: 0.65)
[2024-11-13 10:20:01] INFO: Signal: WARNING | frame: 2 | processing: 6.1ms
...
[2024-11-13 10:20:05] INFO: === DEMO MODE COMPLETE ===
```

---

## 5. DEMO MODE VS REAL MODE

### 5.1 Comparison Table

| Feature | Real Mode (main.py) | Demo Mode (run_demo.py) |
|---------|---------------------|-------------------------|
| **Camera Required** | Yes | No |
| **Data Source** | Live webcam feed | Synthetic test data |
| **Use Case** | Production/Testing | Development/Testing |
| **Processing** | Real-time | Simulated |
| **Output** | Live signals | Test signals |
| **Error Scenarios** | Real failures | Simulated failures |

### 5.2 When to Use Each Mode

**Use Real Mode (main.py) when**:
- Running actual physiotherapy sessions
- Testing with real user movements
- Integrating with Unreal Engine
- Validating system in production

**Use Demo Mode (run_demo.py) when**:
- Developing without webcam access
- Running automated tests
- Demonstrating system features
- Testing safety rule violations

---

## 6. EXPECTED OUTPUTS

### 6.1 Console Output Format

Each processed frame produces:

```
[TIMESTAMP] LEVEL: Message | Key1: Value1 | Key2: Value2
```

**Example**:
```
[2024-11-13 10:15:25] INFO: Frame 1 - Pose detected (confidence: 0.92) | joints: 17 | angles: 8
[2024-11-13 10:15:25] INFO: Angles calculated: left_elbow=45.2°, right_elbow=47.8°
[2024-11-13 10:15:25] INFO: Safety evaluation: PASS (safety_score: 1.0)
[2024-11-13 10:15:25] INFO: Signal generated: SAFE | priority: 0 | processing: 8.3ms
```

### 6.2 Signal Output (JSON)

Every frame produces a JSON signal:

```json
{
    "signal_id": "sig_8f3a2b1c",
    "timestamp": 1699876543.256,
    "signal_type": "SAFE",
    "priority": 0,
    "data": {
        "trigger_rule": null,
        "current_value": null,
        "threshold_value": null,
        "joint_affected": null,
        "severity": "none"
    },
    "action_required": "CONTINUE",
    "safety_score": 1.0,
    "metadata": {
        "frame_number": 1,
        "pose_confidence": 0.92,
        "processing_time_ms": 8.3
    }
}
```

### 6.3 Log File Output

When logging is enabled, output is saved to:
- `logs/physiosafe.log` — Text logs
- `logs/signals.json` — JSON signal log

---

## 7. CONFIGURATION

### 7.1 Safety Thresholds

Default thresholds in `config/safety_rules.json`:

```json
{
    "elbow_angle": {
        "min": 30.0,
        "max": 170.0,
        "description": "Elbow flexion/extension limits"
    },
    "knee_angle": {
        "min": 0.0,
        "max": 140.0,
        "description": "Knee flexion limit"
    },
    "shoulder_angle": {
        "min": 0.0,
        "max": 180.0,
        "description": "Shoulder range of motion"
    },
    "hip_angle": {
        "min": 0.0,
        "max": 120.0,
        "description": "Hip flexion limit"
    }
}
```

### 7.2 Modify Thresholds

Edit `config/safety_rules.json` to change safety limits:

```json
{
    "knee_angle": {
        "min": 0.0,
        "max": 130.0,
        "description": "Reduced knee flexion limit"
    }
}
```

---

## 8. TROUBLESHOOTING

### 8.1 Camera Not Found

**Error**: `Camera initialization failed` or `Cannot access webcam`

**Solutions**:
1. Check camera is not used by another application
2. Verify camera permissions (System Preferences → Security & Privacy → Camera)
3. Try different camera index: `cv2.VideoCapture(1)` instead of `0`

### 8.2 Import Errors

**Error**: `ModuleNotFoundError: No module named 'mediapipe'`

**Solution**:
```bash
pip install mediapipe
```

### 8.3 Performance Issues

**Symptom**: Low frame rate, laggy processing

**Solutions**:
1. Close other applications using camera/CPU
2. Reduce camera resolution in pose_tracker.py
3. Increase processing interval in main loop

### 8.4 Permission Denied (macOS)

**Error**: Cannot access camera on macOS

**Solution**:
1. Go to System Preferences → Security & Privacy → Privacy → Camera
2. Enable Terminal or Python to access camera

---

## 9. QUICK START CHECKLIST

- [ ] Python 3.8+ installed
- [ ] Virtual environment created and activated
- [ ] Dependencies installed (`pip install -r requirements.txt`)
- [ ] All project files present
- [ ] Camera connected (for real mode) or ready for demo
- [ ] Run `python run_demo.py` to test installation
- [ ] Run `python main.py` for real-time mode (if camera available)

---

## 10. NEXT STEPS

After successful setup:
1. Read [UNREAL_INTEGRATION_GUIDE.md](./UNREAL_INTEGRATION_GUIDE.md) for Unreal Engine connection
2. Read [TESTING_GUIDE.md](./TESTING_GUIDE.md) for testing procedures
3. Read [FAQ.md](./FAQ.md) for common questions

---

*End of SETUP_AND_RUN.md*