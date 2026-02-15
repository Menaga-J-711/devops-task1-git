# DevOps Internship - Task 1
## Version Control with Git

---

## 📌 Objective

The objective of this task is to demonstrate Git repository setup, branch creation, and manual merge conflict resolution as part of DevOps version control practices.

---

## 🛠 Tools Used

- Git
- GitHub
- VS Code
- Git Bash / PowerShell

---

## 📂 Project Overview

This repository demonstrates:

- Initializing a Git repository
- Creating multiple branches
- Making changes in different branches
- Creating a merge conflict intentionally
- Resolving the merge conflict manually
- Maintaining a clear commit history

---

## 🚀 Step-by-Step Implementation

### 1️⃣ Repository Initialization

- Created a new project folder.
- Initialized Git using:
  
  git init

- Created a file named `app.txt`.
- Added initial project description.
- Staged and committed the file.

---

### 2️⃣ Creating Feature Branches

Two branches were created to simulate parallel development:

- `feature-1`
- `feature-2`

Commands used:

git checkout -b feature-1  
git checkout -b feature-2  

---

### 3️⃣ Making Changes in Branches

- In **feature-1**, login functionality description was added.
- In **feature-2**, payment functionality description was added.
- Each change was committed separately.

This simulates multiple developers working on different features.

---

### 4️⃣ Merging Branches

- First, `feature-1` was merged into `main`.
- Then, `feature-2` was merged into `main`.

During the second merge, Git detected a conflict because both branches modified the same section of `app.txt`.

---

## ⚠️ Merge Conflict

Git displayed conflict markers inside the file:

<<<<<<< HEAD  
Feature 1 changes  
=======  
Feature 2 changes  
>>>>>>> feature-2  

This happened because Git could not automatically decide which changes to keep.

---

## 🔧 Conflict Resolution

The conflict was resolved manually by:

1. Opening the conflicted file.
2. Removing conflict markers.
3. Combining both feature changes.
4. Saving the file.
5. Staging and committing the resolved version.

Command used:

git add .  
git commit -m "Resolved merge conflict between feature-1 and feature-2"

---

## ✅ Final Outcome

- Successfully created and managed branches.
- Intentionally generated a merge conflict.
- Resolved the conflict manually.
- Maintained a clean and clear commit history.
- Pushed the repository to GitHub.

---

## 📚 Learning Outcome

Through this task, the following Git concepts were practiced:

- Repository initialization
- Branch creation and switching
- Commit management
- Merge operations
- Merge conflict handling
- Importance of documentation in version control

---

## 📁 Repository Structure

devops-task1-git/  
│  
├── app.txt  
└── README.md  

---

## 🎯 Conclusion

This task demonstrates fundamental Git operations required in DevOps workflows. Understanding branching strategies and merge conflict resolution is essential for collaborative software development and CI/CD environments.