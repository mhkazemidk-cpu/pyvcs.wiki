# pyvcs Wiki

Welcome to the pyvcs Wiki! This page provides detailed documentation for using and understanding the pyvcs project, a lightweight, snapshot-based version control system (VCS) written in Python with a graphical user interface (GUI) built using PySide6.

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
  - [Command-Line Interface](#command-line-interface)
  - [GUI Interface](#gui-interface)
- [Architecture](#architecture)
  - [File Structure](#file-structure)
  - [Core Components](#core-components)
- [Features](#features)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Overview

pyvcs is a minimalistic VCS designed for local directory tracking. It creates snapshots of files, storing their contents as hashed blobs and metadata in JSON manifests. Changes are detected automatically via a file watcher or triggered manually through the GUI. The system is suitable for small projects, personal use, or learning about VCS concepts but lacks advanced features like branching or remote repositories.

## Installation

### Prerequisites
- Python 3.8 or higher
- PySide6 (for the GUI)
- watchdog (for file monitoring)

### Steps
1. Clone the repository:
   ```
   git clone https://github.com/mhkazemidk-cpu/pyvcs.git
   cd pyvcs
   ```
2. Install dependencies:
   ```
   pip install PySide6 watchdog
   ```

## Usage

### Command-Line Interface

Run `main.py` to interact with pyvcs:

- **Initialize a new repository** (creates `.pyvcs` directory and launches GUI):
  ```
  python main.py --init /path/to/your/project
  ```
- **Open an existing repository** (defaults to current directory if `--path` omitted):
  ```
  python main.py --path /path/to/your/project
  ```
  or
  ```
  python main.py
  ```

### GUI Interface

The GUI, built with PySide6, provides an interactive way to manage snapshots:

- **Manual Snapshot**: Click "Manual snapshot" to create a snapshot with an optional message.
- **Timeline**: Displays snapshots as clickable dots. Select up to two snapshots for comparison (latest auto-selected if none chosen).
- **File Tree**: Shows files in the selected snapshot(s). Colors indicate:
  - Green: Added files
  - Red: Removed files
  - Blue: Modified files
  Click a file to view its diff.
- **Summary View**: Displays snapshot metadata (timestamp, message).
- **Diff View**: Shows unified diffs for text files or a note for binary files.
- **Edit Message**: Edit the message of a single selected snapshot.
- **Export Overview**: Saves a CSV (`snapshot_overview.csv`) summarizing changes between two snapshots.
- **Show Snapshot**: Displays the CSV overview as an HTML table in the diff view.

## Architecture

### File Structure

- **`main.py`**: Entry point, handles CLI arguments and launches the GUI.
- **`vcs.py`**: Core VCS logic, including repository initialization, snapshot creation, and file hashing.
- **`ui.py`**: GUI implementation with timeline, file tree, and diff views.
- **`watcher.py`**: File system monitoring using `watchdog` for auto-snapshots.
- **`utils.py`**: Utility functions for SHA1 hashing of files and bytes.
- **`config.py`**: Manages configuration storage in `.pyvcs_config.json` (minimal use currently).
- **`.pyvcs/`** (repository directory):
  - `blobs/`: Stores file contents as SHA1-hashed files.
  - `manifests/`: Stores JSON manifests for snapshots (format: `<fingerprint>-<timestamp>.json`).
  - `HEAD`: Tracks the current snapshot fingerprint.

### Core Components

- **Repository (`Repo` class)**:
  - Initializes `.pyvcs` structure.
  - Collects files, computes SHA1 hashes, and creates snapshots.
  - Stores unique blobs and manifests with metadata (fingerprint, timestamp, message, file info).
- **Snapshot Mechanism**:
  - Scans directory, excluding `.pyvcs`.
  - Computes file hashes and sizes.
  - Generates a fingerprint for the file set.
  - Creates a new manifest if the fingerprint differs from `HEAD`.
- **File Watcher (`AutoWatcher` class)**:
  - Uses `watchdog` to detect file system events (create/modify/delete).
  - Debounces events (default: 2 seconds) to avoid rapid snapshots.
- **GUI (`MainWindow` and `Timeline` classes)**:
  - Displays snapshots on a scrollable timeline.
  - Shows file tree with change highlights.
  - Renders diffs using `difflib` for text files.
- **Storage**:
  - Blobs are stored only if their hash is unique, saving space.
  - Manifests include file paths, hashes, sizes, and metadata.
- **Diffing**:
  - Uses `difflib` for text-based unified diffs.
  - Binary files are flagged but not diffed.

## Features

- **Automatic Snapshots**: Triggered by file changes with a debounce delay.
- **Manual Snapshots**: User-initiated with custom messages.
- **Timeline Navigation**: Select and compare snapshots visually.
- **File Tree**: Browse and compare file structures across snapshots.
- **Diff Views**: Text-based diffs for whole snapshots or individual files.
- **Message Editing**: Add or update snapshot messages.
- **Export Overview**: Generate CSV summaries of changes.
- **Snapshot Display**: View exported summaries as HTML tables.
- **Efficient Storage**: Deduplicates files using SHA1 hashes.

## Limitations

- No support for branching, merging, or conflict resolution.
- No remote repository or collaboration features.
- Text-only diffs; binary files are not diffed.
- Ignores `.pyvcs` directory and handles file read errors silently.
- Performance may degrade in large directories due to full-tree scans.
- No undo or revert functionality.
- Limited configuration options (`.pyvcs_config.json` is underutilized).

## Troubleshooting

- **GUI not launching**:
  - Ensure PySide6 is installed: `pip install PySide6`.
  - Verify the repository exists or use `--init` to create one.
- **Snapshots not updating**:
  - Check if `watchdog` is installed: `pip install watchdog`.
  - Ensure the monitored directory is accessible and not locked.
  - Look for errors in console output (debug logs are enabled).
- **Diffs not showing**:
  - Binary files are not diffed; check if the file is text-based.
  - Ensure two snapshots are selected for comparison.
- **Export issues**:
  - Verify write permissions in the repository root for `snapshot_overview.csv`.
- **Performance issues**:
  - Large directories may slow snapshot creation. Consider excluding unnecessary subdirectories in future updates.

## Contributing

We welcome contributions! To contribute:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit changes (`git commit -m "Add your feature"`).
4. Push to the branch (`git push origin feature/your-feature`).
5. Open a pull request.

Please include tests and update documentation for new features.

## License

pyvcs is licensed under the MIT License. See the [LICENSE](LICENSE) file for details (if not present, assume standard MIT terms).