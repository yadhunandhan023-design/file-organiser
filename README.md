# 📂 File Organizer

A Python tool that automatically organizes files in a folder by sorting them into subfolders based on file type. Built using Python's built-in `os` and `shutil` libraries.

---

## 📋 Table of Contents
- [About](#about)
- [Features](#features)
- [How It Works](#how-it-works)
- [Installation](#installation)
- [Usage](#usage)
- [File Categories](#file-categories)
- [Example Output](#example-output)
- [Legal Disclaimer](#legal-disclaimer)
- [Technologies Used](#technologies-used)
- [Author](#author)

---

## 📖 About

Managing a cluttered Downloads folder is a common problem. This tool automatically scans a folder and sorts every file into organized subfolders based on its type — saving time and keeping your system clean.

This project was built as part of my cybersecurity and Python learning journey, targeting internship roles at companies like CrowdStrike, Palo Alto Networks, and Microsoft Security.

---

## ✨ Features

- Automatically scans any folder on your system
- Sorts files into categorized subfolders
- Handles unknown file types by moving them to an OTHERS folder
- Displays real-time results as each file is moved
- Shows a summary of total files moved and skipped
- Includes a dedicated SECURITY category for cybersecurity files

---

## ⚙️ How It Works

```
1. Takes a folder path as input
2. Loops through every file in the folder
3. Gets the file extension of each file
4. Matches the extension to a category
5. Creates the category folder if it doesn't exist
6. Moves the file into the correct category folder
7. Unknown files go to the OTHERS folder
8. Shows a final summary
```

---

## 🛠️ Installation

**Requirements:**
- Python 3.x
- No external libraries needed (uses built-in os and shutil)

**Clone the repository:**
```bash
git clone https://github.com/yadhunandhan023-design/file-organizer.git
cd file-organizer
```

---

## 🚀 Usage

```bash
python file-organiser.py
```

**To customize the target folder, edit this line:**
```python
organize_folder("C:/Users/YourName/Downloads")
#                ↑ change this to your folder path
```

---

## 📁 File Categories

| Category | Extensions |
|----------|-----------|
| IMAGES | .jpg .png .jpeg .gif .bmp .svg .ico .heic |
| VIDEOS | .mp4 .mkv .mov .avi .wmv .torrent |
| DOCUMENTS | .pdf .docx .doc .ppt .pptx .txt .xlsx .csv .md |
| CODE | .py .js .jsx .c .html .css .java .json .cpp .asm .gs |
| MUSIC | .mp3 .wav .flac .aac .ogg .m4a |
| ARCHIVES | .zip .tar .gz .rar .7z |
| EXECUTABLES | .exe .msi .bat .sh .jar .iso |
| SECURITY | .pcap .ova .bin .log .conf .lock |
| OTHERS | All unrecognized extensions |

---

## 📊 Example Output

```
================================================
FILE ORGANISER
================================================
Folder  : C:/Users/Yadhunandhan E/Downloads
Started : 2026-06-03 14:10:19
================================================

✅ MOVED: file-organiser.py → CODE/
✅ MOVED: resume.pdf → DOCUMENTS/
✅ MOVED: photo.jpg → IMAGES/
✅ MOVED: song.mp3 → MUSIC/
✅ MOVED: attack_traffic.pcap → SECURITY/
⚠️ OTHERS: unknownfile → OTHERS/

============================================
Organisation Complete!
============================================
✅ Moved   : 5 files
⚠️ Skipped : 1 files
📁 Total   : 6 files
============================================
```

---

## 💻 Technologies Used

- **Language:** Python 3
- **Libraries:** os, shutil, datetime
- **Concepts:** File handling, directory manipulation, loops, dictionaries, error handling

---

## 📚 What I Learned

- How to read and manipulate files using Python
- Using os library to interact with the file system
- Using shutil to move files between directories
- Working with file extensions and dictionaries
- Error handling for file operations
- Building practical automation tools

---

## 👨‍💻 Author

**Yadhunandhan**
- GitHub: [@yadhunandhan023-design](https://github.com/yadhunandhan023-design)
- Learning cybersecurity to pursue internships at top security companies like CrowdStrike, Palo Alto Networks, and Microsoft Security

---

⭐ Star this repo if you found it useful!
