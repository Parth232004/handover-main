# UNREAL_INTEGRATION_GUIDE.md
# Sports AI / Physio Intelligence (PhysioSafe)
# Unreal Engine Integration Guide

---

## 1. OVERVIEW

This guide explains how to integrate the PhysioSafe Backend Safety Engine with Unreal Engine 5 for VR physiotherapy applications.

The system generates JSON signals that Unreal Engine can consume to trigger safety responses, animations, and user feedback within the VR environment.

---

## 2. WHERE SIGNALS ARE GENERATED

### 2.1 Signal Generation Location

**File**: [`signal_generator.py`](signal_generator.py)

**Function**: `create_signal(safety_result)`

**Call Flow**:
```
main.py / run_demo.py
    │
    ▼
pose_tracker.py (capture pose)
    │
    ▼
safety_rules.py (evaluate safety)
    │
    ▼
signal_generator.py (create JSON)
    │
    ▼
Output: JSON signal
```

### 2.2 Signal Generation Code

```python
def create_signal(safety_result):
    """
    Generate JSON signal from safety evaluation result.
    
    Args:
        safety_result: Dictionary containing:
            - is_safe: bool
            - violations: list of violation details
            - safety_score: float (0.0 - 1.0)
            - angles: dict of joint angles
    
    Returns:
        JSON string containing signal data
    """
    signal = {
        "signal_id": f"sig_{uuid.uuid4().hex[:8]}",
        "timestamp": time.time(),
        "signal_type": determine_signal_type(safety_result),
        "priority": determine_priority(safety_result),
        "data": {
            "trigger_rule": get_trigger_rule(safety_result),
            "current_value": get_current_value(safety_result),
            "threshold_value": get_threshold_value(safety_result),
            "joint_affected": get_joint_affected(safety_result),
            "severity": get_severity(safety_result)
        },
        "action_required": get_action(safety_result),
        "safety_score": safety_result.get("safety_score", 1.0),
        "metadata": {
            "frame_number": safety_result.get("frame_number", 0),
            "pose_confidence": safety_result.get("confidence", 0.0),
            "processing_time_ms": safety_result.get("processing_time", 0.0)
        }
    }
    return json.dumps(signal)
```

---

## 3. JSON FORMAT EXPLAINED

### 3.1 Complete Signal Structure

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
        "processing_time_ms": 8.3,
        "joints_detected": 17,
        "angles_calculated": 8
    }
}
```

### 3.2 Field Definitions

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `signal_id` | string | Unique identifier for this signal | "sig_8f3a2b1c" |
| `timestamp` | float | Unix timestamp of signal generation | 1699876543.256 |
| `signal_type` | enum | Safety status type | "SAFE", "WARNING", "STOP" |
| `priority` | int | Signal priority (0=highest) | 0, 1, 2, 3 |
| `data.trigger_rule` | string | Name of rule that triggered (if any) | "knee_angle_threshold" |
| `data.current_value` | float | Current joint angle value | 145.5 |
| `data.threshold_value` | float | Threshold that was exceeded | 140.0 |
| `data.joint_affected` | string | Joint that triggered violation | "right_knee" |
| `data.severity` | enum | Violation severity | "none", "low", "medium", "high" |
| `action_required` | enum | Recommended action | "CONTINUE", "SLOW_DOWN", "STOP" |
| `safety_score` | float | Overall safety score (0.0-1.0) | 0.75 |
| `metadata.frame_number` | int | Frame counter since start | 1245 |
| `metadata.pose_confidence` | float | Pose detection confidence (0.0-1.0) | 0.89 |
| `metadata.processing_time_ms` | float | Processing latency | 12.5 |

### 3.3 Signal Types

| Signal Type | Priority | Action Required | Description |
|-------------|----------|------------------|-------------|
| `STOP` | 0 | "STOP" | Critical violation - immediately stop exercise |
| `WARNING` | 2 | "SLOW_DOWN" | Approaching threshold - reduce movement |
| `SAFE` | 0 | "CONTINUE" | All constraints satisfied |
| `CAUTION` | 3 | "WAIT" | Uncertain data - wait for clearer input |

### 3.4 Severity Levels

| Severity | Description | Example |
|----------|-------------|---------|
| `none` | No violation detected | SAFE signal |
| `low` | Minor threshold approach | Angle at 95% of limit |
| `medium` | Threshold exceeded | Angle exceeds limit by <10° |
| `high` | Critical limit exceeded | Angle exceeds limit by >10° |

---

## 4. HOW UNREAL SHOULD CONSUME SIGNALS

### 4.1 Integration Architecture

```
┌────────────────────────┐         ┌─────────────────────────┐
│   PhysioSafe Python    │         │     Unreal Engine       │
│   Backend System       │         │     (Game Engine)       │
│                        │         │                         │
│  ┌──────────────────┐  │   TCP   │  ┌──────────────────┐   │
│  │ signal_generator │──┼─────────▶  │  C++ Plugin /    │   │
│  │   .py            │  │   JSON  │  │  Blueprint       │   │
│  └──────────────────┘  │         │  └────────┬─────────┘   │
│         │             │         │           │             │
│         ▼             │         │           ▼             │
│  ┌──────────────────┐  │         │  ┌──────────────────┐   │
│  │  JSON Signals    │  │         │  │  Parse JSON      │   │
│  │  (30 FPS)        │  │         │  │  → Map to UE    │   │
│  └──────────────────┘  │         │  └────────┬─────────┘   │
└────────────────────────┘         │           │             │
                                   │           ▼             │
                                   │  ┌──────────────────┐   │
                                   │  │  Trigger Action  │   │
                                   │  │  - Stop Motion   │   │
                                   │  │  - Play Sound    │   │
                                   │  │  - Show UI       │   │
                                   │  └──────────────────┘   │
                                   └─────────────────────────┘
