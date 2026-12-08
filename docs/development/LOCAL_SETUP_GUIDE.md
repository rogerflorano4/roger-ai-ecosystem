# Local Development Setup

**Status:** Starter guide; application stack not yet selected.

## Current status
This repository currently contains documentation and placeholder folders only. There is no application to run yet. Final setup commands will be added after the implementation stack is approved.

## Tools to prepare
The beginner roadmap identifies Visual Studio Code, Git, Node.js LTS and a modern browser for the initial web-development phase. Python and n8n are introduced later.

## Clone the repository
```bash
git clone https://github.com/rogerflorano4/roger-ai-ecosystem.git
cd roger-ai-ecosystem
```

## Inspect and open
```bash
git status
git branch
code .
```
If the code command is unavailable, open VS Code and choose File → Open Folder.

## Git basics
```bash
git status
git add .
git commit -m "Describe the change"
git push
```
Review staged changes before committing. Never commit .env files, credentials, private documents or local databases containing personal data.

## Important
Do not install dependencies or run scripts that are not present in the repository. Application-specific commands will be documented with the first implementation.
