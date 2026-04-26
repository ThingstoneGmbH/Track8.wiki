# Editing MIDI

## 🖥 MIDI Edit (Notes)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/986e6ba0-d50e-4a7a-89cc-cf7b8857779e" />


---

## 🎹 Note Editing

### Editable Parameters

- Start
- Length
- Velocity
- Pitch (Note)

---

### Workflow

1. Select note
2. Press encoder (3–6)
3. Edit value
4. Press again to confirm

Unconfirmed edits are discarded when leaving screen.

---

## ⏱ Grid System

- Controls timing resolution
- Affects:
  - Step recording
  - Quantize
  - Nudge

---

## ➕ Step Recording

- Adds note at playhead
- Advances playhead automatically
- Length = grid size

---

## 🛠 MIDI Tools

![MIDI Edit Tools](images/midi_edit_tools.png)

### Quantize
- Snaps notes to grid
- Adjustable strength (%)

### Humanize / Swing
- Adds timing variation

### Velocity
- Scales note velocity

### Nudge
- Moves notes by grid

---

## 🎛 CC Editing

![MIDI CC Edit](images/midi_cc_edit.png)

### Behavior

- Draw via touchscreen
- Range: 0–127

### Types

- Defined CCs (standard)
- Undefined CCs (free)

---

### Special Cases

- Pedal CC → ON/OFF only (0/127)
- Pitch Bend → separate lane

---

### Clearing

- `Shift + Track 3` → Clear CC
- `Shift + Track 4` → Clear Pitch Bend