# Tempo

Tempo is an offline speed reader for Chrome. Open a PDF or EPUB, set your pace, and read one word or a short phrase at a time. Switch to **Text** to reread a passage, then click any word to pick up from there.

Try it with the built-in sample, *The Art of Attention*. Press **Space** to start at 300 words per minute (WPM), then use **↑** and **↓** to find a comfortable speed.

## Getting started

Choose either version. Both run offline without an account or a build step. Each keeps its own library and reading progress.

### Standalone HTML

1. Download `Tempo.html`. On GitHub, open the file and select **Download raw file**.
2. Open the downloaded file in Chrome.
3. Select **Import book** or drag a PDF or EPUB onto the reader.

Keep the HTML file in the same location. Moving or renaming it may prevent Chrome from finding your saved library.

### Chrome extension

1. Download and extract `Tempo-Chrome.zip`. If you already have the unpacked extension files, use the folder containing `manifest.json`.
2. Open `chrome://extensions` in Chrome and enable **Developer mode**.
3. Select **Load unpacked** and choose the folder containing `manifest.json`.
4. Open Chrome’s **Extensions** menu and select **Tempo — Speed Reader**. The reader opens in a new tab.

Keep the extracted folder in place while the extension is installed. Pin Tempo in the Extensions menu for one-click access.

## Reading a book

- **Focus mode** displays one to five words at a time. With one word selected, Tempo can hold a highlighted letter at a fixed point between two guides. You can hide the guides, the highlight, or the surrounding words.
- **Text mode** shows the surrounding passage and highlights your current position. Click a word to pause there, then switch back to Focus and press **Space** to resume.
- **Navigation** lets you drag the progress bar, step one word at a time, or use the curved arrows to skip ten words. Click the chapter or page title below the book name to open **Contents** and revisit bookmarks.
- **Library** lets you reopen or remove imported books. Tempo saves your place automatically and pauses when you switch tabs.

## Settings

Click the sliders icon in the top bar or the WPM number beside the playback controls.

| Setting | Options |
| --- | --- |
| Reading speed | 50–1,500 WPM in steps of 25 |
| Words at a time | 1–5 |
| Pacing | Extra time at punctuation and on long words, independently adjustable |
| Typeface | Lora, Sans, or Mono |
| Appearance | Adjustable font size and Light, Sepia, or Dark themes |
| Focus aids | Highlighted letter, focus guides, and surrounding words |

The time remaining is an estimate based on your selected WPM. Extra pauses can make a session longer.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Play or pause |
| ← / → | Move back or forward one word |
| ↑ / ↓ | Increase or decrease speed by 25 WPM |
| B | Add or remove a bookmark |
| F | Enter or exit fullscreen |

## Privacy and storage

Tempo extracts text in your browser. It does not upload your books or sync them across devices. The extension requests no special Chrome permissions.

Extracted text is stored in IndexedDB. Settings, bookmarks, and reading positions are stored in local storage. Clearing browser data or removing the extension can erase saved data. Keep your original files.

## File support and limitations

| Format | What to expect |
| --- | --- |
| PDF | Tempo reads extractable text in page order. Image-only scans need optical character recognition (OCR) first. Multi-column layouts, tables, and equations may appear out of order. |
| EPUB | Tempo reads unprotected books in their defined reading order. DRM-protected books are unsupported. |

Both modes display extracted text. Use the original document to view illustrations, diagrams, or page layouts.

## Built with

Tempo uses HTML, CSS, and JavaScript with [PDF.js](https://github.com/mozilla/pdf.js) for PDF text extraction and [fflate](https://github.com/101arrowz/fflate) for EPUB decompression. The interface uses [Lucide](https://lucide.dev/) icons and DM Sans and Lora fonts from [Fontsource](https://fontsource.org/).

Third-party license notices are bundled in the standalone HTML and in the extension’s `LICENSES.txt`.
