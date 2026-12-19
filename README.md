# agent-skills

A single source of truth for personal Antigravity skills—focused on taste, domain standards, and high-leverage opt-in workflows.

## Skills Inventory

| Skill | Description |
| :--- | :--- |
| [`agent-first-architecture-audit`](./agent-first-architecture-audit/SKILL.md) | Post-human-ergonomics stack & architecture audit that strips "human-DX tax" for runtime speed, bundle size, and infra efficiency behind a user decision gate and before/after benchmarks. |
| [`frontend-design`](./frontend-design/SKILL.md) | Distinctive, intentional visual design and anti-AI-cliché aesthetic direction for web UI. |
| [`copywriting`](./copywriting/SKILL.md) | Conversion copywriting and voice preservation without AI writing tells. |
| [`swiftui-pro`](./swiftui-pro/SKILL.md) | Modern SwiftUI, Swift 6.4, iOS 27, and Apple HIG review & best practices. |
| [`systematic-debugging`](./systematic-debugging/SKILL.md) | Root-cause-first debugging protocol for non-trivial, flaky, or multi-component failures. |

---

## Installation & Local Setup

To activate these skills in your local Antigravity environment, run the installation script:

```bash
chmod +x install.sh
./install.sh
```

This symlinks all skills into your global Antigravity config directory (`~/.gemini/config/skills/`). Any edits made in this repository are immediately reflected in Antigravity across all your projects.

To remove the symlinks:
```bash
./install.sh --uninstall
```
