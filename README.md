<p align="center">
  <a href="https://www.yhatepdf.site"><img src="marketing/assets/yhatepdf-launch-hero-v3.png" width="100%" alt="Why hate PDF? PDFs weren't the problem. Bad PDF tools were."></a>
</p>

<p align="center">
  <a href="https://www.yhatepdf.site"><b>Open yHatePDF</b></a> ·
  <a href="https://www.yhatepdf.site/tools/studio">PDF Studio</a> ·
  <a href="https://www.yhatepdf.site/extension">Chrome extension</a> ·
  <a href="https://ilovemd.online">iLoveMD, the twin brother</a>
</p>

# yHatePDF

**PDFs weren't the problem. Bad PDF tools were.**

You want to merge two files. The website wants an upload, an account, a daily limit and a watermark. For two files, bro.

yHatePDF is 52 PDF tools that run inside your browser. Your document is never uploaded to us, because there is no server waiting for it. Open a tool, do the job, download, done.

- **Private:** files are read, edited and saved on your own device.
- **Free:** no account, no watermark.
- **Page-level control:** see the real pages, then reorder, rotate, duplicate or delete them before you export.
- **Honest:** if a conversion can't keep something, the tool tells you before you download.

## The tools

| | |
|---|---|
| **Organize** | Merge, split, organize, rotate, crop, resize, reverse, duplicate, delete or extract pages, odd or even pages |
| **Convert from PDF** | JPG, PNG, WebP, ZIP of images, text, Markdown, HTML, Word, Excel, PowerPoint |
| **Convert to PDF** | Word, Excel, PowerPoint, HTML, Markdown, CSV |
| **Edit** | Sign, annotate, edit, watermark, page numbers, headers and footers, flatten, grayscale, invert |
| **Create** | Images to PDF, scan with your camera, write a new PDF |
| **Security** | Password protect (AES-256), unlock with your password, redact, inspect or remove metadata |
| **Utilities** | Compress, OCR, compare two PDFs, repair, extract images, remove blank pages |

**PDF Studio** is the one to try first. Mix pages from several files, add text, images, signatures, highlights and redactions, then export once.

## What it can't do

Better you hear it from me:

- **Office conversions carry the content, not the design.** Word and Excel files come across as text and tables, without the original layout, images or charts. PDF to PowerPoint gives you slides as pictures.
- **OCR reads English only** for now.
- **Signatures are visual.** They look like your sign on the page. They are not certificate-based digital signatures.
- **Redaction turns that page into an image,** so the covered text is really gone, and the rest of that page stops being selectable too.
- **Compression doesn't do magic.** If your file can't get smaller, it says so.

## How it works

| Job | Done by |
|---|---|
| Reading and previewing pages | [PDF.js](https://mozilla.github.io/pdf.js/) |
| Building and editing PDFs | [pdf-lib](https://pdf-lib.js.org/) |
| Encrypting and unlocking | [qpdf](https://qpdf.sourceforge.io/), compiled to WebAssembly |
| OCR | [Tesseract.js](https://tesseract.projectnaptha.com/) |
| Word, Excel, PowerPoint | docx, mammoth, ExcelJS, PptxGenJS |
| The app itself | Next.js, React, TypeScript, Tailwind |

Want to check the privacy claim? Open your browser's network tab, run any tool, and look for your file. You won't find it. The only thing that goes out is a Google Analytics page visit.

## Run it yourself

You need Node 22.13 or newer.

```bash
git clone https://github.com/ChawlaBhai/yHatePdf.git
cd yHatePdf
npm ci
npm run dev
```

Then open http://localhost:5173.

Where things live:

```
app/                    pages, one route per tool at /tools/<id>
components/             the workspaces: PDF tools, Studio, scan, signature, security
lib/tool-registry.ts    the list of all 52 tools
lib/pdf-client.ts       the PDF work itself
extension/              the Chrome extension
```

## Chrome extension

It opens any tool from your toolbar, or PDF Studio with `Alt+Shift+Y`. It asks only for the context menu and storage permissions, so it can't read your tabs or history. To install it by hand, open `chrome://extensions`, turn on Developer mode, choose **Load unpacked** and pick the `extension` folder.

## Found a bug?

[Open an issue](https://github.com/ChawlaBhai/yHatePdf/issues) with the tool's name and what went wrong. Please don't attach private documents.

---

Built by [Sahaj Chawla](https://sahaj.1way.dev), who genuinely hated PDFs. If it saved you some time, [buy me a chai](https://www.buymeacoffee.com/13sahajchawla).
