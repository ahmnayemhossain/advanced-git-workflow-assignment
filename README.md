# Advanced Git Workflow & Version Control Assignment

## Student Information

- **Name:** A. H. M Nayem Hossain
- **Student ID:** 01732373660
- **Department:** DevOps Batch 11
- **Semester/Module:** Module 2
- **Teacher Name:** MD Sarowar Alam
- **Designation:** Lead Instructor
- **Institute:** ostad.app
- **Submission Date:** 15 April 2026

## GitHub Repository Link

https://github.com/ahmnayemhossain/advanced-git-workflow-assignment.git

---

## Objective

The purpose of this assignment is to demonstrate advanced Git workflow practices
including repository initialization, branching strategy, merge and rebase
workflow, and commit history management using interactive rebase.

---

## Task 1: Repository Initialization

In this task, a new Git repository was created and initialized successfully. The
required branches `main`, `develop`, and `feature/login` were also created to
set up the initial project structure.

### Commands Used

```bash
mkdir advanced-git-workflow-assignment
cd advanced-git-workflow-assignment
git init
echo "# Advanced Git Workflow Assignment" > README.md
git add README.md
git commit -m "chore: initial commit"
git branch -M main
git checkout -b develop
git checkout -b feature/login
git branch
```

### Screenshot 1: Repository Initialization

**Description:** The initial repository structure and required branches `main`,
`develop`, and `feature/login` are shown.

![Screenshot 1](screenshots/Screenshot1.png)

---

## Task 2: Branching Workflow

In this task, two feature branches and one bugfix branch were created. The
`feature/payment` branch was integrated into `develop` using merge strategy, and
the `feature/profile` branch was integrated using rebase strategy. The
`bugfix/login-error` branch was also merged into `develop` to complete the
workflow.

### Commands Used

```bash
git checkout develop
git checkout -b feature/payment
echo "payment module" > payment.txt
git add payment.txt
git commit -m "feat(payment): add payment module"

git checkout develop
git checkout -b feature/profile
echo "profile module" > profile.txt
git add profile.txt
git commit -m "feat(profile): add profile module"

git checkout develop
git checkout -b bugfix/login-error
echo "login error fixed" > login-fix.txt
git add login-fix.txt
git commit -m "fix(login): resolve login error"

git checkout develop
git merge --no-ff feature/payment -m "merge: feature/payment into develop"

git checkout feature/profile
git rebase develop
git checkout develop
git merge feature/profile

git merge --no-ff bugfix/login-error -m "merge: bugfix/login-error into develop"
git log --oneline --graph --all
```

### Screenshot 2: Branching Workflow

**Description:** The feature branches, bugfix branch, and branch integration
using merge and rebase strategies are shown.

![Screenshot 2](screenshots/Screenshot2.png)

---

## Task 3: Commit History Management

In this task, at least 5 commits were created in the `feature/login` branch.
Then interactive rebase was used to manage commit history. Multiple commits were
combined using squash, and one commit message was modified using reword. This
made the branch history cleaner and more professional.

### Commands Used

```bash
git checkout feature/login

echo "login form" >> login.txt
git add login.txt
git commit -m "feat(login): add login form"

echo "email field" >> login.txt
git add login.txt
git commit -m "feat(login): add email field"

echo "password field" >> login.txt
git add login.txt
git commit -m "feat(login): add password field"

echo "remember me" >> login.txt
git add login.txt
git commit -m "feat(login): add remember me"

echo "validation message" >> login.txt
git add login.txt
git commit -m "feat(login): add validation message"

git log --oneline
git rebase -i HEAD~5
git log --oneline -5
git log --oneline --graph --all
git branch
```

### Interactive Rebase Actions

- `reword` was used to modify a commit message.
- `squash` was used to combine multiple commits into one.

### Final Cleaned Commit Message

```bash
feat(login): create login form with email and password fields
```

### Screenshot 3: Cleaned Commit History

**Description:** The commit history of the `feature/login` branch was cleaned
using interactive rebase, including squash and reword.

![Screenshot 3](screenshots/Screenshot3.png)

### Screenshot 4: Git Branch Graph

**Description:** The repository branch structure and the merge and rebase
workflow are shown in graph format.

![Screenshot 4](screenshots/Screenshot4.png)

### Screenshot 5: Branch List

**Description:** The list of all created branches is shown, including `main`,
`develop`, feature branches, and bugfix branch.

![Screenshot 5](screenshots/Screenshot5.png)

---

## Explanation

### Merge vs Rebase

**Merge** combines two branches together and usually creates a merge commit. It
preserves the full branch history.

**Rebase** moves one branch on top of another branch. It creates a cleaner and
more linear project history.

### Squash and Reword

**Squash** combines multiple commits into a single commit. It is useful for
cleaning up small or unnecessary commits.

**Reword** changes the commit message without changing the commit content.

---

## Conclusion

This assignment demonstrates enterprise-level Git workflow practices including
repository initialization, branching strategy, merge and rebase integration, and
professional commit history management using squash and reword.
