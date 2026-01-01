# 📚 Skills System

Skills in Maestro are reusable knowledge units that provide agents with specific capabilities, patterns, and best practices. They act as "plugins" for the agent's brain.

## 🧩 How Skills Work

When an agent is activated, it loads relevant skills from the `skills/` directory. A skill file (`SKILL.md`) contains:
1.  **System Prompt additions**: New instructions for the AI.
2.  **Context**: Code patterns, templates, and reference material.
3.  **Workflows**: Step-by-step guides for specific tasks.

## 📂 Skill Categories

### 🏗️ Architecture & Design
*   `architecture`: Design systems, patterns, trade-off analysis.
*   `design-system`: UI constraints, color palettes, typography.
*   `api-designer`: REST/GraphQL best practices.

### 💻 Development
*   `backend`: Node.js/Python server patterns.
*   `frontend`: React/Vue component patterns.
*   `mobile`: React Native/Flutter guidelines.
*   `mcp-builder`: Creating Model Context Protocol servers.
*   `clean-code`: **CRITICAL** - Pragmatic coding standards.

### 🧪 Quality & Testing
*   `testing`: Unit/Integration/E2E strategies.
*   `debugging`: Systematic troubleshooting protocols.
*   `code-review-checklist`: Standards for self-review.
*   `refactoring`: Safe code modernization techniques.

### 🚀 Operations
*   `production-deployment`: CI/CD, Docker, Cloud setup.
*   `git-worktrees`: Advanced Git workflow management.
*   `powershell-windows`: Windows-specific scripting.
*   `dependency-management`: Package upgrades and security.

### 📈 Optimization & SEO
*   `seo-fundamentals`: Core SEO concepts.
*   `geo-fundamentals`: Generative Engine Optimization (AI search).
*   `optimization`: Performance tuning.

### 🧠 Cognitive
*   `ultrathink`: Deep reasoning protocol for complex problems.
*   `behavioral-modes`: Adaptive AI behavior switching.

## 🛠️ Creating Custom Skills

You can create your own skills to teach Maestro about your specific tech stack or coding standards.

1.  Create a folder: `skills/my-new-skill/`
2.  Add a `SKILL.md` file.
3.  Add the skill to an agent in `agents/my-agent.md`.