```

### 4.2 Recommended Integration Methods

#### Method A: TCP Socket Connection (Recommended)

**Python Side** (already implemented in signal_generator.py):
```python
def send_signal(signal_data, host="127.0.0.1", port=9000):
    """Send signal via TCP socket to Unreal Engine."""
    import socket
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    try:
        sock.connect((host, port))
        sock.sendall(json.dumps(signal_data).encode('utf-8'))
    except Exception as e:
        logger.error(f"Failed to send signal: {e}")
    finally:
        sock.close()
```

**Unreal Engine Side** (C++ example):
```cpp
// FSignalReceiver.cpp
void FSignalReceiver::Connect(const FString& Host, int32 Port)
{
    if (FSocket* Socket = ISocketSubsystem::Get(PLATFORM_SOCKETSUBSYSTEM)->CreateSocket("TCP", "SignalSocket"))
    {
        TSharedRef<FInternetAddr> Addr = ISocketSubsystem::Get(PLATFORM_SOCKETSUBSYSTEM)->CreateInternetAddr();
        bool bIsValid;
        Addr->SetIp(*Host, bIsValid);
        Addr->SetPort(Port);
        
        if (Socket->Connect(*Addr))
        {
            UE_LOG(LogTemp, Log, TEXT("Connected to PhysioSafe backend"));
            // Start receiving thread
        }
    }
}

void FSignalReceiver::ParseSignal(const FString& JsonData)
{
    TSharedPtr<FJsonObject> JsonObject;
    TSharedRef<TJsonReader<>> Reader = TJsonReaderFactory<>::Create(JsonData);
    
    if (FJsonSerializer::Deserialize(Reader, JsonObject))
    {
        FString SignalType = JsonObject->GetStringField("signal_type");
        float SafetyScore = JsonObject->GetNumberField("safety_score");
        
        // Trigger appropriate action in Unreal
        if (SignalType == "STOP")
        {
            TriggerEmergencyStop();
        }
        else if (SignalType == "WARNING")
        {
            ShowWarningUI();
        }
    }
}
```

#### Method B: HTTP REST Endpoint

**Python Side**: Use Flask/FastAPI to serve signals
```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/signal', methods=['POST'])
def receive_signal():
    signal = request.json
    # Process signal in Unreal via HTTP
    return jsonify({"status": "received"})
```

#### Method C: File-Based Integration

**Python Side**: Write signals to JSON file
```python
# In signal_generator.py
with open("signals/latest.json", "w") as f:
    json.dump(signal_data, f)
