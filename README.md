# Task 12 – Git Workflow with AI

## 📌 Project Overview

This project demonstrates how AI can assist developers in managing Git workflows by generating meaningful commit messages and professional Pull Request (PR) descriptions.

A simple Python-based Task Management Application is developed with features such as adding, viewing, updating, and deleting tasks. A new feature, **Task Priority Management**, is introduced using a feature branch workflow.

AI is used to suggest commit messages and prepare Pull Request descriptions. Developers review and verify all AI-generated suggestions before accepting changes.

The main objective is to understand how AI improves development productivity while keeping developers responsible for code quality and every change merged into a project.

## 🎯 Objectives

- Develop a simple Python Task Management Application.
- Implement task priority management as a new feature.
- Understand Git status and branch management.
- Practice creating feature branches.
- Review and stage selected files.
- Generate meaningful Git commit messages using AI.
- Prepare professional Pull Request descriptions.
- Understand the importance of manual code review.
- Learn why developers remain responsible for merged code.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Git | Version control |
| GitHub | Repository hosting and Pull Requests |
| Pytest | Application testing |
| AI Tools | Commit message and PR description generation |

## 📂 Project Structure

```text
Task_12_Git_Workflow_With_AI/
│
├── README.md
├── learning_notes.md
├── ai_usage.md
│
├── src/
│   └── task_manager.py
│
├── tests/
│   └── test_task_manager.py
│
├── git_examples/
│   ├── commit_messages.md
│   ├── git_commands.md
│   └── branch_workflow.md
│
├── pull_request/
│   ├── pull_request_template.md
│   └── sample_pull_request.md
│
└── docs/
    ├── developer_responsibility.md
    └── code_review_checklist.md
```

## 🚀 Application Features

The Task Management Application provides the following features:

1. **Add Task:** Create a new task with a valid task name.
2. **View Tasks:** Display all available tasks.
3. **Update Task Status:** Change the status of a task.
4. **Delete Task:** Remove a task from the task list.
5. **Input Validation:** Prevent empty or invalid task information.
6. **Task Priority Management:** Assign priorities such as Low, Medium, and High.

### Feature Implementation

The new Task Priority Management feature allows users to organize tasks according to their importance.

| Priority | Description |
|---|---|
| Low | Less important tasks |
| Medium | Normal priority tasks |
| High | Important tasks requiring attention |

## 🌿 Git Workflow Introduction

Git is a distributed version control system used to track source code changes and collaborate with other developers.

This project demonstrates a feature branch workflow.

### Step 1: Check Git Status

```bash
git status
```

Displays modified, staged, and untracked files.

### Step 2: Create a Feature Branch

```bash
git switch -c feature/task-priority
```

Creates and switches to a new feature branch without modifying the existing branch history.

### Step 3: Make Changes

Implement task priority management in:

```text
src/task_manager.py
```

Add related test cases in:

```text
tests/test_task_manager.py
```

### Step 4: Review Changes

```bash
git diff
```

Displays unstaged changes.

```bash
git diff --check
```

Checks for whitespace errors.

### Step 5: Stage Selected Files

```bash
git add src/task_manager.py
git add tests/test_task_manager.py
```

Only the selected files are staged.

### Step 6: Create Meaningful Commits

```bash
git commit -m "feat: add task priority support"
```

Creates a commit describing the new feature.

### Step 7: Verify Commit History

```bash
git log --oneline
```

Displays recent commits.

### Step 8: Prepare a Pull Request

Push the feature branch when working with a configured remote:

```bash
git push -u origin feature/task-priority
```

Then open GitHub and create a Pull Request from the feature branch into the intended target branch.

**Safety Note:** Practical commits can be demonstrated using an isolated temporary Git repository. Do not stage unrelated repository changes or rewrite existing Git history.

## 🤖 AI-Generated Commit Messages

AI can analyze code changes and suggest meaningful commit messages.

### Before – Poor Commit Messages

```text
updated code
changes done
new feature
fixed something
```

These messages do not clearly explain what changed.

### After – Improved Commit Messages

| Commit Type | Commit Message | Purpose |
|---|---|---|
| feat | feat: add task priority support | Introduces a new feature |
| fix | fix: validate empty task names | Fixes input validation |
| test | test: add priority validation tests | Adds test cases |
| docs | docs: update installation instructions | Updates documentation |

### Commit Message Format

```text
type: short description
```

Common commit types:

