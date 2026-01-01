# 🔄 Workflow & Internals

Maestro uses a sophisticated workflow engine to manage the AI's context and behavior throughout the development session.

## 🎣 Hook System

Maestro intercepts Claude Code's lifecycle events using Python scripts located in `scripts/`.

### `SessionStart` Hook
When you launch Claude, `session_hooks.py` executes:
1.  **Project Detection**: Identifies if it's a React, Node, Python, etc. project.
2.  **OS Detection**: Configures paths for Windows/Mac/Linux.
3.  **Dependency Scan**: Runs `dependency_scanner.py` to map file relationships.
4.  **Context Generation**: Creates `CODEBASE.md` with project tree, dependencies, and rules.

### `SessionEnd` Hook
Clean up tasks, generating session reports (future feature).

## 📊 Dependency Scanner

The `dependency_scanner.py` is a powerful static analysis tool that runs automatically.

*   **Identifies**:
    *   Imports (ES6, CommonJS, Python relative/absolute).
    *   API Calls (`fetch`, `axios`).
    *   Database Models (Prisma).
*   **Outputs**:
    *   Annotates the project tree in `CODEBASE.md`.
    *   Example: `api.ts ← App.tsx, Auth.tsx` (shows what files depend on `api.ts`).
    *   Generates a "High-Impact Files" report for files used in many places.

> **Why?** This gives the AI "eyes" to see how changing one file might break others *before* it writes any code.

## 🎭 Behavioral Modes

Maestro switches between different "Modes" to optimize performance.

1.  **SOLO_DEVELOPER** (Default): Balanced autonomy.
2.  **PAIR_PROGRAMMER**: Highly interactive, asks before doing.
3.  **CODE_MONKEY**: Pure execution, no questioning.
4.  **ARCHITECT**: High-level planning, no coding.
5.  **CTO**: Strategic oversight, tech stack decisions.

The **Orchestrator** agent manages these modes based on the task complexity.
