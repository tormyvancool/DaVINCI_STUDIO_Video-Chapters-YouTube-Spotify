# DaVinci Resolve Studio — Video Chapters (YouTube, Spotify, Vimeo, Dailymotion & others)

Easily export timeline markers as formatted chapters for **YouTube**, **Spotify**, **Vimeo, **Dailymotion & others directly from DaVinci Resolve Studio.

> **Note:** Requires **DaVinci Resolve Studio** (external scripting API is not available in the free version due to Blackmagic's UIManager restrictions.).

---

If this project was useful to you for your porjects and saved you time, please pay me a drink

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/donate?hosted_button_id=LZ6LLD2B7PGG2)

---

## Download
Go to the **[Releases](../../releases)** page on the right and download the latest `Video Chapters YouTube-Spotify.lua` file.

---

## Installation

### Windows
1. Press `Win + R`, paste the following path, and press **Enter**:
   ```text
   %AppData%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Scripts\Utility
   ```
2. Copy `Video Chapters YouTube-Spotify.lua` into that folder.

### macOS
1. Open **Finder**, press `Cmd + Shift + G`, paste the following path, and press **Enter**:
   ```text
   ~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Scripts/Utility
   ```
2. Copy `Video Chapters YouTube-Spotify.lua` into that folder.

---

## How to Use
1. Open your project and timeline in DaVinci Resolve Studio.
2. In the top menu bar, go to:
   **Workspace > Scripts > Video Chapters YouTube-Spotify** *(no restart required)*

---

## Screenshots

<p align="center">
  <img src="Screenshots/1_Algemene.jpg" alt="Main UI Window" width="700">
</p>

*Main interface inside DaVinci Resolve Studio.*

---

<p align="center">
  <img src="Screenshots/2_Markers.jpg" alt="Marker Color Dropdown" width="700">
</p>

*Dropdown with the list of all available marker colors, including **All**.*

---

<p align="center">
  <img src="Screenshots/3_Prefix.jpg" alt="Line Prefix Field" width="700">
</p>

*If any text is entered in this field, it will be added before each timestamp (or after the chapter number, if enabled).*

---

<p align="center">
  <img src="Screenshots/4_Prefix_voor_nummers.jpg" alt="Prefix Before Number Option" width="700">
</p>

*Checked by default. When checked, the prefix is placed before the chapter number; otherwise, it appears after the number.*

---

<p align="center">
  <img src="Screenshots/5_Offset.jpg" alt="Numbering Offset Setting" width="700">
</p>

*If empty, 0, or negative, no offset is applied. With a positive number, chapter numbering starts after that many lines (see Picture 8 for an example with offset set to 2).*

---

<p align="center">
  <img src="Screenshots/6_Geen_prefix.jpg" alt="No Prefix on Offset Lines Option" width="700">
</p>

*Checked by default. When checked, no prefix is written on unnumbered (offset) lines.*

---

<p align="center">
  <img src="Screenshots/7_Export.jpg" alt="Export Path and Filename Options" width="700">
</p>

*By default, the file is saved to the Desktop as `YouTube_Chapters.txt`. Click **Browse** to choose a different folder. You can customize the filename using **File name text** to append, prepend, or replace the default name:*

* **Append** `EN` → `YouTube_Chapters_EN.txt`
* **Prepend** `EN` → `EN_YouTube_Chapters.txt`
* **Replace name** with `EN.txt` → `EN.txt`

---

<p align="center">
  <img src="Screenshots/8_Voorbeeld.png" alt="Formatted Chapters Example" width="700">
</p>

*Example output configured with:*

* **Line prefix:** `Chapter`
* **Number chapters:** Checked
* **Prefix before the number:** Checked
* **Numbering offset:** `2`
* **No prefix on unnumbered (offset) lines:** Checked



<p align="center">
  <img src="Screenshots/9_Echte_gevaal.png" alt="Formatted Chapters Example" width="700">
</p>

*Real case example of the above outcome*
* **Video link:** [video description on YouTube](https://www.youtube.com/watch?v=tEX92owjWgY).