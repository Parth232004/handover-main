# TESTING_GUIDE.md
# Sports AI / Physio Intelligence (PhysioSafe)
# Testing Guide - BHIV Testing Protocol

---

## 1. TESTING OVERVIEW

This guide aligns with the BHIV (Body Health Interpretation & Validation) Testing Protocol. All tests are designed to verify system correctness, safety rule enforcement, and integration capabilities.

### 1.1 Testing Philosophy

- **Safety First**: Every test validates safety mechanisms
- **Fail-Fast**: Tests are designed to catch failures early
- **Repeatable**: All tests produce consistent results
- **Comprehensive**: Cover normal operation and edge cases

---

## 2. HOW TO TEST SYSTEM

### 2.1 Test Modes

| Mode | Command | Use Case |
|------|---------|----------|
| Demo Mode | `python run_demo.py` | Automated testing without camera |
| Real Mode | `python main.py` | Testing with live webcam |
| Unit Tests | `python -m pytest tests/` | Individual module testing |
| Integration | `python test_integration.py` | Full system testing |

### 2.2 Test Execution Order

1. **Environment Test** — Verify dependencies installed
2. **Module Test** — Test individual components
3. **Integration Test** — Test system as a whole
4. **Safety Test** — Validate safety rules and signals
5. **Performance Test** — Verify performance targets

---

## 3. INPUTS TO USE

### 3.1 Standard Test Inputs

#### Test Input 1: Normal Pose (SAFE)
```python
test_pose_normal = {
    'joints': {
        'left_shoulder': (320, 180),
        'right_shoulder': (480, 180),
        'left_elbow': (280, 250),
        'right_elbow': (520, 250),
        'left_wrist': (260, 320),
        'right_wrist': (540, 320),
        'left_hip': (350, 400),
        'right_hip': (450, 400),
        'left_knee': (360, 500),
        'right_knee': (440, 500),
        'left_ankle': (360, 600),
        'right_ankle': (440, 600)
    },
    'angles': {
        'left_elbow': 45.0,
        'right_elbow': 47.0,
        'left_shoulder': 90.0,
        'right_shoulder': 92.0,
        'left_hip': 170.0,
        'right_hip': 168.0,
        'left_knee': 90.0,
        'right_knee': 92.0
    },
    'confidence': 0.95
}
```
**Expected Output**: `signal_type: "SAFE"`, `safety_score: 1.0`

---

#### Test Input 2: Approaching Threshold (WARNING)
```python
test_pose_warning = {
    'joints': {
        'left_shoulder': (320, 180),
        'right_shoulder': (480, 180),
        'left_elbow': (280, 250),
        'right_elbow': (520, 250),
        'left_wrist': (260, 320),
        'right_wrist': (540, 320),
        'left_hip': (350, 400),
        'right_hip': (450, 400),
        'left_knee': (360, 500),      # Knee at 135°
        'right_knee': (440, 500),
        'left_ankle': (360, 600),
        'right_ankle': (440, 600)
    },
    'angles': {
        'left_elbow': 45.0,
        'right_elbow': 47.0,
        'left_shoulder': 90.0,
        'right_shoulder': 92.0,
        'left_hip': 170.0,
        'right_hip': 168.0,
        'left_knee': 135.0,           # Approaching 140° threshold
        'right_knee': 92.0
    },
    'confidence': 0.90
}
```
**Expected Output**: `signal_type: "WARNING"`, `safety_score: 0.65`, `trigger_rule: "knee_angle_threshold"`

---

#### Test Input 3: Exceeding Threshold (STOP)
```python
test_pose_critical = {
    'joints': {
        'left_shoulder': (320, 180),
        'right_shoulder': (480, 180),
        'left_elbow': (280, 250),
        'right_elbow': (520, 250),
        'left_wrist': (260, 320),
        'right_wrist': (540, 320),
        'left_hip': (350, 400),
        'right_hip': (450, 400),
        'left_knee': (360, 500),      # Knee at 155°
        'right_knee': (440, 500),
        'left_ankle': (360, 600),
        'right_ankle': (440, 600)
    },
    'angles': {
        'left_elbow': 45.0,
        'right_elbow': 47.0,
        'left_shoulder': 90.0,
        'right_shoulder': 92.0,
        'left_hip': 170.0,
        'right_hip': 168.0,
        'left_knee': 155.0,           # Exceeds 140° threshold
        'right_knee': 92.0
    },
    'confidence': 0.92
}
```
**Expected Output**: `signal_type: "STOP"`, `safety_score: 0.25`, `action_required: "STOP"`

---

### 3.2 Edge Case Inputs

