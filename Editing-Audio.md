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
| 2 | Scroll resolution (ms / grid) |
| 7 | Zoom (0.25x → 2048x) |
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
- Automated Values are rendered **green**
- Multiple automation lanes can coexist


---

### 🧹 Clearing Automation

- Selectively delete an automation with <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture> + **touchscreen**
- Delete all automation
  - Volume: <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture> + Track Button 1
  - Pan: <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture> + Track Button 2
  - TrackFx: <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture> + Track Button 3
    - TrackFx need to be cleared individually, <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture> + Track Button 3 only clears the selected TrackFx

---

## ✂️ Region Editing

<img width="900" alt="image" src="https://github.com/user-attachments/assets/70d1c7d3-b78f-4d9a-ae7e-11d66293e489" />

Region Editing allows for fine grained editing of a single Track. In this mode you are not bound to the Regions set by Markers. 

### Workflow

1. Select start position
2. Select end position
3. Apply:
   - Cut
   - Copy
   - Paste

### Rules

- Paste always happens at **playhead**
- Cut and Copy Operations only affect selected region

---

## ↔️ Nudge Editing

<img width="900" alt="image" src="https://github.com/user-attachments/assets/3974134b-d52f-4cdc-9b1b-69b6cf9f5f1d" />

Nudge moves selected audio on the timeline. The changes can be pre listened without committing the edit to tape. 

### Behavior

- Select start/end position with Encoders 5/6
- Move the audio by turning Encoder 4
- Highlighted region = active nudge
- Pre listen the change by pressing play (It's useful to create a loop region around that change, so you can listen to the change repeatedly) 
- Confirm the change by pushing Encoder 4

### Cancel

- Switch screen OR
- Press Track Button 8

---




