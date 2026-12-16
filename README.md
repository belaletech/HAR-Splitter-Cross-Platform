# HAR Splitter

**Split large HAR (HTTP Archive) files into smaller, valid HAR files, privately, right in your browser.**

🌐 **Use it online:** https://belaletech.github.io/HAR-Splitter-Cross-Platform/

Works on Windows, macOS and Linux in any recent Chrome, Edge, Firefox or Safari. You don't need to install anything, sign up, or run a server.

---

## 🔒 Privacy: your files never leave your device

HAR files often contain cookies, session tokens, authorization headers and personal data. This tool is designed so that **we never see your data**:

- **No uploads.** Your HAR file is read and split by JavaScript running locally in your own browser. It is never sent to any server, including the one hosting this page.
- **No storage.** Nothing is saved anywhere: no server, database, cookies, `localStorage` or `IndexedDB`. Close the tab and everything is gone.
- **No tracking.** No analytics, ads, or third-party scripts, fonts or CDNs.
- **Enforced by the browser.** The page includes a strict [Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) (`connect-src 'none'`, `default-src 'none'`) that makes the browser **block every network request** the page could try to make. You can confirm this in DevTools → Network: nothing is sent when you split a file.
- **Fully auditable.** The entire app is a single `index.html` file in this repository. Read it, or download it and run it offline.

## Features

- **Split by number of parts:** divide entries evenly into 1–100 files.
- **Split by maximum size:** for example, parts of at most 25 MB each, to fit email or support-ticket upload limits.
- **Drag & drop** or click to choose a file.
- **Valid HAR output:** each part keeps the original `log` metadata (`version`, `creator`, `browser`, …) and only the `pages` its entries refer to. You can import the parts into Chrome/Edge/Firefox DevTools, Charles, Fiddler and similar tools.
- **Download all** parts with one click, or download them one at a time.
- Entries keep their original order. Your original file is never changed.

## How to use

1. Open the [online version](https://belaletech.github.io/HAR-Splitter-Cross-Platform/), or open `index.html` locally.
2. Drop your `.har` file onto the page, or click to select it.
3. Choose a split mode: **number of parts** or **maximum size per part (MB)**.
4. Optionally change the output file name.
5. Click **Split HAR file**, then **Download all** or download individual parts.

### Run offline

```bash
git clone https://github.com/belaletech/HAR-Splitter-Cross-Platform.git
```

Then open `index.html` in your browser by double-clicking it. You don't need internet access.

## Notes and limitations

- **Size mode is approximate.** It uses the serialized length of each entry. A single entry larger than the limit (for example, a very large response body) gets a part of its own, and you'll see a warning.
- **Memory.** The browser must load the whole HAR file into memory. Very large files (1 GB or more) may fail in some browsers. If that happens, close other heavy tabs or try Chrome/Edge 64-bit.
- This tool doesn't repair malformed HAR/JSON. It can help you isolate a problematic subset.
- **Review before sharing.** Splitting doesn't remove sensitive data. Check HAR files for cookies, tokens and personal information before you send them to anyone.
- If your browser asks for permission to download multiple files, choose **Allow**.

## License

MIT
