# FAQ.md
# Sports AI / Physio Intelligence (PhysioSafe)
# Frequently Asked Questions

---

## 1. GENERAL QUESTIONS

### Q1: What is PhysioSafe?

**Answer**: PhysioSafe is a backend safety intelligence engine for VR physiotherapy applications. It performs real-time pose tracking, evaluates safety constraints, and generates JSON signals that can be consumed by Unreal Engine to trigger safety responses during exercises.

---

### Q2: What does this system do?

**Answer**: The system:
1. Captures video from a webcam
2. Detects human pose using MediaPipe
3. Calculates joint angles from body keypoints
4. Evaluates angles against safety rules/thresholds
5. Generates JSON signals indicating safety status
6. Sends signals to Unreal Engine for action

---

### Q3: What programming language is used?

**Answer**: The system is written in **Python 3.8+** using:
- OpenCV (cv2) for video capture
- MediaPipe for pose detection
- NumPy for mathematical operations
- Standard libraries for JSON and networking

---

## 2. SIGNAL-RELATED QUESTIONS

### Q4: Why is the signal not generated?

**Answer**: Signals may not be generated due to:

| Cause | Symptom | Solution |
|-------|---------|----------|
| No pose detected | Console: "No pose detected" | Ensure user is visible in camera frame |
| Invalid angles | Console: "Invalid angle" | Check lighting and camera position |
| Module error | ImportError or exception | Verify all dependencies installed |
| Processing error | Error in logs | Run with `--debug` flag to see details |

**Debugging Steps**:
```bash
# 1. Check console for errors
python main.py --debug

# 2. Verify pose detection
python run_demo.py

# 3. Check log files
cat logs/physiosafe.log
```

---

### Q5: Why does the signal show "SAFE" when it should be "WARNING"?

**Answer**: This could happen if:

1. **Threshold not reached**: The angle might not be approaching the threshold yet
   - Check: `current_angle < threshold * 0.9` = still SAFE

2. **Wrong joint being evaluated**: Ensure the correct joint is in the data
   - Check: Verify which joint's angle is in the angles dictionary

3. **Safety rules not loaded**: Configuration may not be loading
   - Check: Console shows "Safety rules loaded: 8 rules active"

4. **Config file has wrong values**: Verify thresholds in `config/safety_rules.json`

**Example Debug**:
```python
# In safety_rules.py, add print to debug:
print(f"Evaluating: joint={joint}, angle={angle}, threshold={threshold}")
# Should show actual vs expected values
```

---

### Q6: Why is STOP signal triggered?

**Answer**: A STOP signal is triggered when:

| Condition | Threshold | Meaning |
|-----------|-----------|---------|
| Knee angle exceeded | > 140° | Knee over-extended |
| Elbow angle exceeded | > 170° | Arm over-extended |
| Shoulder angle exceeded | > 180° | Shoulder moved too far |
| Multiple violations | Any | Highest severity wins |

**To change thresholds**:
Edit `config/safety_rules.json`:
```json
{
    "knee_angle": {
        "max": 150.0,  // Increased from 140.0
        "description": "Custom knee limit"
    }
}
```

---

### Q7: How do I change safety thresholds?

**Answer**: There are two ways:

**Method 1: Edit config file** (Recommended)
- File: `config/safety_rules.json`
- Modify the `min` and `max` values for each joint
- Restart the application to apply changes

**Method 2: Modify code directly**
- File: `safety_rules.py`
- Find the `SAFETY_RULES` dictionary
- Change values:
```python
SAFETY_RULES = {
    'knee_angle': {
        'min': 0.0,
        'max': 150.0,  # Change this value
        'description': 'Custom knee limit'
    }
}
```

---

## 3. POSE DETECTION QUESTIONS

### Q8: Why is pose not detected?

**Answer**: Common causes for pose detection failure:

| Cause | Solution |
|-------|----------|
| User not in frame | Move into camera view |
| Poor lighting | Increase room lighting |
| User too far | Move closer to camera |
| User partially visible | Ensure full body visible |
| Camera not working | Check camera in other apps |
| Low confidence | Slow down movement |

**Diagnostic Steps**:
```bash
# 1. Test camera works
python -c "import cv2; cap=cv2.VideoCapture(0); print('Camera OK' if cap.isOpened() else 'Camera fail')"

# 2. Run demo mode to test without camera
python run_demo.py

# 3. Check MediaPipe installation
python -c "import mediapipe; print(mediapipe.__version__)"
```

---

### Q9: What poses are detected?

**Answer**: The system detects 33 body landmarks using MediaPipe:

