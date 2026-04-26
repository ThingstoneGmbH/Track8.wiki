# Effects & Mastering

Track8 uses a **two-stage FX system**:

1. Per-track FX
2. Global Master FX + Mastering

---

## 🖥 Master FX

<img width="900" alt="image" src="https://github.com/user-attachments/assets/69c253b2-a6ff-4043-a923-03a81fb68318" />

---

### Delay

- Time:
  - ms OR beat-synced
- Feedback
- Ping-pong width

---

### Reverb

- Size
- Width / Damp / Pre-delay / Gate

#### Algorithms

- Modern
- Hall
- Ambient
- Gated

---

### Compressor

- Visual feedback:
  - Green = pre
  - Red = post

⚠️ Red here can indicate DAC clipping if mastering is bypassed

---

## 🎚 Mastering Section

<img width="900" alt="image" src="https://github.com/user-attachments/assets/9667e838-b865-450f-87ff-3436b1633604" />


Access via → arrow from Master FX

---

### Chain

1. Input Gain
2. High-pass filter
3. Tape Drive (Drive + Thickness)
4. Low Shelf EQ
5. High Shelf EQ
6. HF Compressor
7. Stereo Enhancer
8. Output Gain

---

### Key Concept

- This is your **final shaping stage**
- Equivalent to mastering chain

---

## 🎛 Track FX

<img width="900" alt="image" src="https://github.com/user-attachments/assets/20f2cc0b-b952-4f77-8edf-c274d26825cf" />


- Access via `Shift-⚡︎` 

---

### Filter

- Multi-node system
- Frequency / Q / Gain

---

### Compressor

- Per-track dynamics
- Includes sidechain input

---

### Sends

- Delay Send
- Reverb Send

---

### Important Note

- Internal processing is **32-bit float**
- Red ≠ clipping (only >1.0 signal)

👉 Real clipping happens at final output