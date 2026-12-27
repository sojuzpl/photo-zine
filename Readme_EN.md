# PhotoZineForge // A4 & US Letter ✂️📸

**PhotoZineForge** (`v3.1.0`) is a lightweight, minimalist web tool for automatic layout and imposition (arranging signatures on a press sheet) of micro photo zines. The application lets you quickly prepare an 8-page photographic publication from a single sheet of **A4** or **US Letter** paper, printed on one side.

The application runs 100% in the user's browser (client-side) – photos are never sent to any external server, guaranteeing full privacy and fast performance.

---

## 🚀 Key Features

* **Automatic Print Imposition (A4 / US Letter):** automatically arranges and rotates pages to match the single-sheet folding scheme (top row rotated 180°: pages 7, 6, 5, 4; bottom row 0°: pages 8, 1, 2, 3) with a **5 mm** safe margin (passe-partout).
* **Bulk & Single Photo Upload:** upload up to 8 images at once or assign an individual photo by clicking any cell in the grid, plus quick removal (`×`).
* **Interactive Drag & Drop (Smart Swap):** drag and swap photos between pages directly on the layout grid without losing cover text anchored to Page 1.
* **Cropping & Photo Scaling:** automatic crop axis detection (`X`/`Y`) based on image ratio and paper format, crop position slider, and photo scaling from **40% to 100%**.
* **Cover Personalization (Overlay):** title and subtitle placed directly over the full-page photo, typeface selection (`Sans-Serif`, `Serif`, `Monospace`), font size (`18–62 pt`), H/V block alignment, text color (black/white), and 9 background options (none + 8 colors).
* **Captions:** add captions on pages 2–8 with horizontal alignment (correctly positioned on 180° rotated pages as well).
* **QR Code on Page 8:** browser-side QR code generation via `EasyQRCodeJS` (1024×1024 px canvas) with selectable size (`20 / 27 / 35 / 40 mm`) and position (H/V).
* **Monochrome Filter:** global toggle that converts all photos to black and white in both the preview and PDF export.
* **Folding Instructions:** built-in popup with step-by-step instructions and the `instrukcja.jpg` diagram.
* **PDF Export (`jsPDF`):** generates a print-ready file (`zine-forge-a4.pdf` / `zine-forge-letter.pdf`). Cut lines and text are vector-based; photos are rasterized via Canvas as JPEG (~254 DPI) and the QR code as PNG.

---

## 🛠️ Running the App

No installation or build step is required – simply open `index.html` in a browser. An internet connection is needed for PDF export and QR code generation (`jsPDF 2.5.1` and `EasyQRCodeJS 4.5.0` are loaded from CDN).

---

## 📁 Project Structure

```text
photo-zine-forge/
├── index.html          # User interface structure (DOM)
├── style.css           # Visual layer and layout grid
├── app.js              # Business logic, state management, Canvas, QR & PDF export
├── icons/              # SVG icons for alignment and instruction controls
├── instrukcja.jpg      # Graphical technical diagram for folding the zine
├── README.md           # Project documentation (PL)
├── Readme_EN.md        # Project documentation (EN)
└── GEMINI.md           # Technical compendium, changelog & technical debt
```

---

## 📄 License

MIT © 2026 Zbigniew Pietras