#### Edge Case 1: No Pose Detected
```python
test_pose_none = {
    'joints': None,
    'angles': None,
    'confidence': 0.0
}
```
**Expected Output**: `signal_type: "CAUTION"`, `action_required: "WAIT"`

---

#### Edge Case 2: Low Confidence
```python
test_pose_low_conf = {
    'joints': {...},
    'angles': {...},
    'confidence': 0.45  # Below 0.5 threshold
}
```
**Expected Output**: `signal_type: "CAUTION"`, `message: "Low confidence detected"`

---

#### Edge Case 3: Invalid Angle (NaN/None)
```python
test_pose_invalid = {
    'joints': {...},
    'angles': {
        'left_elbow': None,
        'right_elbow': float('nan'),
        'left_knee': 90.0
    },
    'confidence': 0.85
}
```
**Expected Output**: Frame skipped, log warning, continue processing

---

#### Edge Case 4: Out of Bounds Keypoints
```python
test_pose_out_of_bounds = {
    'joints': {
        'left_shoulder': (-100, 180),  # Outside frame
        'right_shoulder': (1500, 180), # Outside frame
        ...
    },
    'angles': {...},
    'confidence': 0.30
}
```
**Expected Output**: `signal_type: "CAUTION"`, validation failure logged

---

## 4. EXPECTED OUTPUTS

### 4.1 Signal Output Validation

| Input Type | Expected Signal Type | Safety Score Range | Action |
|------------|---------------------|-------------------|--------|
| Normal pose | SAFE | 0.95 - 1.0 | CONTINUE |
| Approaching limit | WARNING | 0.60 - 0.80 | SLOW_DOWN |
| Exceeding limit | STOP | 0.00 - 0.40 | STOP |
| No pose | CAUTION | N/A | WAIT |
| Low confidence | CAUTION | N/A | WAIT |

### 4.2 Console Output Validation

When tests pass, console should show:

```
[TEST] === Testing Safety Rules ===
[TEST] Input: knee_angle=135.0, threshold=140.0
[TEST] Expected: WARNING
[TEST] Result: PASS | signal=WARNING, score=0.65
[TEST] Input: knee_angle=155.0, threshold=140.0
[TEST] Expected: STOP
[TEST] Result: PASS | signal=STOP, score=0.25
[TEST] === All Safety Tests Passed ===
```

### 4.3 JSON Output Validation

Verify JSON structure for each signal type:

**SAFE Signal**:
```json
{
    "signal_type": "SAFE",
    "priority": 0,
    "safety_score": 1.0,
    "data": {"severity": "none"}
}
```

**WARNING Signal**:
```json
{
    "signal_type": "WARNING",
    "priority": 2,
    "safety_score": 0.65,
    "data": {
        "trigger_rule": "knee_angle_threshold",
        "current_value": 135.0,
        "threshold_value": 140.0,
        "severity": "medium"
    }
}
```

**STOP Signal**:
```json
{
    "signal_type": "STOP",
    "priority": 0,
    "safety_score": 0.25,
    "data": {
        "trigger_rule": "knee_angle_critical",
        "current_value": 155.0,
        "threshold_value": 140.0,
        "severity": "high"
    },
    "action_required": "STOP"
}
```

---

## 5. EDGE CASES

### 5.1 Edge Case Test List

| ID | Edge Case | Test Method | Pass Criteria |
|----|-----------|-------------|---------------|
| EC-01 | No pose in frame | Run with empty frame | CAUTION signal |
| EC-02 | Partial pose (missing limbs) | Block half body | CAUTION + partial data |
| EC-03 | Rapid movement | Fast arm waves | Maintains tracking |
| EC-04 | Poor lighting | Dim room | Falls back to CAUTION |
| EC-05 | Multiple people | Two people in frame | Uses highest confidence |
| EC-06 | Camera disconnect | Unplug camera mid-run | Graceful exit |
| EC-07 | Very close to camera | Face fills frame | Detects upper body only |
| EC-08 | Very far from camera | Person at 10+ meters | Low confidence warning |

### 5.2 Running Edge Case Tests

```bash
# Run specific edge case
python run_demo.py --test-case=EC-01

# Run all edge cases
python -m pytest tests/edge_cases.py -v
```

---

## 6. FAILURE TRIGGERS

### 6.1 Expected Failures (Test Should Catch)

| Trigger | How to Trigger | Expected Behavior |
|---------|----------------|-------------------|
| **Angle threshold exceeded** | Bend knee past 140° | STOP signal generated |
| **Camera not available** | Run without webcam | Graceful error message |
| **Invalid angle calculation** | Provide collinear points | Frame skipped, continue |
| **Low pose confidence** | Move very quickly | CAUTION signal |
| **Config file missing** | Delete safety_rules.json | Use defaults, log warning |

