# How to Convert to PDF

This repo includes:
- **ski-research.md** — Full markdown document (best for reading in GitHub)
- **ski-research.html** — Beautifully formatted HTML (best for PDF conversion)

## Quick PDF Conversion (Choose One)

### Option 1: Browser Print-to-PDF (Easiest) ⭐

1. Download `ski-research.html` from this repo
2. Open it in your browser (Chrome, Firefox, Safari, Edge)
3. Press **Ctrl+P** (Windows/Linux) or **Cmd+P** (Mac)
4. Click "Save as PDF"
5. Done! ✓

**Result:** Professional 20+ page PDF with formatting, tables, and colors preserved

---

### Option 2: Online Conversion (No Download Needed)

1. Go to [html2pdf.com](https://html2pdf.com)
2. Paste the raw HTML URL: `https://raw.githubusercontent.com/bensocclawd/ski-research/master/ski-research.html`
3. Click "Convert"
4. Download PDF

---

### Option 3: Command Line (If You Have Tools)

**Using pandoc:**
```bash
pandoc ski-research.md -o ski-research.pdf --pdf-engine=xelatex
```

**Using wkhtmltopdf:**
```bash
wkhtmltopdf ski-research.html ski-research.pdf
```

**Using headless Chrome:**
```bash
google-chrome --headless --print-to-pdf=ski-research.pdf ski-research.html
```

---

## Recommended

**Browser Print-to-PDF** is the easiest and gives the best results with full formatting intact.

---

## File Sizes

- `ski-research.md` — 16 KB
- `ski-research.html` — 32 KB
- PDF (from HTML) — ~500 KB when converted

---

Questions? Check the README.md for quick summary.
