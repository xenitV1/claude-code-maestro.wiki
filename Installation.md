# Installation Guide

Maestro is designed to work as a configuration layer on top of **Claude Code CLI**.

## ✅ Prerequisites

1.  **Claude Code CLI**: Must be installed and authenticated.
    ```bash
    npm install -g @anthropic-ai/claude-code
    claude login
    ```
2.  **Python 3.8+**: Used for automation hooks.
3.  **Git**: For version control integration.

## 📥 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/xenitV1/claude-code-maestro.git
cd claude-code-maestro
```

### 2. Run Setup Script

Maestro comes with a cross-platform setup script that handles configuration automatically.

#### Windows (PowerShell)
```powershell
python scripts/setup.py
```

#### macOS / Linux
```bash
python3 scripts/setup.py
```

## 🧪 Verification

After installation, verify that everything is working correctly:

1.  **Restart** your terminal.
2.  Run the verification command:
    ```bash
    make verify
    # OR
    python scripts/setup.py --verify
    ```
3.  Start Claude Code to see the Maestro initialization:
    ```bash
    claude
    ```
    You should see the "Maestro" banner and the `CODEBASE.md` context being loaded.

## 📂 Installation Layout

The setup script creates the following structure in your home directory:

*   **Windows**: `%USERPROFILE%\.claude\`
*   **macOS/Linux**: `~/.claude/`

```text
.claude/
├── agents/           # Specialized AI personas
├── skills/           # Knowledge & Patterns
├── scripts/          # Python automation hooks
├── data/             # Project data & reports
├── settings.json     # Configuration file
├── CLAUDE.md         # Main behavioral rules
└── CODEBASE.md       # (Generated) Project context
```
