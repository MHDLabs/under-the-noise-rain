<div align="center">

<img src="poster.png" alt="Under the Noise Rain novel poster" width="100%" />

# 🌧️ Under the Noise Rain
### Some voices find their way through the noise.

**A Persian post-apocalyptic novel about survival, silence, signals, and human connections in a fractured world.**

[![Read Online](https://img.shields.io/badge/READ_ONLINE-Open_the_reader-18243a?style=for-the-badge)](https://mhdlabs.github.io/under-the-noise-rain/)
[![Android](https://img.shields.io/badge/ANDROID-Download_APK-287a55?style=for-the-badge)](https://github.com/MHDLabs/under-the-noise-rain/raw/refs/heads/main/under-the-noise-rain.apk)
[![Privacy](https://img.shields.io/badge/PRIVACY-Privacy_Policy-35445d?style=for-the-badge)](privacy.html)

![Language](https://img.shields.io/badge/STORY_LANGUAGE-Persian%20%7C%20RTL-405c78?style=flat-square)
![PWA](https://img.shields.io/badge/APP-PWA-6d527f?style=flat-square)
![Offline](https://img.shields.io/badge/READING-Offline%20Cache-39735c?style=flat-square)
![Stack](https://img.shields.io/badge/STACK-Vanilla%20HTML%20%7C%20CSS%20%7C%20JS-8b6b3e?style=flat-square)

</div>

---

## 🛰️ About the Story

The world is no longer what it used to be. Familiar systems have collapsed, roads have become dangerous, communications have failed, and every unfamiliar sound may mean more than a little static.

Mahdi searches the ruins for communication equipment, antennas, and traces of a silent network. Meeting Mahya turns the journey into something more than a simple attempt to survive.

**Under the Noise Rain** is a story about loneliness, trust, survival, and finding a human voice among thousands of dead frequencies.

> The novel itself is written in Persian. This repository documentation is in English; the story text and reader interface remain Persian by design.

## ✨ Reader Features

| Feature | Description |
| --- | --- |
| 📚 Persian reader | Right-to-left layout designed for Persian text. |
| 📖 41 story entries | An introduction and 40 chapters listed in the manifest. |
| 🌗 Light and dark themes | Choose a reading theme for your environment. |
| 🖋️ Multiple fonts | Eight font choices, including bundled Persian typefaces. |
| 🔎 Reading controls | Adjust font size, line spacing, and desktop text width. |
| 🧭 Chapter navigation | Browse chapters, move between entries, and mark chapters as read. |
| 💾 Local progress | Reading position, preferences, and progress stay on the current device. |
| 📱 Focus mode | A quieter reading experience on mobile devices. |
| 🌐 PWA support | Add the web reader to the home screen on supported devices. |
| 📴 Offline reading | Cache application files and chapters after they have been loaded. |

## 🚀 Access the Project

### Read in a browser

Open the hosted reader:

**[📖 Open the online reader](https://mhdlabs.github.io/under-the-noise-rain/)**

### Android application

The APK is available in the repository root:

**[⬇️ Download the Android APK](https://github.com/MHDLabs/under-the-noise-rain/raw/refs/heads/main/under-the-noise-rain.apk)**

This link downloads the APK from the repository's `main` branch. Review your device's installation settings and verify the source before installing.

### Install the web app

On a compatible browser, open the reader and use **Install app** or **Add to Home Screen**. The option's name and location depend on the browser and device.

## 📴 How Offline Reading Works

The reader uses a Service Worker and the browser Cache API:

1. On the first visit, the application downloads and caches its core files.
2. Chapters are added to the content cache after they have been loaded successfully.
3. On later visits, cached application files and previously downloaded chapters can remain available without an internet connection.

**Important:** A chapter must have been loaded and cached successfully before it can be read offline. Offline support does not mean that every chapter is downloaded automatically on the first visit.

## 🔐 Privacy

Privacy is part of the reader's design:

- No account or sign-in is required to read.
- Reading preferences and progress are stored locally on the same device.
- The novel text and reading progress are not sent to the project's servers.
- Site files and chapters are served from the project's official hosting. Cached content can be read offline.

See the [Privacy Policy](privacy.html).

## 🛠️ Run Locally

The web reader is built with **vanilla HTML, CSS, and JavaScript**. It does not require a build step or npm dependencies.

Clone the repository:

```bash
git clone https://github.com/MHDLabs/under-the-noise-rain.git
cd under-the-noise-rain
```

Start a local web server:

```bash
python3 -m http.server 8080
```

Open the reader:

```text
http://localhost:8080
```

> 💡 Opening `index.html` directly may work, but some browsers restrict `fetch` requests under `file://`. A local web server is the more reliable option.

## 🗂️ Repository Structure

```text
under-the-noise-rain/
├── assets/                 # Icons, logo, and bundled fonts
├── chapters/
│   ├── chapter-00.md       # Persian story chapters
│   └── manifest.json       # Chapter list and order
├── css/
│   ├── fonts.css           # Font definitions
│   ├── style.css           # Reader styles
│   └── themes.css          # Reading themes
├── js/
│   ├── app.js              # Main application logic
│   ├── chapters.js         # Chapter loading and rendering
│   └── settings.js         # Reading preferences
├── app-update.json         # App update metadata
├── index.html              # Reader entry point
├── manifest.webmanifest    # PWA configuration
├── privacy.html            # Privacy policy
├── sw.js                   # Service Worker and offline cache
├── poster.png              # Project poster
└── under-the-noise-rain.apk
```

## ✍️ Add a Chapter

1. Create a chapter file in `chapters/`, for example `chapter-41.md`.
2. Add its ID, title, and filename to the `chapters` array in `chapters/manifest.json`.
3. Commit and push the changes to the `main` branch.
4. After GitHub Pages publishes the update, the new chapter will appear in the reader.

Example manifest entry:

```json
{
  "id": "chapter-41",
  "title": "New Chapter Title",
  "file": "chapter-41.md"
}
```

## 🧰 Technology

| Area | Technology |
| --- | --- |
| Structure | HTML5 |
| Styling and responsive layout | CSS3 |
| Application logic | JavaScript |
| Web installation | Web App Manifest |
| Offline support | Service Worker and Cache API |
| Typography | Locally bundled WOFF2 fonts |

## ⚖️ Copyright

**All rights reserved.** This repository is not released under an open-source license. No permission is granted to copy, republish, modify, distribute, or commercially use the code, design, assets, or novel text.

Personal, non-commercial reading through the official website or application is permitted. See [LICENSE](LICENSE) for details.

---

<div align="center">

**🌧️ Some signals survive the silence.**

Made with care by MHDLabs.

</div>
