# 💻 Retro Terminal Boot-Up Version 2: Happy New Year 2027

A developer-themed New Year greeting that simulates a vintage CRT terminal booting up to welcome 2027. Features authentic phosphor glow, scanlines, typewriter effects, and ASCII art.

![Tech Stack](https://img.shields.io/badge/Tech-Vanilla_JS_+_CSS-brightgreen?style=flat-square)

## 🖥️ Features

- **Authentic CRT Effects**: CSS-based scanlines, screen curvature vignette, and subtle flicker animation
- **Phosphor Green Aesthetic**: Classic terminal color scheme with realistic text glow/shadow
- **Async Boot Sequence**: Sequential typewriter output using modern `async/await` for clean, readable code
- **Animated Progress Bars**: Block-character progress indicators with percentage counters
- **ASCII Art Rendering**: Large-scale 2027 ASCII banner rendered as a "graphics buffer flush"
- **Responsive**: ASCII art scales via `clamp()` for mobile compatibility
- **Zero Dependencies**: Pure HTML/CSS/JS — no frameworks, no build tools, no CDN requests

## 🚀 Quick Start

No installation required. This is a single static file.

1. Save the code as `index.html`
2. Open in any modern browser
3. Watch the boot sequence play automatically

> ⚠️ **Note**: The flicker animation is intentionally subtle. If you are sensitive to screen flickering, you can disable it by removing the `animation: flicker` property on `#terminal-container` in the CSS.

## 🎨 Customization Guide

| What to Change | Where to Find It | Example |
|---|---|---|
| Terminal color | `:root > --phosphor-main` | Change to `#ffb000` for amber |
| Typing speed | `typeText()` calls in `bootSequence()` | Lower number = faster typing |
| Progress bar duration | `showProgress()` second argument | `2000` for slower fill |
| Greeting message | `FINAL_MSG` constant | Edit the ASCII-bordered text |
| ASCII art | `ASCII_2027` constant | Use any ASCII art generator |
| Scanline density | `body::after > background-size` | Change `4px` to `2px` for finer lines |

## 🏗️ Architecture Notes

- **Sequential Execution**: The entire boot sequence uses `async/await` with a `sleep()` utility. This makes the sequence read top-to-bottom like a script, making it trivial to reorder or add new boot steps.
- **DOM Management**: Each line creates a new `<div>` rather than appending to innerHTML. This prevents reflow issues and keeps the cursor animation isolated per-line.
- **Auto-scroll**: `container.scrollTop = container.scrollHeight` is called after every character and progress update to maintain the terminal illusion.
- **Performance**: All visual effects (scanlines, vignette, flicker) are pure CSS compositing operations, keeping the JS thread free for the typewriter timing.

## 📄 License

MIT — Fork it, mod it, send it to your dev friends for New Year 2027.
