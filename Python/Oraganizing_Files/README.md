# 📂 Python File Organizer

A simple Python automation project that automatically organizes files into separate folders based on their file types.

## 📌 Project Overview

The **Python File Organizer** helps keep a directory clean and organized by automatically identifying files according to their extensions and moving them into appropriate folders.

The program checks the current working directory and categorizes files into folders such as:

* Documents
* Images
* Softwares
* Videos
* Music
* Compressed files

The project uses Python's built-in `pathlib` module for file and directory management.

## 🛠️ Technologies Used

* **Python 3**
* **Pathlib**
* File System Automation

## ✨ Features

* Automatically scans the current directory
* Detects files based on their extensions
* Creates category folders automatically
* Moves files into the appropriate folders
* Prevents overwriting existing files
* Skips `.DS_Store` files
* Displays the file movement process in the terminal

The project defines extension groups for documents, images, software, videos, music, and compressed files.

## 📁 Supported File Types

| Category   | File Extensions                                                   |
| ---------- | ----------------------------------------------------------------- |
| Documents  | `.doc`, `.docx`, `.txt`, `.pdf`, `.xls`, `.ppt`, `.xlsx`, `.pptx` |
| Images     | `.jpg`, `.jpeg`, `.png`, `.svg`, `.gif`, `.tif`, `.tiff`          |
| Softwares  | `.exe`, `.pkg`, `.dmg`                                            |
| Videos     | `.mkv`, `.mp4`, `.3gp`, `.m4v`, `.avi`, `.flv`, `.webm`           |
| Music      | `.mp3`, `.ogg`, `.m4a`, `.wav`                                    |
| Compressed | `.rar`, `.zip`, `.gzip`                                           |

These categories and extensions are defined directly in the project code.

## ⚙️ How It Works

### 1. Get the Current Directory

The program determines the directory from which it is being executed.

```python
currentDirectory = Path().resolve()
```

### 2. Identify File Types

The program maintains a dictionary containing categories and their supported extensions.

```python
types = {}

types["documents"] = (
    ".doc", ".docx", ".txt", ".pdf",
    ".xls", ".ppt", ".xlsx", ".pptx"
)
```

### 3. Scan the Directory

The program loops through files in the current directory and checks their extensions.

### 4. Create Folders

If the required category folder doesn't exist, the program creates it automatically.

```python
if not new_dir.exists():
    new_dir.mkdir()
```

### 5. Move Files

Files are moved into the appropriate category folder.

```python
file.replace(new_file_path)
```

The program also checks whether a file with the same name already exists before moving it.

## 🚀 How to Run

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/python-file-organizer.git
```

### Step 2: Open the Project

```bash
cd python-file-organizer
```

### Step 3: Run the Program

```bash
python main.py
```

> **Important:** Run the program in a directory containing files you want to organize. The program operates on the current directory.

## 📂 Example

Before running:

```text
MyFolder/
│
├── resume.pdf
├── photo.jpg
├── song.mp3
├── video.mp4
├── project.zip
└── main.py
```

After running:

```text
MyFolder/
│
├── Documents/
│   └── resume.pdf
│
├── Images/
│   └── photo.jpg
│
├── Music/
│   └── song.mp3
│
├── Videos/
│   └── video.mp4
│
├── Compressed/
│   └── project.zip
│
└── main.py
```

## 🧠 What I Learned

Through this project, I practiced:

* Python file handling
* Directory management
* `pathlib`
* Loops and conditional statements
* Dictionaries
* File extensions
* Automation using Python
* Basic error/prevention logic


## 👨‍💻 Author

**Sachin Chavan**

Aspiring Data Analyst | Python | SQL | Power BI

## ⭐ Project Purpose

This project was created to practice **Python automation and file-system management** and demonstrate how Python can be used to automate repetitive tasks.

---

### 📄 License

This project is available for educational and personal use.
