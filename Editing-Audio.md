# Editing Audio

Track8 uses a **destructive editing model**:
- Edits are written directly to WAV files
- Undo is available
- No hidden clips or regions



>[!IMPORTANT]
>
> Unlike DAWs:
>
> - No clips
> - No non-destructive edits
> - Everything modifies the underlying audio
>
> 👉 This is intentional (tape workflow)



## 🖥 Audio Edit (Volume / Pan)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/19845f78-c207-4414-bf5a-6ab826d89350" />



### Encoders

| Encoder | Function |
|--------|---------|
| 1 | Select Track |
| 2 | Jump resolution (ms / grid) |
| 7 | Zoom (1x → 2048x) |
| 8 | Scroll timeline |

---

## 🎛 Automation

You can draw automation for:

- Volume
- Pan
- Track FX:
  - Filter
  - Compressor
  - Sends

### Behavior

- Automation is drawn via **touchscreen**
- Active automation = **green**
- Multiple automation lanes can coexist

---

### 🧹 Clearing Automation

- `Shift + Track 1` → Clear Volume
- `Shift + Track 2` → Clear Pan
- `Shift + Track 3` → Clear Track FX

---

## ✂️ Region Editing

<img width="900" alt="image" src="https://github.com/user-attachments/assets/70d1c7d3-b78f-4d9a-ae7e-11d66293e489" />

TODO: Describe how to switch between single track and multi-track editing

### Workflow

1. Select start position
2. Select end position
3. Apply:
   - Cut
   - Copy
   - Paste

### Rules

- Paste always happens at **playhead**
- Operations only affect selected region

---

## ↔️ Nudge Editing

TODO: screenshot of nudge editing interface

<img width="900" alt="image" src="https://github.com/user-attachments/assets/3974134b-d52f-4cdc-9b1b-69b6cf9f5f1d" />

### What it does

- Moves selected audio by grid amount; change grid amount via encoder 2

### Behavior

- Preview before commit
- Highlighted region = active nudge
- Confirm via press of the "Nudge" encoder

### Cancel

- Switch screen OR
- Press nudge selector

---

## :clipboard: Clipboard Modifier Actions

<img width="900" alt="image" src="https://github.com/user-attachments/assets/af777aeb-7710-473b-a0da-c86fc9e3ce1d" />

This is a new feature introduced in [1.1.3](https://github.com/ThingstoneGmbH/Track8/releases/tag/v1.1.3)

- To activate touch the "Clipboard" icons in the lower left corner of the screen
- Once activated you can perform the following actions on the contents of the clipboard:

  - VOLUME: VOLUME, PAN, FADE
  - TIME: SPEED, REPITCH, WARP
  - REVERSE: REVERSE, SHUFFLE, STUTTER
  - CRUSH: BITCRUSH, SAMPLE REDUCTION


