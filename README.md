# 📊 WinDirStat — Windows Directory Statistics



**WinDirStat** is a fast, open-source disk usage statistics viewer and cleanup tool for Microsoft Windows. It scans your drives and helps you quickly identify large files, forgotten folders, and space-hogging file types.

---

## ✨ Key Features

* 📁 **Directory Tree View:** Displays all folders and files sorted by size, showing exact byte usage and percentage of total drive space.
* 🗺️ **Interactive Treemap:** Visualizes your entire drive at a glance—each file is represented as a colored rectangle proportional to its size. Clicking a rectangle highlights the exact file in the directory tree.
* 🎨 **Extension Statistics:** Groups files by extension (`.mp4`, `.iso`, `.log`, etc.), showing total space consumed per file type with color-coded legends.
* 🧹 **Built-in Cleanup Tools:** Delete files directly to the Recycle Bin, permanently erase them, or open their location in Windows Explorer right from the app.
* ⚡ **Fast & Lightweight:** Low memory footprint with support for local drives, network shares, and specific folders.

---

## 🚀 Quick Start

### 1. Installation
Download the installer from the [official website](https://windirstat.net) or install it via a Windows package manager:

```powershell
# Using Winget
winget install WinDirStat.WinDirStat

# Using Chocolatey
choco install windirstat
```

### 2. Analyzing Disk Space
1. Launch **WinDirStat** (run **as Administrator** to scan protected system folders like `C:\Windows` or `System Volume Information`).
2. Select **All Local Drives**, **Individual Drives**, or a specific **Folder** to scan.
3. Wait for the scan to finish—watch the Pac-Man progress indicators as directories are indexed.
4. Click any large block in the **Treemap** at the bottom or browse the top folders in the tree to find and remove unneeded files.

---

## ⌨️ Useful Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Del` | Move selected file/folder to the Recycle Bin |
| `Shift + Del` | Permanently delete selected file/folder |
| `Ctrl + E` | Open selected item in Windows Explorer |
| `Ctrl + P` | Open Command Prompt at the selected directory |
| `F5` | Refresh the selected item or rescan |

---

## 📄 License

WinDirStat is free software licensed under the **GNU General Public License v2.0 (GPLv2)**.
