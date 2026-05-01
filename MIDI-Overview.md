Track8 treats MIDI similarly to audio:
- Linear timeline (linked to the audio timeline)
- Per-track editing with Cut/Copy/Paste
- Real-time + step recording (MIDI Edit view)

---

## 🖥 MIDI Overview

<img width="900" alt="image" src="https://github.com/user-attachments/assets/e71a8634-c2ed-4276-8173-b2e348ba9439" />


### Track Behavior
Track8 aims to make Midi routing as simple as possible. Instead of listing all connected Midi devices Track8 introduces a Track to MIDI Channel mapping.

- Each track = one MIDI channel
- MIDI input → always routed to **active track**
  - It does not matter on which MIDI Channel incoming notes/CCs are
  - Channel Information of Incoming MIDI Signals is discarded and always routed to the selected Track

---

## 🎛 Encoders

- Select:
  - Output Channel (1–16)
  - MIDI Offset

Press encoder to toggle mode.

---

## 📊 Indicators

### Input Activity
- Shows incoming MIDI channel

### Output Activity
- Shows outgoing MIDI activity

### Clipboard
- Same behavior as audio
  - The indicator highlights the origin Track of the clipboard content
  - Cut/Copy always adheres to the regions defined by Markers
  - Paste always inserts at **Playhead** position

---

## 🔁 Loop & Punch

- Same concept as audio workflow
- Applies to MIDI recording

---
