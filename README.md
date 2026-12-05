# DaVinci Resolve Studio — Video Chapters (YouTube & Spotify)

Easily export timeline markers as formatted chapters for **YouTube** and **Spotify** directly from DaVinci Resolve Studio.

> **Note:** Requires **DaVinci Resolve Studio** (external scripting API is not available in the free version).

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
  <br>
  <em>Main interface inside DaVinci Resolve Studio.</em>
</p>

<p align="center">
  <img src="Screenshots/2_Markers.jpg" alt="Marker Color Dropdown" width="700">
  <br>
  <em>Dropdown with the list of all available marker colors, including <b>All</b>.</em>
</p>

<p align="center">
  <img src="Screenshots/3_Prefix.jpg" alt="Line Prefix Field" width="700">
  <br>
  <em>If any text is entered in this field, it will be added before each timestamp (or after the chapter number, if enabled).</em>
</p>

<p align="center">
  <img src="Screenshots/4_Prefix_voor_nummers.jpg" alt="Prefix Before Number Option" width="700">
  <br>
  <em>Checked by default. When checked, the prefix is placed before the chapter number; otherwise, it appears after the number.</em>
</p>

<p align="center">
  <img src="Screenshots/5_Offset.jpg" alt="Numbering Offset Setting" width="700">
  <br>
  <em>If empty, 0, or negative, no offset is applied. With a positive number, chapter numbering starts after that many lines (see Picture 8 for an example with offset set to 2).</em>
</p>

<p align="center">
  <img src="Screenshots/6_Geen_prefix.jpg" alt="No Prefix on Offset Lines Option" width="700">
  <br>
  <em>Checked by default. When checked, no prefix is written on unnumbered (offset) lines.</em>
</p>

<p align="center">
  <img src="Screenshots/7_Export.jpg" alt="Export Path and Filename Options" width="700">
  <br>
  <em>By default, the file is saved to the Desktop as <code>YouTube_Chapters.txt</code>. Click <b>Browse</b> to choose a different folder.<br>
  You can customize the filename using <b>File name text</b> to append, prepend, or replace the default name:<br><br>
  • <b>Append</b> <code>EN</code> → <code>YouTube_Chapters_EN.txt</code><br>
  • <b>Prepend</b> <code>EN</code> → <code>EN_YouTube_Chapters.txt</code><br>
  • <b>Replace name</b> with <code>EN.txt</code> → <code>EN.txt</code></em>
</p>

<p align="center">
  <img src="Screenshots/8_Voorbeeld.jpg" alt="Formatted Chapters Example" width="700">
  <br>
  <em>Example output configured with:<br>
  • <b>Line prefix:</b> <code>Chapter</code><br>
  • <b>Number chapters:</b> Checked<br>
  • <b>Prefix before the number:</b> Checked<br>
  • <b>Numbering offset:</b> <code>2</code><br>
  • <b>No prefix on unnumbered (offset) lines:</b> Checked</em>
</p>
