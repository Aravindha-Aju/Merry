# Merry — Browser-Based Project Builder & Code Editor

**Structure. Build. Edit.**

Merry is a lightweight, browser-based project builder designed to simplify the process of creating, organizing, editing, and managing software project structures.

Instead of manually creating folders and files one by one, Merry allows developers to paste an existing directory tree, convert it into a structured workspace, edit files through an integrated code editor, and export the complete project as a ZIP archive.

Merry combines a project explorer, code editor, local project storage, folder synchronization, and preview functionality in a single standalone HTML application.

---

## 1. Overview

Working with a new software project often involves creating directories, generating files, organizing source code, and maintaining a consistent project structure.

Merry simplifies this workflow by allowing users to define a project structure using plain text.

For example, a developer can paste:

```text
my-project/
├── src/
│   ├── main.py
│   ├── utils/
│   │   └── helpers.py
│   └── config.py
├── tests/
│   └── test_main.py
├── requirements.txt
└── README.md
```

Merry parses the structure and generates the corresponding folders and files inside its workspace.

Users can then open files, write or modify code, manage the project, and export the complete structure.

## 2. Key Features

### Project Structure Generator

- Generate project structures from pasted directory trees.
- Supports common tree characters such as `├──`, `└──`, and `│`.
- Supports indentation-based structures and full file paths.
- Automatically identifies folders and files.
- Displays parsed folder and file counts.
- Shows parsing errors and warnings before project creation.
- Supports creating an empty project.

### Integrated Code Editor

Merry includes the Monaco Editor, the editor technology used by Visual Studio Code.

Features include:

- Syntax-aware code editing.
- Multiple open-file tabs.
- Automatic editor layout.
- Line numbers and minimap.
- Bracket pair colorization.
- Indentation guides.
- Smooth scrolling.
- Automatic language detection based on file extensions.

A built-in basic textarea editor is available as a fallback if Monaco fails to load.

### Project Explorer

Manage the complete project through a directory-tree interface.

- Create files and folders.
- Navigate through nested directories.
- Rename and delete project items.
- Move and organize files.
- Expand and collapse folders.
- Open multiple files in editor tabs.
- View the active file path and editor status.

### Automatic Saving

Merry uses browser-based IndexedDB storage to preserve projects.

- Automatically saves changes approximately 800 milliseconds after editing.
- Saves project structure and file contents.
- Preserves open tabs and workspace UI state.
- Supports manual saving of the active file.
- Supports saving the complete project.
- Maintains project information between browser sessions.

### Local Folder Integration

Merry supports linking a project to a folder on the user's computer through the browser's File System Access API.

Available operations:

- Link a local folder.
- Push project changes to the linked folder.
- Pull files from the linked folder into the project.
- Reconnect to a previously linked folder.
- Unlink a folder without deleting the browser-based project.

This allows users to work with a browser-managed project while synchronizing its files with a local directory.

### Import and Export

Merry supports ZIP-based project transfer.

- Import existing projects from `.zip` archives.
- Export complete projects as `.zip` archives.
- Export individual folders.
- Preserve directory structure during export.

### Paste Path and Paste Code

Two utilities make working with larger projects easier.

**Paste Path**
- Enter or paste a file path.
- Locate the corresponding file in the project.
- Navigate directly to the required location.

**Paste Code**
- Paste code into the currently open file.
- Choose how the pasted content should be applied.
- Insert content at the cursor, append it, or replace existing content.

### Run and Preview

Merry provides basic preview support for selected file types.

| File type | Supported operation |
|---|---|
| HTML | Render in a sandboxed preview |
| Markdown | Basic Markdown rendering |
| SVG | Render SVG content |
| JSON | Validate JSON syntax |
| Other files | Edit and export |

**Note:** Merry is a project editor and preview utility, not a complete execution environment for arbitrary programming languages.

---

## 3. Application Workflow

The typical workflow inside Merry is:

1. Create a new project or import an existing ZIP archive.
2. Paste a directory tree or start with an empty project.
3. Allow Merry to parse and validate the structure.
4. Create the project workspace.
5. Open files through the project explorer.
6. Write or modify code using the integrated editor.
7. Save automatically or manually.
8. Link a local folder if filesystem synchronization is required.
9. Export the project as a ZIP archive when finished.

---

## 4. Technical Architecture

Merry is implemented as a standalone HTML application using client-side technologies.

### Architecture Overview

```text
Merry Application
│
├── User Interface
│   ├── Landing Page
│   ├── Project Dashboard
│   ├── Project Explorer
│   ├── Editor Workspace
│   ├── File Tabs
│   ├── Status Bar
│   └── Modal System
│
├── Project Management
│   ├── Project Creation
│   ├── Directory Tree Parser
│   ├── File System Model
│   ├── File Operations
│   └── Undo / Redo
│
├── Editor Engine
│   ├── Monaco Editor
│   ├── Basic Editor Fallback
│   └── Editor State Management
│
├── Storage Layer
│   ├── IndexedDB
│   ├── Project Records
│   ├── Autosave
│   └── Workspace State
│
├── Local Filesystem Integration
│   ├── Folder Linking
│   ├── Permission Handling
│   ├── Push to Disk
│   └── Pull from Disk
│
└── Import / Export
    ├── ZIP Import
    ├── ZIP Generation
    └── Folder Export
```

### Core Components