| Body Part | Keypoints |
|-----------|-----------|
| Face | Nose, eyes, ears (11 points) |
| Shoulders | Left/right shoulder (2 points) |
| Arms | Elbows, wrists (4 points) |
| Torso | Hip center (1 point) |
| Legs | Hips, knees, ankles (6 points) |

The system calculates 8 main joint angles:
- Left/Right Elbow
- Left/Right Shoulder
- Left/Right Hip
- Left/Right Knee

---

### Q10: How to improve pose detection accuracy?

**Answer**: Follow these best practices:

1. **Lighting**: Ensure face and body are well-lit
2. **Background**: Use plain, contrasting background
3. **Distance**: Position 2-4 meters from camera
4. **Clothing**: Wear contrasting colors from background
5. **Camera**: Use 720p or higher resolution
6. **Framing**: Keep full body in frame with space around

---

## 4. TECHNICAL QUESTIONS

### Q11: How to debug issues?

**Answer**: Use these debugging methods:

**Method 1: Enable debug logging**
```bash
python main.py --log-level=DEBUG
```

**Method 2: Use demo mode**
```bash
python run_demo.py
```
This uses simulated data to isolate issues.

**Method 3: Check log files**
```bash
# View text logs
cat logs/physiosafe.log

# View JSON signal logs
cat logs/signals.json
```

**Method 4: Add print statements**
```python
# In relevant module
print(f"Debug: angle={angle}, threshold={threshold}, result={result}")
```

---

### Q12: How to run the system without a camera?

**Answer**: Use **Demo Mode**:

```bash
python run_demo.py
```

This runs the full pipeline with simulated pose data instead of real camera input. Useful for:
- Testing without webcam
- Demonstrating system features
- Running automated tests

---

### Q13: What is the expected frame rate?

**Answer**: Performance targets:

| Metric | Target | Actual (typical) |
|--------|--------|------------------|
| Frame Rate | 30 FPS | 25-30 FPS |
| Pose Detection | < 100ms | 50-80ms |
| Angle Calculation | < 10ms | 2-5ms |
| Safety Evaluation | < 5ms | 1-3ms |
| Signal Generation | < 5ms | 1-2ms |
| **Total Latency** | **< 50ms** | **30-45ms** |

---

### Q14: How to connect to Unreal Engine?

**Answer**: See [UNREAL_INTEGRATION_GUIDE.md](./UNREAL_INTEGRATION_GUIDE.md) for detailed instructions.

Quick steps:
1. Start PhysioSafe: `python main.py`
2. In Unreal, create TCP socket listener
3. Connect to `127.0.0.1:9000`
4. Parse JSON signals
5. Map signals to actions

---

### Q15: What if the camera fails during operation?

**Answer**: The system handles camera failure gracefully:

1. **Detection**: System detects camera read failure
2. **Log**: Logs error: "Camera initialization failed"
3. **Exit**: Exits with error code 1
4. **Message**: Shows clear error message

To recover:
1. Close other apps using camera
2. Check camera permissions
3. Restart the application

---

## 5. CUSTOMIZATION QUESTIONS

### Q16: How to add a new safety rule?

**Answer**: Add to `safety_rules.py`:

```python
SAFETY_RULES['ankle_angle'] = {
    'min': 0.0,
    'max': 90.0,
    'description': 'Ankle dorsiflexion limit'
}
```

And add angle calculation in `angle_calculator.py`:
```python
def calculate_ankle_angle(keypoints):
    # Calculate angle using ankle, knee, hip
    return calculate_angle(ankle, knee, hip)
```

---

### Q17: How to add a new signal type?

**Answer**: In `signal_generator.py`:

```python
SIGNAL_TYPES = ['STOP', 'WARNING', 'SAFE', 'CAUTION', 'YOUR_NEW_TYPE']

def determine_signal_type(safety_result):
    if condition:
        return 'YOUR_NEW_TYPE'
```

And handle in Unreal by mapping the new type to an action.

---

### Q18: How to customize signal output?

**Answer**: Modify `create_signal()` in `signal_generator.py`:

```python
def create_signal(safety_result):
    signal = {
        # Existing fields...
        "custom_field": "your_value",  # Add custom field
    }
    return json.dumps(signal)
```

---

## 6. TROUBLESHOOTING QUESTIONS

### Q19: ModuleNotFoundError: No module named 'mediapipe'

**Answer**: Install missing dependency:

```bash
pip install mediapipe
```

If using virtual environment:
```bash
source venv/bin/activate
pip install -r requirements.txt
```

---

### Q20: Camera permission denied on macOS

**Answer**: Grant camera permission:

1. Open **System Preferences** → **Security & Privacy** → **Privacy**
2. Select **Camera**
3. Enable **Terminal** or your Python application
4. Restart application

---

### Q21: Import error when running main.py

