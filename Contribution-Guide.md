# 🤝 Contribution Guide

We welcome contributions to Maestro!

## 🛠️ Development Setup

1.  Clone the repo.
2.  Run `python scripts/setup.py` to install hooks locally.
3.  Make changes to Agents, Skills, or Scripts.

## 🧩 Adding a New Skill

1.  Create `skills/your-skill-name/SKILL.md`.
2.  Follow the template in `skills/_template/`.
3.  Add the skill to relevant agents in `agents/`.
4.  Update `docs/wiki/Skills.md`.

## 🤖 Adding a New Agent

1.  Create `agents/your-agent.md`.
2.  Define:
    *   **Role & Persona**: Who are they?
    *   **Tools**: What can they do?
    *   **Skills**: What do they know?
3.  Register the agent in `agents/orchestrator.md` so the Orchestrator knows about them.
4.  Update `docs/wiki/Agents.md`.

## 📜 Pull Request Process

1.  Update `CHANGELOG.md`.
2.  Run `make verify` to ensure installation integrity.
3.  Submit PR with a clear description of the new capability.
