# Experiment 10: Git and Version Control

A sample web project demonstrating Git repository initialization, commits, feature branching, merging, and syncing with a remote GitHub repository.

## Step-by-Step Commands

1. Verify Git is installed:
```bash
git --version
```

2. Configure your name and email (if not already set):
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

3. Initialize the repository and make the initial commit:
```bash
git init -b main
git status
git add .
git commit -m "Initial commit: add sample web page"
```

4. Create a feature branch, make an edit, and commit:
```bash
git checkout -b feature-home
# Edit index.html (e.g., add a footer or welcome line)
git add .
git commit -m "Add home page section"
```

5. Switch back to `main` and merge `feature-home`:
```bash
git checkout main
git merge feature-home
```

6. Connect to your GitHub repository and push:
```bash
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

7. View commit history:
```bash
git log --oneline --graph --all
```
