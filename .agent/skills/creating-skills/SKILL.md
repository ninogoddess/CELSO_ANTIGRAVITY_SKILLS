---
name: creating-skills
description: Generates high-quality Antigravity skills following standardized structural and writing principles. Use when the user wants to create a new skill or automate skill generation.
---

# GeminiSkills Creator

## When to use this skill
- Use this skill when the user asks to "build a skill", "create a skill", or "develop an agent capability".
- Use this skill to ensure all new skills follow the official Antigravity hierarchy and naming standards.

## Workflow
1.  **Requirement Gathering**: Identify the core task the skill should perform.
2.  **Naming & Description**: 
    - Determine a gerund-form name (e.g., `automating-tests`).
    - Write a third-person description with specific triggers.
3.  **Structure Creation**:
    - Initialize `.agent/skills/<skill-name>/`.
    - Create `SKILL.md` with the required YAML frontmatter.
4.  **Content Implementation**:
    - Write the "When to use", "Workflow", and "Instructions" sections.
    - Adhere to the "Claude Way" (Conciseness, Progressive Disclosure, Forward Slashes).
5.  **Validation**:
    - Check for YAML compliance.
    - Ensure all paths use `/`.
    - Verify that the logic is actionable and avoids redundancy.

## Instructions

### 1. Core Structural Requirements
Every skill generated must follow this folder hierarchy:
- `<skill-name>/`
    - `SKILL.md` (Required: Main logic and instructions)
    - `scripts/` (Optional: Helper scripts)
    - `examples/` (Optional: Reference implementations)
    - `resources/` (Optional: Templates or assets)

### 2. YAML Frontmatter Standards
The `SKILL.md` must start with YAML frontmatter:
- **name**: Gerund form (e.g., `testing-code`). Max 64 chars. Lowercase, numbers, and hyphens only.
- **description**: Written in **third person**. Include specific keywords. Max 1024 chars.

### 3. Writing Principles
* **Conciseness**: Assume the agent is smart. Focus only on the unique logic.
* **Progressive Disclosure**: Keep `SKILL.md` under 500 lines. Use sub-files if needed.
* **Forward Slashes**: Always use `/` for paths.
* **Degrees of Freedom**: 
    - **Bullet Points**: For heuristics/high-freedom.
    - **Code Blocks**: For medium-freedom templates.
    - **Bash Commands**: For low-freedom operations.

### 4. Workflow & Feedback Loops
- Include a markdown **checklist** for the agent to track progress.
- Use a **Plan-Validate-Execute** pattern.
- Instructions for scripts should be "black boxes"—suggest `--help` if the agent is unsure.

## Resources
- [See official templates](resources/TEMPLATES.md)
