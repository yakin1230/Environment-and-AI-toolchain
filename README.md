# Environment and AI Toolchain

Internship assignment: set up a local development environment and practice AI-assisted work in Cursor.

This repository documents the toolchain (Node.js, npm, Git, GitHub, and Cursor) and the workflow used for version control and documentation. It is not an application yet.

## Prerequisites

- Node.js (LTS) and npm
- Git
- A GitHub account
- [Cursor](https://cursor.com)

Confirm the install with:

```bash
node -v
npm -v
git --version
```

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/yakin1230/Environment-and-AI-toolchain.git
   cd Environment-and-AI-toolchain
   ```

2. Open the folder in Cursor.
3. There is no app to run yet. Project instructions for the AI assistant live in `CLAUDE.md`.

## Objectives

- Install and verify Node.js, npm, Git, and Cursor.
- Connect the project to GitHub.
- Use Conventional Commits for every change.
- Use Cursor to review and improve documentation, then check the result before committing.

## Technology stack

- Node.js (LTS)
- npm
- JavaScript
- Git and GitHub
- Cursor IDE

## Development workflow

1. Environment setup (Node.js, npm, Git, Cursor)
2. GitHub repository and `.gitignore`
3. Project documentation (`README.md`, `CLAUDE.md`)
4. Commits in Conventional Commits format
5. AI-assisted README review, then a human pass before commit

### Commit messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
type: short description
```

Examples:

- `docs: add project README`
- `chore: add gitignore for Node.js`

## Repository structure

```text
.
├── assets/
│   ├── github-commit-history.png
│   ├── readmeUpdate.png
│   └── readmeSC.png
├── README.md
├── CLAUDE.md
├── LICENSE
└── .gitignore
```

## AI-Assisted Workflow Evidence

### 1. Cursor AI README Review

![Cursor AI README Review](assets/readmeSC.png)

### 2. Cursor AI README Improvement

![Updated README](assets/readmeUpdate.png)

### 3. Git Commit History

![GitHub Commit History](assets/github-commit-history.png)

## Project status

Initial environment setup and documentation are complete. Application code has not been added yet.

## Author

Yakin Ansari

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).