### 6.2 Unexpected Failures (Bugs to Fix)

| Failure | Symptom | Action |
|---------|---------|--------|
| Crash on startup | Traceback on import | Fix import order |
| Memory leak | Increasing RAM over time | Check frame buffer cleanup |
| Infinite loop | No exit on Ctrl+C | Implement signal handler |
| Wrong signal type | WARNING for SAFE input | Debug rule evaluation |
| No signal output | Program runs but silent | Check signal_generator call |

### 6.3 Test Failure Response

When a test fails:

1. **Check console output** for error messages
2. **Review log files** in `logs/` directory
3. **Run with debug flag**:
   ```bash
   python main.py --debug
   ```
4. **Verify input data** matches expected format
5. **Check thresholds** in `config/safety_rules.json`

---

## 7. BHIV PROTOCOL ALIGNMENT

### 7.1 BHIV Test Categories

| Category | Description | Aligned Tests |
|----------|-------------|---------------|
| **Functional** | Core features work correctly | Safety rule evaluation, signal generation |
| **Integration** | Components work together | Pose→Rules→Signal pipeline |
| **Performance** | Speed and resource usage | Frame rate, latency |
| **Safety** | Safety mechanisms functional | Threshold enforcement |
| **Regression** | No feature degradation | Run full test suite |

### 7.2 BHIV Test Checklist

- [ ] **F-01**: Pose detection works in normal conditions
- [ ] **F-02**: Pose detection works in low light
- [ ] **F-03**: Angle calculation is mathematically correct
- [ ] **F-04**: All safety rules evaluate correctly
- [ ] **F-05**: Signals generated for all input types
- [ ] **I-01**: Full pipeline executes without errors
- [ ] **I-02**: Unreal integration receives signals
- [ ] **I-03**: Demo mode produces correct outputs
- [ ] **P-01**: Frame rate > 25 FPS
- [ ] **P-02**: Signal latency < 50ms
- [ ] **S-01**: STOP triggered when threshold exceeded
- [ ] **S-02**: WARNING triggered when approaching threshold
- [ ] **S-03**: SAFE when within all limits

### 7.3 Test Reporting Format

After running tests, generate report:

```bash
python -m pytest tests/ --tb=short --junit-xml=test-results.xml
```

Review results in `test-results.xml` for:
- Pass/Fail counts
- Failure details
- Execution time
- Coverage metrics

---

## 8. TEST AUTOMATION

### 8.1 Automated Test Script

Create `run_all_tests.py`:

```python
#!/usr/bin/env python3
import subprocess
import sys

def run_test(test_name, command):
    print(f"\n{'='*50}")
    print(f"Running: {test_name}")
    print(f"{'='*50}")
    result = subprocess.run(command, shell=True)
    return result.returncode == 0

tests = [
    ("Unit Tests", "python -m pytest tests/unit/ -v"),
    ("Integration Tests", "python -m pytest tests/integration/ -v"),
    ("Safety Tests", "python -m pytest tests/safety/ -v"),
    ("Demo Mode", "python run_demo.py"),
]

passed = 0
failed = 0

for name, cmd in tests:
    if run_test(name, cmd):
        passed += 1
    else:
        failed += 1

print(f"\n{'='*50}")
print(f"RESULTS: {passed} passed, {failed} failed")
sys.exit(0 if failed == 0 else 1)
```

### 8.2 Continuous Integration

For CI/CD integration:

```yaml
# .github/workflows/test.yml
name: PhysioSafe Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.8'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tests
        run: python run_all_tests.py
      - name: Upload results
        uses: actions/upload-artifact@v2
        with:
          name: test-results
          path: test-results.xml
```

---

## 9. DEBUGGING TEST FAILURES

### 9.1 Common Test Failures

| Failure | Likely Cause | Fix |
|---------|--------------|-----|
| `AssertionError: expected SAFE got WARNING` | Threshold too low | Adjust threshold in config |
| `KeyError: 'signal_type'` | Signal not generated | Check signal_generator return |
| `cv2.error: camera not found` | No webcam | Use demo mode or fix camera |
| `ModuleNotFoundError` | Missing dependency | Run `pip install -r requirements.txt` |

### 9.2 Debug Mode

Enable verbose logging:

```bash
python main.py --log-level=DEBUG
```

This outputs:
- Every frame processed
- All angle calculations
- All rule evaluations
- All signal generation details

---

## 10. TEST DELIVERABLES

After testing, document:

1. **Test Results Summary** — Pass/fail counts
2. **Failed Tests** — Details and root causes
3. **Performance Metrics** — Frame rate, latency
4. **Coverage Report** — Lines/functions tested
5. **Screenshots** — Console output samples

---

*End of TESTING_GUIDE.md*