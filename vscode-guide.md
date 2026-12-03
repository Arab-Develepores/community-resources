# Visual Studio Code: Setup and Everyday Workflow

Visual Studio Code (VS Code) is a code editor. It provides editing, extensions, an integrated terminal, and debugging integrations. It is not the same product as Visual Studio, and it does not automatically install every language compiler or runtime.

## 1. Install VS Code

Download it from the official website:

https://code.visualstudio.com/

Choose the installer for your operating system. During Windows installation, options such as adding VS Code to PATH or adding an **Open with Code** context-menu action can be convenient.

## 2. Open a project folder

1. Create a folder for your project.
2. Open VS Code.
3. Select **File → Open Folder**.
4. Choose the folder.

A project folder is useful because the editor can show all related files together. It can also store workspace-specific settings.

## 3. Learn the main areas

- **Explorer:** browse and manage project files.
- **Editor:** write and edit code.
- **Search:** find text across the project.
- **Source Control:** view Git changes and make commits.
- **Run and Debug:** launch and debug supported programs.
- **Extensions:** add language and workflow support.
- **Terminal:** run commands from inside the editor.

## 4. Install language support

Open Extensions using `Ctrl + Shift + X`. Search for extensions from trusted publishers and check the publisher before installing.

Examples:

| Language | Extension or tool |
|---|---|
| Python | Python extension by Microsoft |
| C/C++ | C/C++ extension by Microsoft |
| Java | Extension Pack for Java by Microsoft |
| JavaScript / TypeScript | Built-in language support; ESLint can help with linting |
| Many languages | Search the Marketplace for a reputable extension |

An extension provides editor features; it may not include the language runtime or compiler.

## 5. Install the language runtime or compiler

Examples:

- Python: https://www.python.org/downloads/
- Node.js for JavaScript outside the browser: https://nodejs.org/
- .NET SDK for C#: https://dotnet.microsoft.com/download
- C++ compiler options: https://code.visualstudio.com/docs/languages/cpp

After installing a tool, open a new terminal and check that its command is available. For example:

```bash
python --version
node --version
dotnet --version
```

The exact command depends on the installed tool and operating system.

## 6. Run a simple Python file

1. Install Python.
2. Install the Microsoft Python extension.
3. Create `hello.py`.
4. Add:

```python
print("Hello from VS Code!")
```

5. Open the integrated terminal and run:

```bash
python hello.py
```

If `python` is not recognized on Windows, check that Python is installed and added to PATH. Depending on the installation, the launcher command `py hello.py` may work.

## 7. Use the integrated terminal

Open it with:

```text
Ctrl + `
```

The terminal starts in or near your workspace folder. You can use it for Git, package installation, compiling, running tests, and other development commands.

## 8. Use debugging

Debugging lets you pause a program and inspect what is happening.

A typical workflow:

1. Open a supported source file.
2. Click beside a line number to add a breakpoint.
3. Open **Run and Debug**.
4. Choose or configure the appropriate debugger.
5. Start debugging.
6. Inspect variables and step through the program.

A breakpoint pauses execution at a chosen line. It helps you inspect program state instead of guessing why the output is wrong.

Debugging support depends on the language, extension, and installed tools.

## 9. Useful shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Shift + P` | Command Palette |
| `Ctrl + P` | Quickly open a file |
| `Ctrl + Shift + X` | Extensions |
| `Ctrl + `` | Integrated terminal |
| `Ctrl + /` | Toggle line comment |
| `Ctrl + ,` | Settings |
| `F5` | Start or continue debugging |

Shortcuts may vary by operating system and keyboard layout.

## 10. Keep your setup clean

- Install only extensions you need.
- Review extension publishers and permissions.
- Keep project-specific dependencies in the project environment.
- Do not store API keys or passwords in source files.
- Use Git to track meaningful changes.
- Avoid changing settings you do not understand; you can search Settings to find their descriptions.

## 11. VS Code vs Visual Studio

**Visual Studio Code** is a flexible editor that uses extensions and external tools.

**Visual Studio** is a separate integrated development environment with workloads and project tooling, commonly used for .NET and C++ development.

Official downloads:
- VS Code: https://code.visualstudio.com/
- Visual Studio: https://visualstudio.microsoft.com/

## Official documentation

- Getting started: https://code.visualstudio.com/docs
- Tips and tricks: https://code.visualstudio.com/docs/getstarted/tips-and-tricks
- Extensions: https://marketplace.visualstudio.com/vscode

---

*Arab Developers — Learn. Build. Connect.*
