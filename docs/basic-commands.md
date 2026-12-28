
## 2. Member 3 – Git Branching

<badge color="success">File: docs/branching.md</badge>

```markdown
# Git Branching

## 1. Introduction

Git branching allows developers to work on different features independently.

A branch is a separate line of development in a Git repository.

The main branch usually contains the stable version of a project.

Developers can create new branches without affecting the main branch.

Branching makes teamwork easier and helps organize development tasks.

## 2. Important Branch Commands

- git branch: Lists available branches.
- git branch name: Creates a new branch.
- git switch name: Switches to another branch.
- git switch -c name: Creates and switches to a branch.
- git merge name: Merges another branch.
- git branch -d name: Deletes a local branch.

## 3. Examples

```bash
git branch
git switch -c feature/login