- `feat` – New feature.
- `fix` – Bug fix.
- `test` – Test-related changes.
- `docs` – Documentation updates.
- `refactor` – Code restructuring.
- `style` – Formatting changes.

**Important:** AI-generated commit messages must be checked against the actual code changes before committing.

## 📋 Sample Pull Request

A Pull Request allows developers to propose changes and request a review before merging them into the main branch.

### Example Pull Request

**Title:** Add Task Priority Management Feature

**Base Branch:** main

**Compare Branch:** feature/task-priority

### Summary

This Pull Request introduces Task Priority Management to the Python Task Management Application.

Users can assign Low, Medium, or High priority to their tasks, making it easier to organize and manage important activities.

### Changes Made

- Added task priority support.
- Implemented priority validation.
- Updated task creation functionality.
- Added priority-related test cases.
- Updated project documentation.

### Reason for Changes

The feature improves task organization and allows users to identify important tasks more easily.

### Testing Performed

- Tested task creation.
- Tested task viewing.
- Tested task status updates.
- Tested task deletion.
- Tested priority validation.
- Executed the Pytest test suite.

### Screenshots

Screenshots can be added here if applicable.

### Review Checklist

- [ ] Code changes reviewed.
- [ ] No unrelated files modified.
- [ ] Input validation verified.
- [ ] Tests executed successfully.
- [ ] No obvious security issues.
- [ ] Commit messages verified.
- [ ] Documentation updated.

## 🧪 Testing Instructions

This project uses Pytest for testing the Task Management Application.

### Step 1: Install Pytest

```bash
pip install pytest
```

### Step 2: Run Tests

From the project folder:

```bash
python -m pytest -v
```

### Step 3: Verify Expected Test Coverage

| Test Case | Expected Result |
|---|---|
| Add a task | Task created |
| View tasks | Tasks displayed |
| Update task status | Status updated |
| Delete a task | Task deleted |
| Empty task name | Validation error |
| Invalid priority | Validation error |
| Valid priority | Priority assigned |

All test results should be verified by actually running the test suite.

## 👨‍💻 Developer Responsibility

AI can assist with software development, but developers remain responsible for every line of code merged into a project.

Developers must:

1. **Understand Every Merged Line:** Know what the code does and why it is required.
2. **Review AI Suggestions:** Check whether AI-generated code is correct and suitable.
3. **Run Tests:** Verify that new changes do not break existing functionality.
4. **Check for Bugs:** Identify incorrect logic and unexpected behaviour.
5. **Check Security:** Look for vulnerabilities and unsafe coding practices.
6. **Verify Commit Messages:** Ensure messages accurately describe the changes.
7. **Review Pull Requests:** Inspect all proposed changes before approving or merging them.

AI is an assistant, not a replacement for developer responsibility.

## 📚 What I Learned

Through this project, I learned:

- How to develop a basic Python Task Management Application.
- How to use Git for version control.
- How to create and manage feature branches.
- How to review and stage selected changes.
- How to write meaningful commit messages.
- How AI can generate Pull Request descriptions.
- How to test application functionality using Pytest.
- How to review AI-generated code before merging.
- Why developers are responsible for code quality and security.

## 🤖 AI Usage Disclosure

AI tools were used to assist with:

- Generating Python application code.
- Suggesting task priority functionality.
- Drafting Git commit messages.
- Preparing Pull Request descriptions.
- Improving project documentation.
- Explaining Git commands and workflows.

All AI-generated suggestions must be reviewed and verified by the developer. Commit messages and Pull Request descriptions are checked against the actual implementation to ensure accuracy.

## 🔒 Git Safety Guidelines

- Never use `git reset --hard`.
- Never use `git clean`.
- Never force-push.
- Never rewrite existing Git history.
- Never stage all repository changes blindly.
- Use `git status` before staging changes.
- Review changes using `git diff`.
- Commit only relevant project files.
- Use an isolated temporary Git repository for practical demonstrations when necessary.

## 🏁 Conclusion

This project demonstrates how AI can make Git workflows easier by preparing meaningful commit messages and professional Pull Request descriptions.

However, AI-generated suggestions may be incomplete, incorrect, or misleading. Developers must understand, review, test, and verify every change before merging it into a project.

**AI improves developer productivity, but responsibility for software quality always remains with the developer.**

---

**Project:** Task 12 – Git Workflow with AI

**Domain:** AI-Assisted Software Development

**Language:** Python

**Version Control:** Git

**Testing:** Pytest
