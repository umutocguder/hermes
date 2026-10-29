<!-- Created by 11Hopem -->
<!-- Copyright (c) 2026 11Hopem. All rights reserved. -->
<!-- Licensed under 11Hopem Proprietary License. -->

# Hermes Project Specification & Agent Guidelines

## 1. Project Overview & Vision
- **Project Name:** Hermes
- **Repository:** `umutocguder/hermes` (Private)
- **Directory:** `/Users/umut/mycodespaces/hermes`
- **Owner / Author:** 11Hopem (`Umut Öçgüder <umutocgdr@gmail.com>`)
- **Brand URL:** [11Hopem](https://11hopem.com)
- **IDE Project ID:** `205962a0-77fe-426d-a317-b5f4d94dfdd7`

Hermes is initialized as a dedicated autonomous communication, message routing, and intelligent dispatch hub within the personal project suite (`~/mycodespaces/`). 

> [!NOTE]
> Project initialization state: Project skeleton established per user instruction ("kod yazma sadece proje aç"). Application logic will be added based on incoming product specifications.

---

## 2. Directory Layout
```
/Users/umut/mycodespaces/hermes/
├── AGENTS.md                  # Project architecture, guidelines, and commands (This file)
├── CLAUDE.md                  # Claude Code agent pointer (@AGENTS.md)
├── WORKLOG.md                 # AI Handoff Ready development ledger
├── README.md                  # Comprehensive project showcase & documentation
├── .gitignore                 # VCS hygiene rules
├── .github/
│   └── workflows/
│       └── ci-cd.yml          # Automated CI pipeline
├── assets/
│   └── images/
│       ├── logo.svg           # High-aesthetic vector brand logo
│       └── favicon.svg        # Optimized vector favicon
├── src/                       # Application source modules (to be expanded)
├── tests/                     # Automated unit and integration test suites
├── scripts/                   # Operational and maintenance utility scripts
└── data/                      # Local JSON / ledger state files
```

---

## 3. Mandatory Development Rules (Strict Compliance)

### 3.1 Strict English Standard in Code & Artifacts (Rule 3)
- All source files, comments, docstrings, variables, function signatures, error messages, and commit messages MUST be 100% English.
- Turkish is reserved strictly for communicating with Umut in chat interactions.

### 3.2 Confidentiality & Company Isolation (Rule 1)
- Never mix or import company projects or proprietary data (`/Users/umut/intetra/*`) into Hermes.
- Hermes is strictly an isolated personal solution under `~/mycodespaces/`.

### 3.3 Automated Testing & Zero Untested Code (Rule 8)
- Any newly implemented module or feature in `src/` must be paired with automated tests in `tests/`.
- Pre-commit verification requires 100% test pass rate (`python3 -m unittest discover -s tests`).

### 3.4 Brand Identity & Attribution (Rule 9)
- All code files must contain the standard `Created by 11Hopem` header.
- Any UI or documentation links must link strictly to `https://11hopem.com`.
- Never use 'Software Ltd. Şti.' under any circumstance.

### 3.5 Autonomous Logging & Handoff (Rule 5)
- Document all architectural additions, changes, and test outcomes in `WORKLOG.md` using the AI Handoff Ready format.

---

## 4. Operational Commands

### Test Execution
```bash
python3 -m unittest discover -s tests -v
```

### Git Synchronization
```bash
git add .
git commit -m "feat/chore: <descriptive message>"
git push origin main
```
