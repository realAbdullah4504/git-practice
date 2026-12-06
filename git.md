# Contributing to Ateitis Platform

## Git Branching Workflow

This document outlines the recommended Git branching strategy for the Ateitis platform to maintain clean history and avoid duplicate commits.

## Branch Creation Rules

### ✅ **DO:**
```bash
# Always create feature branches from main
# Or from the appropriate parent branch if there's a genuine dependency
git checkout main
git pull origin main
git checkout -b feature/your-feature-name
```

### ❌ **DON'T:**
```bash
# Don't create branches from other feature branches unless necessary
git checkout feature/other-feature
git checkout -b feature/new-feature  # This creates unnecessary stacking
```

## When Stacking is Necessary

### **Only stack when there's a genuine dependency:**
```bash
# Example: feature/audit-recording depends on feature/structured-logging
git checkout feature/structured-logging
git checkout -b feature/audit-event-recording
```

### **Document the dependency:**
- Add a note in the PR description: "This branch depends on feature/structured-logging"
- Keep the dependency chain clear and minimal

## Merge Strategy

### ✅ **Use --no-ff for stacked branches:**
```bash
# Preserves commit hashes, makes rebase work correctly
git merge --no-ff feature/structured-application-logging
```

### ❌ **Avoid squash merge for stacked branches:**
```bash
# Creates new hashes, breaks rebase duplicate detection
git merge --squash feature/structured-application-logging
```

## Rebasing Best Practices

### ✅ **Always rebase, never merge:**
```bash
# Good: Clean linear history
git rebase main

# Bad: Creates merge commits, messy history
git merge main
```

### ✅ **Use --force-with-lease:**
```bash
# Safer than --force, prevents overwriting others' work
git push --force-with-lease origin feature/branch-name
```

### ✅ **Rebase after parent merges:**
```bash
# When parent merges to main, immediately rebase child
git checkout feature/child-branch
git fetch origin
git rebase origin/main
```

## Regular Maintenance

### ✅ **Keep branches up to date:**
```bash
# Regularly rebase your feature branches onto main
git fetch origin
git rebase origin/main
```

### ✅ **Clean up merged branches:**
```bash
# Delete local and remote branches after merge
git branch -d feature/merged-branch
git push origin --delete feature/merged-branch
```

### ✅ **Prune stale branches:**
```bash
# Regularly clean up old branches
git fetch --all --prune
```

## Making Changes to Stacked Branches

### **Scenario 1: Fix bug in parent feature**
```bash
# You're on feature/audit-event-recording
# You find a bug in feature/structured-application-logging

# Switch to parent
git checkout feature/structured-application-logging
# Fix the bug
git add .
git commit -m "fix: resolve logging bug"
git push origin feature/structured-application-logging

# Rebase child onto updated parent
git checkout feature/audit-event-recording
git rebase feature/structured-application-logging
git push --force-with-lease origin feature/audit-event-recording
```

### **Scenario 2: Parent merged to main**
```bash
# feature/structured-application-logging was merged to main
# You're on feature/audit-event-recording

git checkout feature/audit-event-recording
git fetch origin
git rebase origin/main
# Git will skip the structured-logging commit (already in main)
# Only your audit commits will be replayed
git push --force-with-lease origin feature/audit-event-recording
```

### **Scenario 3: Add new feature that depends on current stack**
```bash
# You're on feature/business-audit-event-instrumentation
# You need to add a new feature that depends on it

git checkout feature/business-audit-event-instrumentation
git checkout -b feature/new-dependent-feature
# Your new branch is based on business-audit-event-instrumentation
# Make your changes
git add .
git commit -m "feat: add new dependent feature"
git push origin feature/new-dependent-feature
```

## Emergency Recovery

### **If duplicates happen:**
```bash
# Don't panic - you can always clean up
# Create a clean branch from main
git checkout main
git checkout -b feature/clean-branch

# Cherry-pick only the unique commits
git cherry-pick <commit-hash>

# Replace the old branch
git branch -D feature/old-branch
git branch -m feature/clean-branch feature/old-branch
git push --force-with-lease origin feature/old-branch
```

## Code Review Checklist

- [ ] Branch created from main (or documented parent)
- [ ] No unnecessary stacking
- [ ] PR targets main (not other feature branches)
- [ ] Clean commit history
- [ ] Dependencies documented in PR description
- [ ] Tests pass locally
- [ ] No merge conflicts

## Summary Checklist

- [ ] Create branches from main (unless genuine dependency)
- [ ] Use --no-ff for merges
- [ ] Always rebase, never merge
- [ ] Use --force-with-lease for pushes
- [ ] Rebase children after parents merge
- [ ] Keep branches up to date regularly
- [ ] Clean up merged branches
- [ ] Document your workflow

## Questions?

If you have questions about this workflow, please reach out to the team lead or create an issue in the repository.