| Component | Responsibility |
|---|---|
| Parser | Converts text-based directory structures into project trees |
| File System Model | Represents folders, files, paths, and file contents |
| Project Manager | Creates, opens, renames, and deletes projects |
| Editor Engine | Handles code editing and editor state |
| Storage Layer | Persists project data using IndexedDB |
| Folder Integration | Synchronizes project files with local folders |
| Archive Manager | Handles ZIP import and export |
| Preview Engine | Provides previews for supported file types |

---

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface styling and layout |
| JavaScript | Application logic |
| Monaco Editor | Integrated code editor |
| IndexedDB | Persistent browser storage |
| File System Access API | Local folder integration |
| JSZip | ZIP archive processing |
| FileSaver.js | Exporting generated archives |

### External Dependencies

The application loads the following libraries through CDN:

- Monaco Editor `0.45.0`
- JSZip `3.10.1`
- FileSaver.js `2.0.5`

An internet connection is required to load these external libraries. The basic editor fallback is available if Monaco cannot be loaded.

---

## 6. Data Storage and Persistence

Merry uses IndexedDB rather than a traditional backend database.

The application creates a database named `Merry` with an object store named `projects`.

Each project record contains information such as:

- Project ID and name.
- Creation and last-updated timestamps.
- Serialized directory tree.
- File and folder statistics.
- Open editor tabs.
- Active file.
- Expanded folder state.
- Optional linked-folder handle.

### Autosave Process

When a user edits a file:

1. The editor detects the content change.
2. The updated content is committed to the in-memory project filesystem.
3. The file is marked as modified.
4. A delayed save is scheduled.
5. The project tree, file contents, and workspace state are written to IndexedDB.
6. Pending changes are synchronized to a linked local folder when available and permitted.

This design allows Merry to preserve project data without requiring a dedicated backend server.

---

## 7. Installation and Usage

Merry is a standalone HTML application. It does not require a package installation or build process.

### Option 1 — Run Directly

1. Download or clone this repository.
2. Open `Merry.html` in a supported browser.
3. Create a project and start working.

### Option 2 — Run Through a Local Server

Using Python:

```bash
git clone https://github.com/YOUR_USERNAME/Merry.git

cd Merry

python -m http.server 8000
```

Open the following address:

```text
http://localhost:8000/Merry.html
```

A local server is recommended, particularly when using local folder integration.

### Using Merry

**Create a project**
- Select **New Project**.
- Enter a project name.
- Paste a directory tree.
- Review the parsed structure.
- Select **Create Project**.

**Edit files**
- Select a file from the Explorer.
- Edit its contents in the editor.
- Use the save controls or allow autosave to preserve changes.

**Import a project**
- Select **Import .zip**.
- Choose a ZIP archive.
- Open the imported project.

**Export a project**
- Open the project.
- Select **Export**.
- Save the generated ZIP archive.

---

## 8. Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + S` | Save active file |
| `Ctrl + Shift + S` | Save all files |
| `Ctrl + W` | Close active file |
| `Ctrl + Alt + N` | Create a new file |
| `Ctrl + F` | Search in the editor |
| `Ctrl + Z` | Undo project operation |
| `Ctrl + Y` | Redo project operation |
| `F2` | Rename selected item |
| `Delete` | Delete selected item |
| `Ctrl + P` | Paste Path |
| `Ctrl + Shift + V` | Paste Code |

*Note: Some shortcuts are handled by Monaco Editor when the code editor has focus. Undo and redo for project operations are handled outside the editor.*

---

## 9. Browser Compatibility

Merry uses modern browser APIs.

| Feature | Requirement |
|---|---|
| Project storage | IndexedDB support |
| Code editor | JavaScript and external CDN access |
| ZIP import/export | JavaScript and browser download support |
| Local folder linking | File System Access API |
| Folder synchronization | Browser permission to access the linked folder |

For local folder integration, use a compatible Chromium-based browser such as Google Chrome, Microsoft Edge, or Opera.

The File System Access API generally requires a secure context, such as HTTPS or localhost.

---

## 10. Project Structure

The repository can be kept simple because the current application is implemented in one HTML file.

```text
Merry/
│
├── Merry.html
└── README.md
```

`Merry.html` contains the application's interface, styles, application logic, project management, editor integration, storage handling, and import/export functionality.

---

## 11. Current Scope and Limitations

Merry is designed as a client-side project builder and editor.

Current implementation considerations:

- No backend server or cloud database is included.
- Project persistence depends on browser IndexedDB.
- External editor and archive libraries are loaded through CDN.
- Local folder integration depends on browser API support and permissions.
- Preview functionality is limited to HTML, Markdown, SVG, and JSON.
- It does not provide a terminal, package manager, or general-purpose execution environment.
- Browser storage is not a replacement for an independent project backup. Export important projects regularly.

---

## 12. Future Development

Potential directions for future versions include:

- Advanced project templates.
- Improved code search across the entire workspace.
- More preview and file-format support.
- Git integration.
- Project-level settings.
- Enhanced code navigation.
- Configurable editor preferences.
- Additional import and export formats.
- Improved project validation and diagnostics.

These are possible future enhancements, not features currently claimed by version 1.1.

---

## 13. Version Information

**Project:** Merry  
**Version:** 1.1  
**Category:** Browser-Based Project Builder and Code Editor  
**Architecture:** Client-Side Application  
**Primary Language:** JavaScript  
**Storage:** IndexedDB

---

## License

No license is currently specified. Add a `LICENSE` file before distributing the project under an open-source license.

---

## Final Note

Merry brings project structure generation, code editing, browser-based persistence, local folder synchronization, and ZIP-based project management into one lightweight workspace.

**Merry — Structure. Build. Edit.**
