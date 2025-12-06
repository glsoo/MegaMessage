# 📘 MegaMessage – Unified Wiki Specification
### _Minecraft 1.8.9 Client‑Side Chat Rendering Engine_

This page serves as the **single, unified, technical wiki document** for the entire MegaMessage MiniMessage Engine.  
It does have an API, meaning another mod can directly use this as a library to implement MegaMessage into their own modification.

---

# 🏷 Overview

MegaMessage is a **client-side chat rendering engine** for Minecraft 1.8.9 supporting:

- MiniMessage-style markup  
- RGB colors + gradients  
- Decorations (bold, italic, underline, etc.)  
- Hover & click events  
- Custom animations  
- Unicode motion effects  
- Outlines, glow, borders  
- Custom fonts & emojis  
- Player face rendering  
- Alignment tags  
- UI elements inside chat (buttons, toggles, inputs, dropdowns, sliders)  

Everything renders client-side, requiring no server modifications.

---

# 🧩 System Architecture

MegaMessage uses a four-stage pipeline:

```
Raw Text Input
    ↓
Tokenizer
    ↓
AST (Abstract Syntax Tree) Builder
    ↓
Renderer (Chat Components, Fonts, Colors, Animations, UI)
```

### **Tokenizer**
- Reads `<tag>` and `</tag>` structures  
- Extracts attributes: `color=#rrggbb`, `speed=3`, `padding=4`  
- Produces token stream

### **AST Builder**
- Converts tokens into hierarchical nodes  
- Ensures nesting correctness  
- Ignores invalid tags safely

### **Renderer**
- Converts nodes into:
  - Minecraft `IChatComponent` structures
  - RGB rendering instructions
  - Custom font draw calls
  - Animation metadata
  - UI components

---

# 🎨 Color & Text Formatting

## RGB Color
```
<color:#ff8800>Hello</color>
<rgb:#12abef>Test</rgb>
```

## Gradients
```
<gradient:#f00:#0f0:#00f>Gradient Text</gradient>
```

## Rainbow
```
<rainbow>Rainbow Text</rainbow>
```

## Decorations
```
<bold>Bold</bold>
<italic>Italic</italic>
<underlined>Underline</underlined>
<strikethrough>Strike</strikethrough>
<obfuscated>Randomized</obfuscated>
```

Underline & strike are rendered manually by drawing lines under characters.

---

# 🖱 Hover & Click Events

## Hover
```
<hover:show_text:"Hello!">Hover me</hover>
```

## Click
```
<click:run_command:"/spawn">Spawn</click>
<click:open_url:"https://example.com">Site</click>
```

---

# 🔗 Insertion Events
```
<insertion:"Text to insert">Click me</insertion>
```

---

# 🔥 Custom Animations (Full Set)

Animations update on each render tick.

| Animation | Tag | Behavior |
|----------|------|----------|
| Wave | `<wave>` | Sine wave vertical motion |
| Shake | `<shake:strength>` | Random jitter |
| Pulse | `<pulse:scale>` | Scaling up/down |
| Spin | `<spin speed=n>` | Character rotation |
| Typewriter | `<typewriter:40ms>` | Sequential reveal |
| Slide | `<slide:left>` | Slide-in motion |
| Rise | `<rise>` | Upward reveal |
| RainbowWave | `<anim:rainbowwave>` | Wave + rainbow color |
| Fire | `<anim:fire>` | Flickering warm colors |
| Ice | `<anim:ice>` | Blue shimmering |
| Wobble | `<wobble>` | 3D tilt |
| Lightning | `<lightning>` | Flashing light effect |

---

# 🌀 Unicode Motion Effects

Purely visual animated effects:

```
<ripple>Ripple Motion</ripple>
<spiral>Spiral Motion</spiral>
<orbit>Orbiting Motion</orbit>
```

These adjust character offset paths.

---

# ✨ Outlines, Glow & Borders

## Outline
```
<outline:#000000>Text</outline>
```
Draws text at 4 offsets + main to create an outline.

## Glow
```
<glow:#44aaff>Glowing Text</glow>
```
Glow uses blurred multi-pass shading.

## Border Box
```
<border:#222 padding=4>Important</border>
```

---

# 🅵 Font System

Supports multiple custom fonts:

```
<font:minecraftia>Hello</font>
<font:pixel>Retro</font>
<font:twemoji>❤️</font>
```

Features:

- Bitmap/atlas-based fonts  
- Emoji sheets  
- Per-font spacing & metrics  
- Inline switching  

---

# 🖼 Player Face Rendering

```
<playerface:Steve scale=1.2>
<playerface:${player}>
```

Implementation details:

- Loads player skin  
- Extracts head + overlay  
- Draws as inline image  
- Optional scaling/border  

---

# 🧱 Alignment & Layout

```
<center>Centered text</center>
<right>Right aligned</right>
```

Default alignment is left.

---

# 💠 UI Elements in Chat  
These elements behave like GUI widgets but live inside chat.

## Buttons
```
<button:run_command:/spawn>[ Spawn ]</button>
```

## Toggles
```
<toggle:key=pvp>PvP Mode</toggle>
```

## Dropdowns
```
<select:key=color>
  <option value=red>Red</option>
  <option value=blue>Blue</option>
</select>
```

## Input Boxes
```
<input:key=name placeholder="Enter name">
```

## Sliders
```
<slider:key=volume min=0 max=100>Volume</slider>
```

### How UI Works
- Each UI tag converts to a clickable area  
- MegaMessage tracks UI state internally  
- Renderer updates the visual representation  
- Clicks trigger state changes or commands  

---

# 🧪 Example Usage

```
<gradient:#FF0044:#4400FF>
  <bold>Welcome</bold> <wave>${player}</wave>
  <playerface:${player} scale=1.1>

  <glow:#44aaff><center>Server News</center></glow>

  <button:run_command:/spawn>[ Spawn ]</button>
  <toggle:key=pvp>PvP Mode</toggle>

  <fire><shake:2>Danger zone!</shake></fire>
</gradient>
```

---

# ⚠ Limitations

- Effects are **client-side only**  
- Other players need MegaMessage to view enhanced chat  
- Images, fonts, and faces load asynchronously  
- UI elements obey server permission boundaries  

---

# 📄 License
MIT License (unless specified otherwise)

This concludes the **single unified wiki/spec page** for MegaMessage.
