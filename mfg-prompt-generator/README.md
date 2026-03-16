# 製造流程圖 Prompt 產生器 🏭

A professional **Manufacturing Process Flow Diagram Prompt Generator** built as a single-page web app. Designed for engineers and production planners to quickly generate AI image prompts for industrial flow diagrams.

![screenshot](https://img.shields.io/badge/UI-Dark%20Theme-1a1c2e?style=flat-square) ![license](https://img.shields.io/badge/License-MIT-blue?style=flat-square) ![html](https://img.shields.io/badge/Stack-HTML%20%2F%20TailwindCSS%20%2F%20Vanilla%20JS-38bdf8?style=flat-square)

## ✨ Features

- **Product Info Input** — enter product name and text description, or upload a reference photo
- **Manufacturing Stage Tags** — 27 professional process stages (SMT, AOI, FCT, RF, Burn-In, etc.) with multi-select support
- **Extra Annotation Tags** — add overlays like AGV paths, safety signs, operator sketches, dashboards
- **Auto-generated English Prompt** — outputs a structured prompt enforcing English-only labels for AI image tools
- **One-click Copy** — copies the full prompt to clipboard instantly
- **Reset** — clears all selections back to defaults

## 🚀 Quick Start

No build step required. Just open the HTML file in any modern browser:

```bash
git clone https://github.com/YOUR_USERNAME/mfg-prompt-generator.git
cd mfg-prompt-generator
open index.html   # macOS
# or double-click index.html on Windows
```

Or deploy instantly to **GitHub Pages**:

1. Go to your repo → **Settings** → **Pages**
2. Set source to `main` branch, `/ (root)`
3. Your app will be live at `https://YOUR_USERNAME.github.io/mfg-prompt-generator/`

## 🖥️ Usage

1. **(Optional)** Enter a product name and/or description, or upload a product photo
2. **Select process stages** in the order they appear on the production line
3. **Select extra annotations** as needed
4. **Copy** the generated English prompt
5. Paste into an AI image generator (Midjourney, DALL·E, Stable Diffusion, Kling, etc.)

## 📋 Supported Process Stages

| Stage | Code |
|---|---|
| Material Warehouse | OQC/IQC |
| SMT Stencil Adjustment | SMT Soldering |
| X-Ray Inspection | AOI |
| First Article Inspection | Injection Molding |
| Factory Mode (FDM) | Function Test (FCT) |
| RF Radio Test | Cosmetic Coating |
| Burn-In Test | Visual Inspection |
| Battery Charging | Waterproof Test |
| Laser Marking | SWDL/User Mode |
| MMI Check | AGV Transport |
| MES Integration | Package Reliability |
| OBA | Shipping |
| ...and more | |

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Structure |
| [Tailwind CSS](https://tailwindcss.com/) (CDN) | Styling |
| [Font Awesome](https://fontawesome.com/) 6.4 (CDN) | Icons |
| [Google Fonts](https://fonts.google.com/) | Noto Sans TC + Fira Code |
| Vanilla JavaScript | Logic, no frameworks |

## 📁 Project Structure

```
mfg-prompt-generator/
├── index.html        # Main application (self-contained)
├── README.md         # This file
├── LICENSE           # MIT License
└── .gitignore        # Standard web gitignore
```

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

## 📄 License

[MIT](./LICENSE)
