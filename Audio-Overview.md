## Overview

Track8 is built around a **tape-style linear workflow** with:
- 8 audio tracks
- destructive editing (with multiple undo and 1 redo step)
- real-time FX and automation

---

## 🖥 Audio Overview Screen

<img width="900" alt="image" src="https://github.com/user-attachments/assets/2a01a8d7-0e1c-4040-8be6-0c5ada771fe6" />

### Controls

#### 🎛 Track Encoders
- Adjust **Volume / Pan / Scroll**
- Press encoder to switch mode:
  - VOLUME → level
  - PAN → stereo position
  - SCROLL → timeline navigation

#### 🔘 Track Buttons
- Select active track
- <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture> + `Track Button` → Mute / Unmute
- <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_audio-overview-dark.svg"><img alt="audio-overview" src="icons/individual/track8_audio-overview-light.svg" width="24"></picture> + `Track Button` → Solo / Un-solo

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

### Markers

- Markers can be given textual labels (e.g. "Verse", "Chorus")
- Touch marker to edit label
- In the marker edit screen you can:
  - Lock / Unlock marker - Locked markers are protected from deletion with clear all Markers (<picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_plus-dark.svg"><img alt="plus" src="icons/individual/track8_plus-light.svg" width="12"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_set-marker-dark.svg"><img alt="set-marker" src="icons/individual/track8_set-marker-light.svg" width="24"></picture>)
  - Change BPM at marker position (affects timeline grid and tempo-synced FX) -- changed BPM applies to all content after marker position or until next marker with BPM change (>= [v1.1.3](https://github.com/ThingstoneGmbH/Track8/releases/tag/v1.1.3))


---

## 📦 Clipboard System

- Cut/Copy/Paste (<picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_cut-area-dark.svg"><img alt="cut-area" src="icons/individual/track8_cut-area-light.svg" width="24"></picture> / <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_copy-area-dark.svg"><img alt="copy-area" src="icons/individual/track8_copy-area-light.svg" width="24"></picture> / <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_paste-at-position-dark.svg"><img alt="paste-at-position" src="icons/individual/track8_paste-at-position-light.svg" width="24"></picture>) always effects the area between two Markers
- Only **unmuted tracks** are included in Cut/Copy All Operations (<picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_plus-dark.svg"><img alt="plus" src="icons/individual/track8_plus-light.svg" width="12"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_cut-area-dark.svg"><img alt="cut-area" src="icons/individual/track8_cut-area-light.svg" width="24"></picture> / <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_plus-dark.svg"><img alt="plus" src="icons/individual/track8_plus-light.svg" width="12"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_copy-area-dark.svg"><img alt="copy-area" src="icons/individual/track8_copy-area-light.svg" width="24"></picture> )  
- The Clipboard is kept in Memory, and will be cleared when shutting down the device

The clipboard can hold 8 minutes of audio. This has following implications on the Workflow. 
- At most 8 minutes of audio can be Cut/Copied
- If you Cut/Copy Multiple tracks, the sum cant be greater than 8 minutes
  - Cut/Copy 8 tracks => The area can me 1 minute long
 

---

## 🚀 Undo / Redo 

For Audio there is an Undo Stack of 8 minutes.
- Every audio operation (record, cut, paste, nudge) moved the previous audio on the Undo stack
- As the Stack is capped at 8 minutes, older Undo steps get discarded
- As the Undo Stack has the same size as the Cut/Copy Limit, you can always undo once.

Redo was recently introduced in [v1.1.2](https://github.com/ThingstoneGmbH/Track8/releases/tag/v1.1.2)
- To Redo, hold <picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture> and push Encoder8
- You can Redo only once 

---

## 🎧 Monitoring Behavior

- The input signal is always routed / monitored through the selected track
- The input signal will be effected by the selected tracks TrackFX (<picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_shift-dark.svg"><img alt="shift" src="icons/individual/track8_shift-light.svg" width="24"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_plus-dark.svg"><img alt="plus" src="icons/individual/track8_plus-light.svg" width="12"></picture><picture><source media="(prefers-color-scheme: dark)" srcset="icons/individual/track8_master-fx-dark.svg"><img alt="master-fx" src="icons/individual/track8_master-fx-light.svg" width="24"></picture>) settings
- Monitoring can be disabled in the Project Settings 
  - for acoustic instruments for example
  - when using microphones/speakers to avoid feedback

---

## 🎚 Gain Staging (Important)

Typical flow:
Input Gain → Track Volume → Master FX → Mastering → Output

**Best practice:**
- Keep input clean (no clipping)
- Use Track Volume for balance
- Use Mastering for final loudness
