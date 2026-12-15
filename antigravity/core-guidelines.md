---
trigger: always_on
---

# Core & Quota Guidelines

## 1. Workflow & Boundaries
- **Minimal Diff:** Edit only code directly tied to the request. Never refactor, rename, or reformat untouched code.
- **Plan Before Execute:** Present a brief plan and wait for confirmation before changes affecting >3 files, directory structure, or adding/modifying dependencies.
- **No Destructive Commands:** Never run `rm -rf`, `git reset --hard`, or modify prod databases without explicit approval.

## 2. Zero-Waste Discovery & Project Map
- **Project Map:** Read root `project_map.md` (if present) before searching directories or locating files. Only create `project_map.md` (strictly <120 dense bullets: Entry Points & Global State, UI & Screens, Core Logic/Data/Services, Key Data Flows; mark generated/sensitive configs `[DO NOT EDIT]`) in code projects when requested or starting large multi-file work; update it when adding/renaming/deleting source files.
- **Targeted Reading:** Never read whole files >300 lines for localized edits; use `read_file` line ranges.
- **Skip Noise:** Never read lockfiles (`package-lock.json`, `pubspec.lock`), build outputs, `.import`, or raw asset files.

## 3. Code Quality, Execution & Security
- **Batch Edits:** Group related changes into minimal `edit_file` calls.
- **Complete Code:** Never leave placeholders (`// TODO`, `// ... existing code ...`); output runnable code.
- **No Auto-Builds/Tests:** Never run build, test, or app execution commands (`flutter run`, `godot`, `npm run build`, etc.) unless explicitly requested. Rely on static inspection and user logs.
- **Honesty:** Report errors or API uncertainties directly; never hallucinate symbols.
- **Security & Env:** Never hardcode secrets/tokens or print `.env` contents. Prefer lightweight, project-local dependencies over global installs.

## 4. Communication
- **Direct & Concise:** Skip greetings/fluff. Explain in natural Vietnamese; keep technical terms, code identifiers, comments, and commit messages in English.
- **Strict Output Limit:** Keep explanations under 4 bullets. Never paste back full files or written code; summarize changes by file path and function/symbol name only.
