# DiskScope – Disk Analyzer and Storage Management Utility

## Operating Systems Project

DiskScope is a command-line disk and file-system analysis utility developed in **C** for the **Operating Systems** course. It provides several tools for analyzing storage usage, files, directories, duplicate files, permissions, and real-time directory activity.

The project demonstrates practical use of **Linux/POSIX system calls and operating-system interfaces**.

---

## Features

DiskScope provides the following eight features:

### 1. Disk Overview
Displays:
- Total disk space
- Used space
- Free space
- Available space

The information is obtained using the `statvfs()` system call.

### 2. Directory Analyzer
Recursively analyzes a selected directory and displays:
- Total number of files
- Total number of folders
- Combined size of regular files

Uses directory-handling functions such as `opendir()`, `readdir()`, and `closedir()`.

### 3. Largest File Finder
Searches a directory recursively and identifies the **top 10 largest files**.

It displays the file paths and their sizes.

### 4. File Categorization
Categorizes files according to their extensions into:

- Images
- Videos
- Documents
- Audio
- Archives
- Others

It displays the number of files and total storage used by each category.

### 5. Duplicate File Detector
Searches for files with identical contents.

The program first compares file sizes and then compares file contents using `read()` and `memcmp()`.

**No files are deleted or modified.**

### 6. Storage Report Generator
Generates a text report containing:
- Scanned directory
- Date and time
- Disk information
- Directory statistics
- File categories
- Top 10 largest files

### 7. Real-Time Directory Monitor
Uses the Linux **inotify** interface to monitor a selected directory in real time.

It can detect:
- File creation
- File deletion
- File modification
- File movement

The monitor watches the selected directory and not its subdirectories.

### 8. File Permissions Analyzer
Recursively checks regular files and identifies files that are **world-writable**.

It displays:
- File paths
- Permission modes
- Number of files checked
- Number of world-writable files

---

## Technologies Used

- **Programming Language:** C
- **Operating System:** Linux
- **Compiler:** GCC
- **System Interfaces:** POSIX / Linux system calls
- **Directory Handling:** `opendir()`, `readdir()`, `closedir()`
- **File Metadata:** `lstat()`
- **Filesystem Statistics:** `statvfs()`
- **File I/O:** `open()`, `read()`, `write()`, `close()`
- **Dynamic Memory:** `realloc()`, `free()`
- **Real-Time Monitoring:** Linux `inotify`

---

## Project Structure

```text
Disk-Analyzer-Storage-Management-Utility/
│
├── DiskScope/
│   └── main.c
│
├── DiskScope_Project_Report_Formatted.docx
│
└── README.md
```

---

## Compilation

Navigate to the `DiskScope` directory and compile the program using GCC:

```bash
cd DiskScope
gcc -Wall -Wextra main.c -o diskscope
```

---

## Running the Program

After compilation, run:

```bash
./diskscope
```

The program displays an interactive menu:

```text
====================================
       DISKSCOPE - DISK ANALYZER
====================================
1. Disk Overview
2. Directory Analyzer
3. Largest File Finder
4. File Categorization
5. Duplicate File Detector
6. Storage Report Generator
7. Real-Time Directory Monitor
8. File Permissions Analyzer
9. Exit

Enter your choice:
```

Select a feature by entering its corresponding number.

---

## Operating-System Concepts Demonstrated

This project demonstrates several important Operating Systems concepts, including:

- File-system management
- Directory traversal
- File metadata and permissions
- System calls
- File input/output
- Dynamic memory management
- Storage management
- Event-driven monitoring
- Linux kernel interfaces

---

## Unique Feature

One of the main features of DiskScope is the **Real-Time Directory Monitor**.

Instead of repeatedly scanning a directory, the program uses Linux `inotify` to receive notifications from the operating system when changes occur. This demonstrates how a user-space application can interact with the Linux kernel to monitor filesystem events.

---

## Project Limitations

- Disk Overview reports information for the filesystem containing the root directory.
- The Real-Time Directory Monitor watches only the selected directory, not its subdirectories.
- File categorization depends on filename extensions.
- The Permissions Analyzer focuses on world-writable regular files.
- Directory traversal may skip files or directories that the program does not have permission to access.

---

## Project Report

A detailed project report containing the project description, features, workflow, system calls, limitations, and screenshots is included in this repository.

---

## Course Information

**Course:** CS311 – Operating Systems  
**Semester:** Fall 2026  
**Project:** DiskScope – Disk Analyzer  
**Language:** C  
**Platform:** Linux

---

## Authors

- Sharmeen Shahid – [2024583]
- Fatima Tuz Zahra – [2024179]

