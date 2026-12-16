<div align="center">

# ✂️ HAR Splitter

**Split large HAR (HTTP Archive) files into smaller, valid HAR files, privately, right in your browser.**

[![Live app](https://img.shields.io/badge/Open%20the%20app-belaletech.github.io-2563eb?style=for-the-badge)](https://belaletech.github.io/HAR-Splitter-Cross-Platform/)

[![Privacy](https://img.shields.io/badge/privacy-nothing%20uploaded%20or%20stored-16a34a)](#-privacy-your-files-never-leave-your-device)
[![No install](https://img.shields.io/badge/install-none%20required-blue)](#-how-to-use)
[![Works offline](https://img.shields.io/badge/works-offline-blueviolet)](#run-it-offline)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)

### 👉 https://belaletech.github.io/HAR-Splitter-Cross-Platform/

<img src="docs/screenshot.png" alt="HAR Splitter screenshot" width="720">

</div>

---

## Why?

HAR files exported from browser DevTools can easily grow to hundreds of megabytes. They become too big to:

- attach to an email, Jira/Zendesk ticket or Slack message,
- open in DevTools or other HAR viewers without freezing,
- or look through when you only need part of a session.

HAR Splitter cuts one big HAR file into several smaller files. **Each part is a complete, valid HAR file** that you can open in any HAR viewer.

## ✨ Features

| | |
|---|---|
| 🔢 **Split by number of parts** | Divide the entries evenly into 1–100 files |
| 📦 **Split by max size** | For example, at most 25 MB per part, to fit upload limits |
| 🖱️ **Drag & drop** | Or click to choose a file |
| ✅ **Valid HAR output** | Keeps `log` metadata (`version`, `creator`, `browser`), and each part keeps only the `pages` its entries use |
| ⬇️ **Download all** | Download every part with one click, or one at a time |
| 🔒 **100% private** | Runs entirely in your browser. Nothing is uploaded or stored |
| 💻 **Cross-platform** | Windows, macOS and Linux, in Chrome, Edge, Firefox or Safari |

## 🔒 Privacy: your files never leave your device

HAR files often contain **cookies, session tokens, authorization headers and personal data**. This tool is built so that **nobody (including us) ever sees your data**:

- **No uploads.** JavaScript running locally in your browser reads and splits your file. It is never sent to any server, including the one hosting this page.
- **No storage.** Nothing is saved anywhere: no server, database, cookies, `localStorage` or `IndexedDB`. Close the tab and everything is gone.
- **No tracking.** No analytics, ads, or third-party scripts, fonts or CDNs.
- **Enforced by the browser, not just promised.** The page includes a strict [Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) (`default-src 'none'; connect-src 'none'`) that tells the browser to **block every network request** the page might try to make.
- **Fully auditable.** The whole app is one readable [`index.html`](index.html) file. No build step, no dependencies, nothing hidden.

> **Check it yourself:** open DevTools → **Network** tab, split a file, and you'll see that nothing is sent.

## 🚀 How to use

1. Open **https://belaletech.github.io/HAR-Splitter-Cross-Platform/**
2. Drop your `.har` file onto the page, or click to choose it.
3. Choose a mode: **number of parts** or **maximum size per part (MB)**.
4. Optionally rename the output files.
5. Click **Split HAR file**, then **Download all**.

Output files are named like `myfile_split_part_01_of_03.har`.

### Run it offline

The app is a single file, so you can use it with no internet connection:

```bash
git clone https://github.com/belaletech/HAR-Splitter-Cross-Platform.git
```

Or click **Code → Download ZIP** on GitHub and extract it. Then double-click `index.html`.

## 📥 How to export a HAR file

<details>
<summary><b>Chrome / Edge</b></summary>

1. Press `F12` (or `Cmd+Opt+I` on Mac) to open DevTools, then go to the **Network** tab.
2. Turn on **Preserve log** and reproduce the problem.
3. Click the **Export HAR** (⬇) icon in the Network toolbar, or right-click any request → **Save all as HAR with content**.
</details>

<details>
<summary><b>Firefox</b></summary>

1. Press `F12` (or `Cmd+Opt+I` on Mac), then go to the **Network** tab.
2. Turn on **Persist Logs** (⚙️ menu) and reproduce the problem.
3. Right-click any request → **Save All As HAR**.
</details>

<details>
<summary><b>Safari</b></summary>

1. Enable **Settings → Advanced → Show features for web developers**.
2. Press `Cmd+Opt+I`, then go to the **Network** tab and reproduce the problem.
3. Click **Export** in the Network toolbar.
</details>

## ❓ FAQ

**Is it really free and private?**
Yes. It's a static page hosted on GitHub Pages. There is no backend that could receive your file, and the browser's security policy blocks any attempt to send data.

**Will the split files open in Chrome DevTools / Charles / Fiddler / HAR viewers?**
Yes. Each part is a complete HAR document with the original `log` metadata.

**Why are my parts different sizes in "number of parts" mode?**
That mode splits by **entry count**, and some requests (images, large API responses) are much bigger than others. Use **max size** mode if you need size limits.

**A part is bigger than my size limit. Why?**
A single request/response bigger than the limit can't be split further, so it gets a part of its own. The app warns you when this happens.

**What's the largest file it can handle?**
That depends on your browser's available memory. Files of a few hundred MB work well. Very large files (1 GB or more) may fail. If they do, close other tabs and use 64-bit Chrome or Edge.

**Does it remove sensitive data?**
No. Splitting doesn't redact anything. **Review HAR files before you share them**, because they may contain passwords, cookies and tokens.

## 🛠️ Development

No build tools or dependencies. Edit `index.html` and refresh your browser.

Every push to `main` deploys automatically to GitHub Pages.

Issues and pull requests are welcome: [open an issue](https://github.com/belaletech/HAR-Splitter-Cross-Platform/issues).

## 📄 License

[MIT](LICENSE): free to use, modify and share.

---

<div align="center">
If this tool saved you time, please ⭐ <b>star the repo</b> to help others find it.
</div>