```

**Unreal Side**: Monitor file changes using FFileHelper

---

## 5. EXPECTED FREQUENCY

### 5.1 Signal Generation Rate

| Metric | Value | Notes |
|--------|-------|-------|
| **Frame Rate** | 30 FPS | Processing at 30 frames per second |
| **Signal Rate** | Up to 30 signals/sec | One signal per frame |
| **Latency** | < 50ms end-to-end | From capture to Unreal receive |
| **Buffer** | 1 signal/frame | No buffering, real-time |

### 5.2 Performance Expectations

| Scenario | Expected Behavior |
|----------|-------------------|
| Normal operation | SAFE signals at 30/sec |
| Threshold approach | WARNING signals begin |
| Violation detected | STOP signal immediately |
| No pose detected | CAUTION signal |
| Camera failure | System exits gracefully |

---

## 6. FAILURE HANDLING RULES

### 6.1 Network Failure

| Failure | System Behavior | Recovery |
|---------|----------------|----------|
| Unreal not listening | Log error, continue processing | Auto-retry every 5 seconds |
| Connection timeout | Buffer last signal, continue | Retry connection |
| Socket closed | Log warning, attempt reconnect | Auto-reconnect up to 3x |

**Unreal Side Should**:
- Handle connection loss gracefully
- Implement heartbeat/keep-alive
- Log disconnection events

### 6.2 Data Failure

| Failure | System Behavior |
|---------|-----------------|
| Malformed JSON | Log error, skip frame |
| Missing fields | Use default values |
| Invalid values | Clamp to valid range |

### 6.3 Safety Failure (Critical)

| Scenario | Response |
|----------|----------|
| Detection failure | Default to SAFE, no action |
| Multiple violations | Report highest severity |
| Complete failure | Return STOP signal |

---

## 7. UNREAL SIDE IMPLEMENTATION CHECKLIST

### 7.1 Required Implementation

- [ ] Create socket listener actor in Unreal
- [ ] Implement JSON parsing for PhysioSafe signals
- [ ] Map signal types to Unreal actions
- [ ] Implement UI feedback (color codes, warnings)
- [ ] Add audio feedback for violations
- [ ] Implement emergency stop mechanism
- [ ] Add logging for debugging

### 7.2 Signal-to-Action Mapping

| Signal Type | Unreal Action |
|-------------|---------------|
| `STOP` | - Stop all player movement immediately<br>- Play emergency sound<br>- Show red warning overlay<br>- Disable exercise controls |
| `WARNING` | - Slow down movement speed by 50%<br>- Show yellow caution indicator<br>- Play warning sound<br>- Display limit approaching message |
| `SAFE` | - Continue normal operation<br>- Show green indicator<br>- Enable full movement |
| `CAUTION` | - Pause exercise<br>- Show "Waiting for clear signal" message<br>- Enable minimal movement only |

### 7.3 Debugging Checklist

- [ ] Verify network connectivity (ping Python server)
- [ ] Check JSON parsing in Unreal logs
- [ ] Monitor signal latency
- [ ] Test all signal types manually
- [ ] Verify safety score calculations
- [ ] Test reconnection after failure

---

## 8. CODE REFERENCE

### 8.1 Key Unreal Functions to Implement

```cpp
// Signal interpretation
void UPhysioSafeManager::ProcessSignal(FString JsonData)
{
    // 1. Parse JSON
    // 2. Extract signal_type
    // 3. Execute corresponding action
    // 4. Update UI/feedback
    
    if (SignalType == "STOP") {
        EmergencyStop();
    } else if (SignalType == "WARNING") {
        ShowWarning();
    } else if (SignalType == "SAFE") {
        AllowMovement();
    }
}

// Emergency response
void UPhysioSafeManager::EmergencyStop()
{
    // Disable all movement
    // Play sound
    // Show UI
    // Log event
}
```

### 8.2 Blueprint Integration

For visual scripting in Unreal:
1. Create Actor Blueprint "BP_PhysioSafeConnector"
2. Add TCP Socket listener component
3. On signal received → Parse JSON → Switch on signal_type
4. Call appropriate custom events for each action

---

## 9. TESTING INTEGRATION

### 9.1 Unit Test

Send test signals from Python:
```bash
# Test SAFE signal
echo '{"signal_type": "SAFE", "safety_score": 1.0}' | nc -l 9000

# Test STOP signal  
echo '{"signal_type": "STOP", "safety_score": 0.0}' | nc -l 9000
```

### 9.2 Integration Test

1. Run `python main.py` (PhysioSafe)
2. Start Unreal project with connector
3. Verify signals appear in Unreal logs
4. Trigger safety violations
5. Verify STOP signals received

---

## 10. SUPPORT AND DEBUGGING

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| No signals in Unreal | Wrong port or IP | Check host=127.0.0.1, port=9000 |
| JSON parse errors | Invalid UTF-8 | Ensure ASCII/UTF-8 encoding |
| High latency | Network delay | Use localhost, check firewall |
| Intermittent signals | Buffer issues | Increase receive buffer size |

---

*End of UNREAL_INTEGRATION_GUIDE.md*