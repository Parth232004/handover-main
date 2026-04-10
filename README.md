# PhysioSafe - Backend Safety Engine
## Sports AI / Physio Intelligence for VR Physiotherapy

---

### 🎯 What is PhysioSafe?

PhysioSafe is a **backend safety intelligence engine** for VR physiotherapy applications. It performs:
- Real-time pose tracking from webcam
- Safety constraint evaluation
- Signal generation for Unreal Engine integration

---

### 🚀 Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/Parth232004/handover-main.git
cd handover-main

# 2. Install dependencies
pip install opencv-python mediapipe numpy

# 3. Run Demo Mode (no camera required)
python run_demo.py

# 4. Run Real Mode (with webcam)
python main.py
```

---

### 📚 Documentation

| File | Purpose |
|------|----------|
| [REVIEW_PACKET.md](REVIEW_PACKET.md) | System overview - start here! |
| [SETUP_AND_RUN.md](SETUP_AND_RUN.md) | Setup and run instructions |
| [CODEBASE_MAP.md](CODEBASE_MAP.md) | File-by-file reference |
| [TESTING_GUIDE.md](TESTING_GUIDE.md) | How to test the system |
| [UNREAL_INTEGRATION_GUIDE.md](UNREAL_INTEGRATION_GUIDE.md) | Connect to Unreal Engine |
| [FAQ.md](FAQ.md) | Common questions & troubleshooting |
| [SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md) | System architecture details |
| [CLEAN_RUN_PROOF.md](CLEAN_RUN_PROOF.md) | Verification and proof |

---

### 🔄 How It Works

```
User Movement → Webcam → Pose Detection → Angle Calculation → Safety Evaluation → Signal → Unreal Engine
```

1. **Pose Capture** - Detects 17 body joints using MediaPipe
2. **Angle Calculation** - Computes 8 joint angles
3. **Safety Evaluation** - Checks against safety thresholds
4. **Signal Generation** - Outputs JSON signals (SAFE/WARNING/STOP)

---

### 📊 Signal Types

| Signal | Action | Meaning |
|--------|--------|---------|
| `SAFE` | CONTINUE | All constraints satisfied |
| `WARNING` | SLOW_DOWN | Approaching threshold |
| `STOP` | STOP | Critical violation detected |
| `CAUTION` | WAIT | No pose / low confidence |

---

### 💻 Requirements

- Python 3.8+
- OpenCV 4.5+
- MediaPipe 0.8+
- NumPy 1.20+
- Webcam (for real mode)

---

### 📖 Quick Links

- **New to the project?** Start with [REVIEW_PACKET.md](REVIEW_PACKET.md)
- **Need to run the system?** See [SETUP_AND_RUN.md](SETUP_AND_RUN.md)
- **Having issues?** Check [FAQ.md](FAQ.md)
- **Want to integrate with Unreal?** Read [UNREAL_INTEGRATION_GUIDE.md](UNREAL_INTEGRATION_GUIDE.md)

---

### 📝 License

This is the system handover documentation for PhysioSafe Backend Safety Engine.

---

*For questions, refer to FAQ.md or the detailed documentation files.*