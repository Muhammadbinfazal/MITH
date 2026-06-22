# MITH — My Intelligent Tech Helper

> A local, offline AI-powered terminal assistant that understands plain English and executes shell commands across CMD, PowerShell, Git, and Bash.

---

## What is MITH?

MITH lets you control your computer using natural language instead of memorizing shell syntax. Instead of looking up commands, you just describe what you want:

```
MITH> list all python files in this folder
MITH> show me the last 5 git commits
MITH> how do I set up a virtual environment
MITH> delete all .log files older than 7 days
```

MITH figures out the right shell, generates the correct command, and either runs it for you or walks you through it step by step — all offline, all on your machine.

---

## Features

- **Natural Language Input** — describe what you want in plain English
- **Dual Mode** — execute commands automatically or get step-by-step instructions
- **Multi-Shell Support** — PowerShell, CMD, Git, and Bash/WSL
- **Auto Shell Detection** — MITH picks the right shell based on your request
- **File System Logging** — every file change is tracked automatically
- **7-Day Change History** — review what changed and when
- **One-Command Rollback** — restore any file to its last saved state
- **Destructive Command Confirmation** — MITH warns you before deleting anything
- **Fully Offline** — powered by Ollama + Llama 3, no internet required

---

## Requirements

- Python 3.10+
- [Ollama](https://ollama.ai) with `llama3:latest` model
- Git
- Windows 10/11 (primary target; Linux/Mac supported)
- 8GB RAM minimum (for Llama 3 8B)

---

## Setup

**1. Clone the repository**
```powershell
git clone https://github.com/yourusername/mith.git
cd mith
```

**2. Create and activate a virtual environment**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**3. Install dependencies**
```powershell
pip install -r requirements.txt
```

**4. Install Ollama and pull the model**

Download Ollama from [ollama.ai](https://ollama.ai), then:
```powershell
ollama pull llama3:latest
```
This downloads ~4.7GB. Wait for it to complete.

**5. Configure MITH (optional)**

Edit `config.json` to change the model or watch path:
```json
{
  "model": "llama3:latest",
  "watch_path": ".",
  "default_shell": "powershell",
  "log_retention_days": 7
}
```

---

## Running MITH

You need two terminals:

**Terminal 1 — Start Ollama:**
```powershell
ollama serve
```

**Terminal 2 — Start MITH:**
```powershell
.\venv\Scripts\Activate.ps1
python main.py
```

To run MITH in a specific directory:
```powershell
cd C:\Users\LENOVO\Documents\MyProject
python C:\path\to\mith\main.py
```

---

## Usage

### Execute Mode
Just describe what you want done:
```
MITH> list all files in this folder
MITH> create a folder called my_project
MITH> show running processes
MITH> stage all files and commit with message "initial commit"
MITH> delete the file report.pdf in C:\Users\LENOVO\Downloads
```

### Explain Mode
Use words like **how**, **explain**, **steps**, or **show me how**:
```
MITH> how do I initialize a git repository
MITH> explain how to set up a virtual environment
MITH> show me how to rename a file in powershell
MITH> what are the steps to push code to GitHub
```

### Targeting a Specific Shell
Mention the shell directly:
```
MITH> using git, show me the last 5 commits
MITH> in bash, find all python files recursively
MITH> using cmd, show disk usage
```

### Built-in Commands
| Command | What it does |
|---|---|
| `history` | Shows all file changes in the last 7 days |
| `revert <path>` | Restores a file to its last saved version |
| `help` | Lists available built-in commands |
| `clear` | Clears the terminal screen |
| `exit` | Shuts down MITH |

---

## Example Session

```
MITH — My Intelligent Tech Helper
Type your request. Type "exit" to quit.

>: list all python files recursively

┌─ Command (powershell) ──────────────────────────────────┐
│  Get-ChildItem -Recurse -Filter *.py                    │
│  Lists all .py files in this folder and subfolders.     │
└─────────────────────────────────────────────────────────┘

┌─ Output ────────────────────────────────────────────────┐
│  core/api_client.py                                     │
│  core/translator.py                                     │
│  shells/base.py                                         │
│  ...                                                    │
└─────────────────────────────────────────────────────────┘

>: how do I create a new git branch

┌─ How to do it ──────────────────────────────────────────┐
│  1. Open your terminal in the project folder            │
│  2. Type: git checkout -b branch-name                   │
│  3. Press Enter — your new branch is created            │
└─────────────────────────────────────────────────────────┘

>: delete the folder old_tests

⚠ This command is destructive. Continue? [y/n]: n

>: history

┌─ Recent File Changes (7 days) ──────────────────────────┐
│ Path                    Event      Time                  │
│ core/api_client.py      modified   2026-05-13 14:32:01  │
│ tests/test_phase2.py    created    2026-05-13 14:28:44  │
└─────────────────────────────────────────────────────────┘

>: exit
MITH stopped.
```

---

## Architecture

```
main.py
  └── MITHCore
        ├── PromptHandler       — classifies input, detects target shell
        ├── LocalAPIClient      — communicates with Ollama via HTTP
        ├── CommandTranslator   — parses LLM response into shell command
        ├── ShellExecutor (abstract)
        │     ├── CMDExecutor
        │     ├── PowerShellExecutor
        │     ├── BashExecutor
        │     └── GitExecutor
        ├── FileLogger          — watchdog-based file system monitoring
        ├── ChangeHistory       — SQLite-backed 7-day change log
        └── InstructionRenderer — Rich terminal UI
```

**Technology Stack:**

| Component | Technology |
|---|---|
| Language | Python 3.10+ |
| Local LLM | Ollama + Llama 3 8B |
| Shell Execution | subprocess |
| File Monitoring | watchdog |
| Change History | SQLite |
| Terminal UI | Rich |
| Testing | pytest |

---

## Known Limitations

- Ollama must be running before starting MITH
- Requires ~3GB free RAM for Llama 3 8B to run comfortably
- Windows backslashes in paths occasionally produce malformed LLM output — MITH has a multi-stage parser to handle this
- Pull requests and GitHub-specific features require the GitHub CLI (`gh`) separately
- File rollback only works on files changed after MITH started watching
- Files larger than 1MB are logged but not stored for rollback

---

## Running Tests

```powershell
pytest tests/ -v
```

Individual test files:
```powershell
pytest tests/test_executors.py -v
pytest tests/test_file_logger.py -v
pytest tests/test_translator.py -v
```

---

## Project Structure

```
mith/
├── core/
│   ├── api_client.py       # Ollama HTTP communication
│   ├── translator.py       # LLM response parser
│   ├── prompt_handler.py   # Input classifier
│   ├── prompts.py          # System prompt templates
│   └── mith_core.py        # Main controller
├── shells/
│   ├── base.py             # Abstract ShellExecutor
│   ├── cmd_executor.py
│   ├── powershell_executor.py
│   ├── bash_executor.py
│   └── git_executor.py
├── logger/
│   ├── file_logger.py      # watchdog file monitoring
│   └── change_history.py   # SQLite change log
├── ui/
│   └── renderer.py         # Rich terminal UI
├── tests/
│   ├── test_executors.py
│   ├── test_file_logger.py
│   └── test_translator.py
├── main.py                 # Entry point
├── config.json             # Configuration
└── requirements.txt
```

---

## Team

| Name | Role |
|---|---|
| Husnain Ahmad | Developer |
| Muhammad Bin Fazal | Developer |
| Muhammad Muaaz Bin Mujahid | Developer |

**Course Teacher:** Dr. Adeel Muzaffar Syed
**Lab Engineer:** Faisal Zia
**Institution:** Bahria University — Department of Software Engineering (BSE 2B)

---

## License

This project was developed as an OOP course project at Bahria University, 2026.