**Answer**: Check import order and dependencies:

```bash
# Verify Python path
python -c "import sys; print(sys.path)"

# Check all imports work
python -c "import cv2, mediapipe, numpy, json"

# Reinstall requirements
pip uninstall -r requirements.txt -y
pip install -r requirements.txt
```

---

### Q22: System runs but no output displayed

**Answer**: This could be a logging issue:

1. Check if running in correct directory
2. Verify logger is initialized in `main.py`
3. Run with explicit output:
   ```bash
   python main.py 2>&1 | tee output.log
   ```

---

### Q23: How to stop the system?

**Answer**: 
- Press `Ctrl+C` in terminal
- Close the terminal window
- The system will exit gracefully

---

## 7. INTEGRATION QUESTIONS

### Q24: What JSON format does Unreal expect?

**Answer**: See full format in [UNREAL_INTEGRATION_GUIDE.md](./UNREAL_INTEGRATION_GUIDE.md).

Basic structure:
```json
{
    "signal_type": "SAFE|WARNING|STOP|CAUTION",
    "safety_score": 0.0-1.0,
    "action_required": "CONTINUE|SLOW_DOWN|STOP|WAIT",
    "data": {
        "joint_affected": "joint_name",
        "current_value": angle,
        "threshold_value": threshold
    }
}
```

---

### Q25: How frequently are signals sent?

**Answer**: 
- **Rate**: Up to 30 signals per second (one per frame)
- **Frequency**: Matches frame rate
- **Latency**: < 50ms end-to-end

---

### Q26: What happens if Unreal is not running?

**Answer**: The system continues running independently:
- Logs warning about failed connection
- Continues pose tracking and evaluation
- Retries connection periodically
- Does NOT stop or crash

---

## 8. DEVELOPMENT QUESTIONS

### Q27: How to add more joint angles?

**Answer**: In `angle_calculator.py`:

```python
def calculate_all_angles(keypoints):
    angles = {
        # Existing angles...
        'new_joint': calculate_angle(p1, p2, p3)
    }
    return angles
```

And add rule in `safety_rules.py`:
```python
SAFETY_RULES['new_joint'] = {'min': 0, 'max': 180}
```

---

### Q28: Can I use a different pose detection library?

**Answer**: Yes, but requires modifications:

1. Replace MediaPipe in `pose_tracker.py` with your library
2. Maintain same output format (keypoints as x,y coordinates)
3. Keep angle calculation in `angle_calculator.py`
4. Update dependencies in `requirements.txt`

---

### Q29: Where are configuration files stored?

**Answer**: 
- Main config: `config/safety_rules.json`
- Log files: `logs/physiosafe.log`
- Signal logs: `logs/signals.json`
- Can create additional configs for different scenarios

---

### Q30: How to run tests?

**Answer**: Run the test suite:

```bash
# All tests
python -m pytest tests/ -v

# Demo mode
python run_demo.py

# Specific test
python -m pytest tests/test_safety_rules.py -v
```

---

## 9. PERFORMANCE QUESTIONS

### Q31: System is running slowly. How to improve?

**Answer**: Try these optimizations:

1. **Reduce frame rate**:
   ```python
   # In main.py, add delay
   time.sleep(0.033)  # Limit to ~30fps
   ```

2. **Lower camera resolution**:
   ```python
   cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
   cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)
   ```

3. **Skip frames**:
   ```python
   if frame_count % 2 == 0:  # Process every other frame
       continue
   ```

4. **Close other applications** to free CPU/RAM

---

### Q32: Memory usage is increasing over time

**Answer**: Check for memory leaks:

1. Frames not being released in `pose_tracker.py`
2. Log files growing indefinitely
3. Signal buffer not clearing

**Fix**:
```python
# Add cleanup in main loop
del frame
gc.collect()
```

---

## 10. MAINTENANCE QUESTIONS

### Q33: How to update the system?

**Answer**:
1. Pull latest code
2. Update dependencies: `pip install -r requirements.txt --upgrade`
3. Test with demo mode: `python run_demo.py`
4. Deploy

---

### Q34: How to backup configuration?

**Answer**:
```bash
# Backup config
cp config/safety_rules.json config/safety_rules_backup.json

# Backup entire project
tar -czf physiosafe_backup.tar.gz .
```

---

### Q35: Who do I contact for support?

**Answer**:
- **Technical Issues**: Check logs in `logs/` directory
- **Integration**: See [UNREAL_INTEGRATION_GUIDE.md](./UNREAL_INTEGRATION_GUIDE.md)
- **Testing**: See [TESTING_GUIDE.md](./TESTING_GUIDE.md)
- **General**: Review all documentation files

---

*End of FAQ.md*