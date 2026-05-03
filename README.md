# 🧠 NLM PDF PRO V2 — AI-Powered PDF → PPTX Layout Restoration

<div align="center">

![Version](https://img.shields.io/badge/version-2.0-blue?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Gemini%202.5%20Flash-purple?style=for-the-badge)
![No Backend](https://img.shields.io/badge/backend-none%20required-orange?style=for-the-badge)

**A pure front-end tool that uses Google Gemini AI to extract text from PDFs with pixel-accurate bounding boxes and rebuild them as fully-editable PowerPoint files — completely in your browser.**

[Live Demo](#) · [How It Works](#how-it-works) · [Quick Start](#quick-start) · [Features](#features)

</div>

---

## ✨ What Makes This Special

Most PDF-to-PPTX tools either rasterise your slides (losing all editability) or produce garbled text with broken layouts. **NLM PDF PRO V2** takes a different approach:

1. **Gemini Vision OCR** — reads every text block, its position, font size, bold/colour properties
2. **Coordinate mapping** — translates pixel coordinates to precise PPTX percentage positions
3. **Editable output** — every word lands in a real PowerPoint text box, ready to edit
4. **Image inpainting** — optionally strips text from slide images for a clean visual background
5. **Magic Merge** — combines a text-content PPTX with a visual-template PPTX at the XML level

All processing happens **client-side**. Your files never leave your browser.

---

## 🚀 Quick Start

### 1. Get a Gemini API Key

Go to [Google AI Studio](https://aistudio.google.com/app/apikey) and generate a free API key.

### 2. Add Your Key

Open `index.html` and find line ~117:

```js
const apiKey = "";  // <-- 在此填入 Google AI Studio API Key
```

Paste your key between the quotes.

### 3. Open in Browser

Simply open `index.html` in any modern browser. No server, no `npm install`, no build step.

```bash
# Clone the repo
git clone https://github.com/Bruce0611/PDF2PPT-NLM-Pro.git
cd PDF2PPT-NLM-Pro

# Open directly (macOS / Linux)
open index.html

# Open directly (Windows)
start index.html
```

---

## 🗺️ How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│  STEP 1 — PDF Parse                                             │
│  PDF.js renders each page to a high-res canvas (2× scale)      │
│  → page thumbnails displayed in a zoomable grid                 │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 2 — Gemini Vision OCR                                     │
│  Each page image is sent to Gemini 2.5 Flash                   │
│  → returns JSON array: { text, box_2d, font_size,              │
│    is_bold, align, color }                                      │
│  Modes: Line-by-line / Paragraph / NotebookLM-optimised        │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│  STEP 3 — PptxGenJS Assembly                                    │
│  Coordinates mapped 0-1000 → percentage                        │
│  Each block becomes a positioned addText() call                 │
│  → downloads a fully-editable .pptx                            │
└─────────────────────────────────────────────────────────────────┘

OPTIONAL — Image Text Removal (Section 2)
  Gemini image generation model inpaints text regions
  → clean background PNG, exportable as its own PPTX

OPTIONAL — Magic PPTX Merge (Section 3)
  JSZip unpacks both files, grafts sp/pic/grpSp nodes
  from the text PPTX into the background PPTX at the XML level
```

---

## 🎛️ Features

| Feature | Description |
|---|---|
| **PDF High-Res Parse** | Renders pages at 2× scale for crisp OCR input |
| **Per-page paragraph mode** | Toggle paragraph grouping on individual pages |
| **Global paragraph mode** | Apply paragraph grouping to all pages at once |
| **NotebookLM Optimisation** | Special prompt tuning for NotebookLM-generated PDFs (dual-column layout, watermark handling) |
| **Line-by-line precision mode** | Maximum accuracy for dense text layouts |
| **Image Text Removal** | AI inpainting to strip text from slide images |
| **Batch processing** | Queue all images and process sequentially with rate-limit retry |
| **PPTX Magic Merge** | Transplant text content into a visual template at XML level |
| **Zoomable grids** | Independently zoom PDF preview and work-bench grids |
| **Rate-limit retry** | Exponential backoff (1s → 32s, 6 attempts) on API 429 errors |
| **Zero backend** | Everything runs in the browser — no server, no data upload |

---

## 📐 Architecture

```
index.html          Single-file application
│
├── PDF.js 3.11     PDF rendering engine (CDN)
├── PptxGenJS 3.12  PowerPoint generation (CDN)
├── JSZip 3.10      ZIP/PPTX manipulation (CDN)
├── Tailwind CSS    Utility-first styling (CDN)
└── Gemini API      Vision OCR + Image generation (Google)
    ├── gemini-2.5-flash-preview   → OCR / text extraction
    └── gemini-2.5-flash-image-preview → image inpainting
```

---

## 🖥️ UI Walkthrough

### Section ①  PDF High-Resolution Parse

- Drop or click to load a PDF
- Hover any page to reveal: **＋** (send to workbench) · **段落辨識** toggle · **×** (remove page)
- Use **一鍵開啟全部段落** to enable paragraph mode on all pages
- Hit **視覺還原 PPTX** to run OCR and download the result

### Section ②  Image Text-Removal Workbench

- Import images directly or send pages from Section ①
- Each card shows original (top) and cleaned result (bottom)
- **去文字處理** — single item · **批次去文字** — all queued items
- Export all cleaned images as a PPTX template

### Section ③  PPTX Magic Merge

- Load the text PPTX (from Section ①) and a visual template PPTX (from Section ②)
- The merger walks each slide's `<spTree>`, copies every `sp / grpSp / graphicFrame / pic` node from the text file into the background file
- Download the merged result

---

## ⚙️ Configuration

| Constant | Default | Description |
|---|---|---|
| `apiKey` | `""` | Your Google AI Studio API Key |
| `MODEL_OCR` | `gemini-2.5-flash-preview-09-2025` | Model used for text extraction |
| `MODEL_IMAGE` | `gemini-2.5-flash-image-preview` | Model used for image inpainting |

---

## 🔒 Privacy

- **No server involved.** All file processing is done in-browser via JavaScript.
- API calls go directly from your browser to `generativelanguage.googleapis.com`.
- Your PDF and image data are sent only to Google's Gemini API using your own key.
- Nothing is stored, logged, or transmitted anywhere else.

---

## 🛠️ Development

This is an intentionally single-file project. No build tool is needed.

```bash
# Edit and preview — just open the file
code index.html   # or any editor
```

If you'd like to contribute:
1. Fork the repository
2. Make your changes to `index.html`
3. Open a Pull Request with a clear description

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

<div align="center">
Made with ☕ by <a href="https://github.com/Bruce0611">Bruce0611</a> · Powered by Google Gemini
</div>
