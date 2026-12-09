# Keyboard Input Capture Lab — Educational (Isolated VM Only)

⚠️ **DISCLAIMER**

This project is a **university lab exercise** demonstrating how keyboard
input capture works in an **isolated Virtual Machine environment**. It is
NOT intended for use against real users. Using it against users you do
not own is **illegal** and unethical.

---

## 📋 Overview

A Python script that captures keyboard input in a local VM and prints
the accumulated log to the console every few seconds. Demonstrates
input capture techniques in a controlled lab.

| Component | Description |
|-----------|-------------|
| `keyboard_listener_edu.py` | Main script |
| `pynput` | Cross-platform input monitoring library |
| `threading` | Timer for periodic reporting |

---

## 🎯 What This Lab Demonstrates

1. **Global keyboard hooks** — how OS-level input events are captured
2. **`pynput` library** — cross-platform input monitoring
3. **Key normalization** — converting special keys to readable text
4. **Threaded timers** — periodic log reporting
5. **Clean shutdown** — using `threading.Event` for safe exit

---

## 🛡️ Safety Measures

- ✅ **Local only** — no network, no file storage, no exfiltration
- ✅ Only tested in isolated **Host-Only VM network**
- ✅ Clear educational disclaimer
- ✅ Clean exit on Ctrl+C with final log output
- ✅ Neutral class name (`KeyboardListener`, not `Keylogger`)

---

## ⚙️ Requirements

- Python 3.8+
- `pynput`:
  ```bash
  pip3 install pynput
