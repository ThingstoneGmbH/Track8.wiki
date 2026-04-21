# Audio Workflow

## Overview

Track8 is built around a **tape-style linear workflow** with:
- 8 audio tracks
- destructive editing (with undo)
- real-time FX and automation

---

## 🖥 Audio Overview Screen

> [!NOTE]
--> PMM: I suggest replacing the image below with image from p. 8 of the PDF manual (including labels) <--

<img width="900" alt="image" src="https://github.com/user-attachments/assets/58be5741-7893-4827-9e33-e358128f1534" />

### Controls

#### 🎛 Track Encoders
- Adjust **Volume / Pan / Scroll**
- Press encoder to switch mode:
  - VOLUME → level
  - PAN → stereo position
  - SCROLL → timeline navigation

#### 🔘 Track Buttons
- Select active track
- `Shift + Track Button` → Mute / Unmute

---

### 📊 Meters & Indicators

#### Input Level
- Shows incoming signal of selected track
- ⚠️ Avoid red → clipping

#### Post FX Level
- Shows signal after:
  - Filter
  - Compressor

#### Output Level
- Final mix after Master FX
- ⚠️ This is your final headroom check

#### Clipboard Indicator
- Shows which track content was copied from

---

### ⏱ Timeline Indicators

- Time Position
- Beat Position
- Loop / Punch markers
- Streaming state
- SSD usage

---

## 🎚 Gain Staging (Important)

Typical flow:
Input Gain → Track Volume → Master FX → Mastering → Output


**Best practice:**
- Keep input clean (no clipping)
- Use Track Volume for balance
- Use Mastering for final loudness

---

## 📦 Clipboard System

- Copy/paste works between tracks
- Only **unmuted tracks** are included in "Copy All"
- Clipboard persists until overwritten

---

## 🎧 Monitoring Behavior

- Monitoring happens per track
- Controlled via Settings (Monitoring ON/OFF)
- Important when using microphones (feedback risk)