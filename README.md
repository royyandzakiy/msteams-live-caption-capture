# Teams Live Caption Capture

A browser extension designed to programmatically capture, timestamp, and export live closed captions from Microsoft Teams meetings. This tool provides a reliable way to maintain meeting transcripts locally without relying on built-in recording or transcription services that may be restricted by organization policies.

**[⬇ Download the latest version](https://github.com/royyandzakiy/msteams-live-caption-capture/releases/latest)**, then follow the [step-by-step setup](#installation-and-setup).

---

## Why this exists

Teams can only give you a transcript if someone explicitly starts **Record** or **Transcribe** in the meeting. In practice that often doesn't work:

* Your organization may have recording and transcription switched off, or limited to certain accounts or licenses.
* Only the organizer or presenters may be allowed to start it, so as an attendee you can't.
* Starting a recording is a big step for a quick call, and the files end up in the organizer's OneDrive or SharePoint, not with you.

Live captions are different. Any participant can turn them on for themselves, but Teams doesn't save them anywhere: once a line scrolls away, it's gone. This extension fills that gap. It reads the captions shown on your screen and saves them as a text file on your own computer, so you get a transcript without anyone having to start a recording or transcription in Teams.

Captions are still a record of what people said, so follow your organization's policies and let participants know when you're keeping notes this way.

---

## Features

* **Real-Time Capture**: Periodically scans the Teams DOM to extract caption text and speaker names.
* **Automatic Finalization**: Uses a stability algorithm to ensure messages are only finalized once the speaker has paused or finished a sentence.
* **Deduplication**: Filters out redundant DOM elements and consecutive identical captures to ensure a clean transcript.
* **Auto-Download on Exit**: Monitors the presence of the caption window; if captions disappear (indicating the meeting has ended), it automatically triggers a transcript download.
* **Manual Controls**: Custom capture intervals, manual force-capture, and clearing of local session memory.
* **Keyboard Shortcuts**: High-efficiency triggers for downloading, clearing, and capturing.
* **Privacy-Focused**: All data stays within the browser session until downloaded. No data is sent to external servers.

---

## Installation and Setup

No coding needed. It takes about 2 minutes, and you only do it once.

**What you need:** Google Chrome (Microsoft Edge works the same way), and Teams opened in the browser at [teams.microsoft.com](https://teams.microsoft.com). The Teams desktop app is not supported.

### Step 1: Download the extension

1. Go to the **[latest release](https://github.com/royyandzakiy/msteams-live-caption-capture/releases/latest)**.
2. Scroll down to **Assets** and click **`teams-live-caption-capture-v1.0.zip`** (the version number may be higher). Ignore the two "Source code" files.

### Step 2: Unzip it

1. Open your Downloads folder, right-click the zip file and choose **Extract All…** (Windows) or double-click it (Mac).
2. You now have a folder called **`teams-live-caption-capture`**. Move it somewhere you won't delete it by accident, such as your Documents folder. Chrome loads the extension from this folder, so if the folder is deleted the extension stops working.

### Step 3: Add it to Chrome

1. Open Chrome, type `chrome://extensions` in the address bar and press Enter. (In Edge: `edge://extensions`.)
2. Turn on the **Developer mode** switch in the top right corner (in Edge it is in the left sidebar). This only allows Chrome to load extensions from a folder on your computer.
3. Click **Load unpacked**, which appears at the top left.
4. Select the **`teams-live-caption-capture`** folder from Step 2 and click **Select Folder**. Pick the folder itself, not a file inside it.
5. **Teams Live Caption Capture** now shows in your list of extensions.

> If Chrome shows an error mentioning `manifest.json`, you probably selected a folder one level too high. Open it and select the `teams-live-caption-capture` folder inside.

### Step 4: Pin it to the toolbar

Click the puzzle-piece icon to the right of the address bar, then click the pin next to **Teams Live Caption Capture**. Its icon now stays visible, and clicking it opens the control panel.

### Step 5: Turn on live captions in your meeting

1. Join your meeting at [teams.microsoft.com](https://teams.microsoft.com) in Chrome.
2. Click **More** (the `…` button at the top), then **Language and speech** → **Show live captions**. The shortcut is `Alt + Shift + C`.
3. Captions now appear at the bottom of the meeting, and the extension starts saving them on its own.

The extension can only save what Teams shows as captions, so if captions are off, nothing is captured.

### Step 6: Get your transcript

When the meeting ends or you close the tab, the transcript downloads automatically as a `.txt` file to your Downloads folder, named after the meeting. You can also click the extension icon and press **Download Transcript** at any time.

### Updating to a newer version

Download the new zip from the [latest release](https://github.com/royyandzakiy/msteams-live-caption-capture/releases/latest), unzip it, and replace the old `teams-live-caption-capture` folder with the new one. Then go to `chrome://extensions` and click the circular reload arrow on the extension's card.

### For developers

To run from source instead, clone this repository and use **Load unpacked** on the repository folder.

---

## Usage Instructions

### Basic Operation
Once the meeting starts and captions are enabled, the extension starts capturing automatically at a default 10-second interval. 

### Customizing the Interval
Access the extension popup and modify the **Capture Interval**. 
* **Short intervals (3-5s)**: Better for fast-paced discussions but higher CPU overhead.
* **Long intervals (10-20s)**: Efficient for long presentations.

### Exporting Data
Click **Download Transcript** to generate a `.txt` file. The format is as follows:
`[HH:MM:SS] Speaker Name`
`Message content text.`

---

## Controls and Shortcuts

| Action | Control Button | Shortcut |
|:---|:---|:---|
| **Download Transcript** | Download Transcript | `Alt + D` |
| **Clear Local Memory** | Clear | `Alt + C` |
| **Manual Capture** | Capture Now | `Alt + S` |
| **Start/Stop Capture** | Start / Stop | N/A |

---

## Technical Limitations

* **DOM Dependency**: This extension relies on specific Microsoft Teams CSS classes (`.fui-ChatMessageCompact`) and data attributes (`data-tid`). If Microsoft updates the Teams UI structure, the extension may require an update to its selectors.
* **Caption Visibility**: The extension can only capture what is rendered on the screen. If live captions are turned off in the Teams interface, the capture process will pause.
* **Background Throttling**: If the Teams tab is discarded or heavily throttled by the browser's energy-saver mode, capture intervals may become irregular. Keeping the Teams tab active or in a separate window is recommended.
* **Memory Management**: Captured messages are stored in a local `Map` for the whole session and are not cleaned up automatically, so extremely long meetings (4+ hours) with high-density captions may increase browser memory usage. It is recommended to download and clear the transcript periodically for very long sessions.

---

## Screenshots

**The extension's control panel**

![Extension popup](img/chrome-extension.png)

**Turning on live captions in Teams**

![Activating live captions](img/activating-live-captions.png)

**A downloaded transcript**

![Downloaded transcript](img/downloaded-captions.png)