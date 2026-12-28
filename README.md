# TutorSnap — Workflow, Video & Tutorial Recorder for Chrome

**TutorSnap** turns any browser workflow into clean, editable step-by-step documentation, videos, and animated GIFs — **100% locally inside your browser** with zero cloud uploads.

Built for software companies, technical support teams, course creators, and site administrators.

- **Chrome Web Store (Free):** [Install TutorSnap Free](https://chromewebstore.google.com/detail/gnfhfcoeaegbkpnkkkhbpcljeibcfcli)
- **Upgrade to Pro (One-Time Payment):** [Get TutorSnap Pro License](https://checkout.freemius.com/app/50984/plan/90518/)
- **Website / Home:** [mendozibad.github.io/tutorsnap](https://mendozibad.github.io/tutorsnap/)
- **Privacy Policy:** [View Privacy Policy](https://mendozibad.github.io/tutorsnap/privacy.html)
- **Terms of Service:** [View Terms of Service](https://mendozibad.github.io/tutorsnap/terms.html)

---

## Screenshots

### Studio Editor & Step Management
![TutorSnap Editor 1](./screenshots/editor1.png)

### Blur, Branding & Pro Exports
![TutorSnap Editor 2](./screenshots/editor2.png)

### Live Recording Panel & Controls
![TutorSnap Live Panel 1](./screenshots/live-panel1.png)

### Area Selection & Live Timeline
![TutorSnap Live Panel 2](./screenshots/live-panel2.png)

---

## Why TutorSnap?

Most browser documentation tools upload screenshots of your internal dashboards and customer data to cloud servers and lock you into expensive monthly per-seat subscriptions.

**TutorSnap is different:**
- **100% Local-First Privacy:** Recordings, screenshots, videos, and exports stay inside your browser's `IndexedDB`. Nothing is uploaded to our servers.
- **Pay Once, Own Forever:** No monthly subscription fees for TutorSnap Pro.
- **Full LTR & RTL Support:** Automatic `dir="auto"` text detection for English, Persian, Arabic, and mixed-language workflows.

---

## Features

### TutorSnap Free (Chrome Web Store)
- **Automatic Step & Action Tracking:** Captures clicks, dropdown `<select>` choices, and debounced form inputs automatically (password and input values are never logged).
- **Custom Area / Region Selection:** Drag to capture the full tab or a specific region with aspect ratio presets (**Free**, **16:9 YouTube**, **9:16 Reels/Shorts**, **1:1 Square**). Includes a non-captured outer dashed guide border during recording.
- **Tab Video + Microphone Recording:** Record smooth tab video, tab audio, and voice narration (up to 30 seconds in Free).
- **Live Side Panel & Popup Controls:** Monitor captured steps and video timestamps in real time, pause/resume, or take manual snapshots.
- **On-Screen Display (OSD):** Optional click ripple and modifier keystroke indicator (`Ctrl + C`, `Enter`, etc.) during recording.
- **Optional Click Highlight Box:** Disabled by default for clean screenshots; toggle red click bounding boxes per step or for the entire guide.
- **Timeline Video Scrubbing:** Click any step timestamp (`00:14`) in the editor to jump straight to that moment in the video player.
- **Auto-Track Exclusions (Ignore List):** Exclude repetitive UI selectors from future recordings.
- **Built-In Exporters:**
  - **Interactive HTML (Light & Dark):** Standalone single-file HTML where every heading, description, URL, and timestamp is `contenteditable` with a built-in **Save Edited HTML** button.
  - **Clean Print-to-PDF:** Print-optimized layout with selectable text and clean page breaks.
  - **Animated GIF (Pure-JS):** Local GIF89a encoder with 2×2 Bayer dithering (works from recorded video or step screenshots).
  - **YouTube Chapters (`.txt`):** One-click timestamped chapter list (`00:05 Step Title`).
  - **Single Step Image:** Download individual step screenshots as `.jpg`.

### TutorSnap Pro (Commercial Edition)
Includes everything in Free, plus:
- **Unlimited Everything:** Unlimited projects, unlimited steps per guide, unlimited edits, and unlimited video recording length.
- **Resume / Append Recording (`+ Record More`):** Continue capturing and append new steps to any existing guide.
- **Blur, Redact & Annotate Studio:** Draw **Gaussian Blur**, **Pixelate**, **Solid Blackout**, **Arrows**, and **Callout Boxes** directly onto any screenshot (non-destructive and undoable).
- **Pre-Capture Auto-Blur Rules:** Automatically blur sensitive CSS selectors (e.g., `.customer-email`, `[data-private]`) live on the page during recording.
- **Smart Zoom (Focus Crop):** Automatically zoom and crop around the clicked element so small UI controls are crystal clear.
- **Rich Callout Blocks:** Insert styled **Note**, **Pro Tip**, **Warning**, and **Code** blocks between steps.
- **White-Label & Custom Brand Kit:** Remove the TutorSnap watermark, upload your company/creator logo, choose your brand accent color, customize footer text/links, and add an optional corner watermark to screenshots.
- **Team Config Export/Import (`.json`):** Share Brand Kit, Auto-Blur rules, and Ignore Lists across your support or engineering team.
- **Markdown + Images ZIP Export:** Export `README.md` + `images/step-N.jpg` ready for GitHub, Notion, GitBook, and Confluence.
- **Project Folders & Filtering:** Organize tutorials into folders (`Onboarding`, `Support`, `Billing`, etc.).

---

## Free vs. Pro Comparison

| Feature | TutorSnap Free | TutorSnap Pro |
| :--- | :---: | :---: |
| Projects & Steps | Up to 5 projects / 12 steps per guide | **Unlimited** |
| Edits per Guide | Up to 25 edits | **Unlimited** |
| Video + Audio Recording | Up to 30 seconds | **Unlimited** |
| Area Selection (`Free`, `16:9`, `9:16`, `1:1`) | ✅ | ✅ |
| Resume / Append to Existing Guide | ❌ | ✅ |
| Blur / Pixelate / Blackout Tool | ❌ | ✅ |
| Auto-Blur CSS Rules (Pre-Capture) | ❌ | ✅ |
| Draw Arrows & Callout Boxes | ❌ | ✅ |
| Smart Zoom (Focus Crop) | ❌ | ✅ |
| Interactive HTML, PDF, GIF & YT Chapters | ✅ (with footer watermark) | ✅ (**White-Label**) |
| Custom Logo, Colors & Footer | ❌ | ✅ |
| Markdown + Images (`.zip`) Export | ❌ | ✅ |
| Folders & Team Config JSON | ❌ | ✅ |

---

## Keyboard Shortcuts

| Action | Default Shortcut |
| :--- | :--- |
| Start / Stop Recording | `Alt + Shift + Y` |
| Capture Manual Snapshot | `Alt + Shift + U` |
| Pause / Resume Recording | `Alt + Shift + J` |

You can customize shortcuts anytime at `chrome://extensions/shortcuts`.

---

## Installing & Activating TutorSnap Pro

1. Purchase a license from the [TutorSnap Pro Checkout](https://checkout.freemius.com/app/50984/plan/90518/) (2, 5, or 20 devices — one-time lifetime payment).
2. Download the Pro package from the link in your purchase confirmation email (or Customer Portal) and extract the ZIP to a permanent folder.
3. Open `chrome://extensions` in Google Chrome, enable **Developer mode**, click **Load unpacked**, and select the extracted folder.
4. Open **Pro Studio & Library** → click **Activate Pro** (top-left) and enter your **License Key** from your email.
5. To move your license to another computer, click **Deactivate** inside the Studio first.

---

## Support & Refund Policy

- **Refund Policy:** Backed by a **14-Day Money-Back Guarantee** (please test [TutorSnap Free](https://chromewebstore.google.com/detail/gnfhfcoeaegbkpnkkkhbpcljeibcfcli) first to confirm compatibility with your workflow).
- **Support Email:** [zibadmend@gmail.com](mailto:zibadmend@gmail.com)
