# GitLab to Azure DevOps Migration & Git Flow Guide

## Table of Contents
1. [Overview](#overview)
2. [Migration from GitLab to Azure DevOps](#migration-from-gitlab-to-azure-devops)
3. [Git Flow Strategy](#git-flow-strategy)
4. [Detailed Workflows](#detailed-workflows)
5. [Azure DevOps Branch Policies](#azure-devops-branch-policies)
6. [Team Workflow Cheat Sheet](#team-workflow-cheat-sheet)
7. [Quick Command Reference](#quick-command-reference)
8. [Best Practices](#best-practices)

---

## Overview

This document covers our migration from GitLab to Azure DevOps and the implementation of Git Flow branching strategy for our team of 8 developers.

**Key Changes:**
- **Previous Setup**: GitLab with 2 developers, no formal branching strategy (POC phase)
- **New Setup**: Azure DevOps with 8 developers using Git Flow strategy
- **Migration Approach**: Fresh start without history (keeping only the current codebase)

---

## Migration from GitLab to Azure DevOps

### Step 1: Clone the GitLab Repository
```bash
# Clone your GitLab repo
git clone <your-gitlab-repo-url>
cd <your-project-folder>
```

### Step 2: Remove GitLab Remote
```bash
# Remove the GitLab remote
git remote remove origin
```

### Step 3: Add Azure DevOps Remote
```bash
# Add Azure DevOps as the new remote
git remote add origin <your-azure-devops-repo-url>

# Verify the remote
git remote -v
```

### Step 4: Set Up Git Flow Branches
```bash
# Rename your current branch to main (if it's not already)
git branch -M main

# Push main branch to Azure DevOps
git push -u origin main

# Create and push develop branch
git checkout -b develop
git push -u origin develop
```

### Step 5: Set Default Branch in Azure DevOps
1. Go to your Azure DevOps repository
2. Navigate to **Repos** → **Branches**
3. Click the three dots next to `develop`
4. Select **Set as default branch**
5. Confirm the change

---

## Git Flow Strategy

Our branching model consists of the following branches:

```
Git Flow Structure:
├── main (production-ready code)
├── develop (integration branch)
├── feature/* (new features from develop)
├── release/* (release preparation from develop)
└── hotfix/* (urgent fixes from main)
```

### Branch Types

**Main Branch (`main`)**
- Production-ready code only
- Every merge from release/hotfix should be tagged with official version (e.g., `v1.0.0`)
- Only accepts merges from `release/*` and `hotfix/*` branches

**Develop Branch (`develop`)**
- Integration branch for features
- Always contains the latest delivered development changes
- Source branch for feature development
- Tagged with release candidate notation (e.g., `v1.0.0-rc.1`) before creating release branches

**Feature Branches (`feature/*`)**
- Created from: `develop`
- Merged into: `develop`
- Naming: `feature/short-description`
- Used for developing new features

**Release Branches (`release/*`)**
- Created from: `develop`
- Merged into: `main` AND `develop`
- Naming: `release/v1.0.0`
- Used for release preparation (version bumps, bug fixes, documentation)
- **Lifecycle**: Created → Merged → **DELETED** (temporary, like feature branches)

**Important**: After merging a release branch, you should:
1. **Tag the commit** in `main` with the version number (e.g., `v1.0.0`) - Tags are permanent
2. **Delete the release branch** - Branches are temporary

**Hotfix Branches (`hotfix/*`)**
- Created from: `main`
- Merged into: `main` AND `develop`
- Naming: `hotfix/bug-description`
- Used for critical production fixes

---

## Git Tags Explained

### What Are Tags?

Tags are **permanent bookmarks** on specific commits - they are NOT branches. Think of them as named snapshots.

**Key Differences:**

| Feature | Branches | Tags |
|---------|----------|------|
| Purpose | Active development | Mark release points |
| Lifecycle | Temporary (deleted after merge) | Permanent (never deleted) |
| Can be updated? | Yes (new commits added) | No (immutable) |
| Example | `feature/login`, `release/v1.0.0` | `v1.0.0`, `v1.0.1` |

### Why Use Tags for Releases?

1. **Release Candidate Tracking**: Tag on `develop` marks exactly what code went into the release branch
2. **Version History**: See all releases ever made (`git tag`)
3. **Rollback**: Checkout exact code from any release (`git checkout v1.0.0`)
4. **Debugging**: Compare versions (`git diff v1.0.0-rc.1 v1.0.0` to see what changed during stabilization)
5. **Compliance**: Know exactly what code was in production on any date
6. **Azure DevOps**: Create release artifacts from tags

### Tag Commands

```bash
# Create release candidate tag on develop (before creating release branch)
git checkout develop
git pull origin develop
git tag -a v1.0.0-rc.1 -m "Release candidate 1 for version 1.0.0"
git push origin v1.0.0-rc.1

# Create official release tag on main (after release merged)
git checkout main
git pull origin main
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0

# List all tags
git tag

# List tags with pattern
git tag -l "v1.0.*"
git tag -l "*-rc.*"  # All release candidates

# View tag details
git show v1.0.0

# Checkout code at specific tag
git checkout v1.0.0-rc.1

# Compare release candidate with final release
git diff v1.0.0-rc.1 v1.0.0

# Push all tags at once (use carefully!)
git push origin --tags
```

### Our Two-Tag System

**Why we tag both develop and main:**

1. **Release Candidate Tag (`develop`)**: 
   - Marks the feature freeze moment
   - Shows exactly what code was sent to the release branch
   - Useful for auditing: "What was supposed to be in this release?"

2. **Official Release Tag (`main`)**: 
   - Marks what's actually in production
   - The "source of truth" for deployed code
   - Used for rollbacks and production debugging

**Example Timeline:**
```
Day 1:  Features complete on develop
        → Tag: v1.0.0-rc.1 (feature freeze)
        → Create: release/v1.0.0 branch

Day 2-5: Release stabilization (bug fixes in release branch)

Day 6:  Merge release → main
        → Tag: v1.0.0 (official release)
        
Result: git diff v1.0.0-rc.1 v1.0.0 shows stabilization changes
```

### Tag Naming Convention

Use semantic versioning: `vMAJOR.MINOR.PATCH`

**Release Candidate Tags (on `develop` branch):**
- `v1.0.0-rc.1` - Release candidate 1 (first attempt)
- `v1.0.0-rc.2` - Release candidate 2 (if fixes needed)
- Purpose: Marks what code is being sent to the release branch

**Official Release Tags (on `main` branch):**
- `v1.0.0` - Official production release
- Purpose: Marks what code is actually in production

**Examples:**
- Main releases: `v1.0.0`, `v2.0.0`, `v3.0.0`
- Feature releases: `v1.1.0`, `v1.2.0`, `v1.3.0`
- Patch releases: `v1.0.1`, `v1.0.2`, `v2.1.1`
- Release candidates: `v1.0.0-rc.1`, `v2.1.0-rc.1`, `v2.1.0-rc.2`

**Version Progression Example:**
```
develop: v1.0.0-rc.1 (feature freeze, creating release branch)
         ↓
release/v1.0.0 branch created
         ↓
main:    v1.0.0 (official release to production)
```

**Note**: Release candidate tags follow [Semantic Versioning pre-release notation](https://semver.org/), ensuring proper version ordering: `v1.0.0-rc.1 < v1.0.0`

---

## Detailed Workflows

### Feature Development (Most Common Workflow)

```bash
# 1. Start a new feature
git checkout develop
git pull origin develop
git checkout -b feature/user-authentication

# 2. Work on your feature (commit regularly)
git add .
git commit -m "Add login functionality"

# 3. Keep your feature branch updated with latest develop changes
# (This updates YOUR feature branch locally, NOT pushing to develop)
git checkout develop
git pull origin develop
git checkout feature/user-authentication
git merge develop
# Or use rebase for cleaner history: git rebase develop

# 4. Push your updated feature branch
git push origin feature/user-authentication

# 4. Push your feature branch
git push -u origin feature/user-authentication

# 5. Create Pull Request in Azure DevOps
# Go to Azure DevOps → Repos → Pull Requests → New Pull Request
# Source: feature/user-authentication → Target: develop

# 6. After PR is approved and merged, delete the feature branch
git checkout develop
git pull origin develop
git branch -d feature/user-authentication
git push origin --delete feature/user-authentication
```

### Release Preparation

```bash
# 1. Tag the release candidate on develop (marks what goes into release)
git checkout develop
git pull origin develop
git tag -a v1.0.0-rc.1 -m "Release candidate 1 for version 1.0.0"
git push origin v1.0.0-rc.1

# 2. Create release branch from develop
git checkout -b release/v1.0.0

# 3. Make release-specific changes (version bumps, changelog, bug fixes only)
# If you need another release candidate: tag as v1.0.0-rc.2, v1.0.0-rc.3, etc.
git add .
git commit -m "Bump version to 1.0.0"

# 4. Push release branch
git push -u origin release/v1.0.0

# 5. Create PR to main
# Azure DevOps → New PR: release/v1.0.0 → main

# 6. After merge to main, tag the official release (marks production version)
git checkout main
git pull origin main
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0
# Note: Tags are permanent and should NEVER be deleted

# 7. Merge back to develop
# Create PR: release/v1.0.0 → develop (or merge main → develop)

# 8. Delete release branch (temporary, like feature branches)
git branch -d release/v1.0.0
git push origin --delete release/v1.0.0
# Note: The BRANCH is deleted, but the TAGS remain forever (both -rc.1 and final)
```

### Hotfix for Production

```bash
# 1. Create hotfix from main
git checkout main
git pull origin main
git checkout -b hotfix/critical-bug-fix

# 2. Fix the bug
git add .
git commit -m "Fix critical security vulnerability"

# 3. Push hotfix
git push -u origin hotfix/critical-bug-fix

# 4. Create PR to main
# Azure DevOps → New PR: hotfix/critical-bug-fix → main

# 5. After merge, tag the hotfix (patch version bump)
git checkout main
git pull origin main
git tag -a v1.0.1 -m "Hotfix version 1.0.1"
git push origin v1.0.1
# Note: Hotfixes skip the -rc tag since they're urgent production fixes

# 6. Merge to develop as well
# Create PR: hotfix/critical-bug-fix → develop

# 7. Delete hotfix branch
git branch -d hotfix/critical-bug-fix
git push origin --delete hotfix/critical-bug-fix
```

---

## Azure DevOps Branch Policies

### Main Branch Policies (Strictest Protection)

1. Go to **Repos** → **Branches**
2. Click the **three dots** next to `main` → **Branch policies**
3. Configure the following:

**Require a minimum number of reviewers:**
- ☑️ Enable
- Minimum: **2 reviewers**
- ☑️ Allow requestors to approve their own changes: **UNCHECKED**
- ☑️ Prohibit the most recent pusher from approving: **CHECKED**
- ☑️ Allow completion when some reviewers vote to wait or reject: **UNCHECKED**
- ☑️ Reset code reviewer votes when there are new changes: **CHECKED**

**Check for linked work items:**
- ☑️ Required

**Check for comment resolution:**
- ☑️ Required

**Limit merge types:**
- ☑️ Enable
- Allowed merge types: **Squash merge** or **Merge (no fast-forward)** only

**Build Validation:** (if CI/CD pipeline is configured)
- ☑️ Add build policy
- Select your build pipeline
- Trigger: Automatic
- Policy requirement: Required

### Develop Branch Policies (Moderate Protection)

Follow the same process as main, but with:
- Minimum reviewers: **1**
- ☐ Prohibit the most recent pusher from approving: **UNCHECKED** (optional)
- Check for linked work items: **Optional** (not required)
- Comment resolution: **Required**

### Feature Branch Policies (Optional)

Set up automatic policies for `feature/*` branches:
1. **Branch policies** → **Add branch protection**
2. Branch name pattern: `feature/*`
3. Set minimal requirements (1 reviewer, optional checks)

### Additional Repository Settings

1. **Repos** → **Settings** (gear icon)
2. **Policies** tab:
   - ☑️ Commit author email validation
   - ☑️ File path validation
   - Maximum path length: 248
   - ☑️ Case enforcement
   - ☑️ Reserved names

### Security Permissions

1. **Project Settings** → **Repos** → **Repositories** → Your repo
2. **Security** tab:
   - Contributors: Allow `Contribute`, `Create branch`
   - Deny `Force push`, `Remove others' locks`
   - Project Administrators: Full control

---

## Team Workflow Cheat Sheet

### Daily Development Process

1. **Always start from updated develop**
   ```bash
   git checkout develop && git pull origin develop
   ```

2. **Create feature branch**
   ```bash
   git checkout -b feature/my-feature
   ```

3. **Work, commit, push**
   ```bash
   git add .
   git commit -m "Your message"
   git push -u origin feature/my-feature
   ```

4. **Create PR to develop in Azure DevOps**

5. **After approval, delete branch locally**
   ```bash
   git branch -d feature/my-feature
   ```

### Branch Naming Convention

- `feature/short-description` - New features
- `release/v1.0.0` - Release preparation
- `hotfix/bug-description` - Production hotfixes

**Examples:**
- `feature/user-authentication`
- `feature/payment-integration`
- `release/v2.1.0`
- `hotfix/login-timeout`

### Commit Message Format

Follow conventional commits format:

- `feat: Add user authentication`
- `fix: Resolve login timeout issue`
- `docs: Update API documentation`
- `refactor: Simplify payment logic`
- `test: Add unit tests for checkout`
- `chore: Update dependencies`
- `style: Fix code formatting`

---

## Quick Command Reference

### Common Operations

```bash
# Update your local repository
git fetch origin
git checkout develop
git pull origin develop

# Create and switch to new branch
git checkout -b feature/my-feature

# See what changed
git status
git diff

# Stage and commit
git add .
git commit -m "Your message"

# Push to remote
git push -u origin feature/my-feature

# Update feature branch with latest develop
git checkout develop
git pull origin develop
git checkout feature/my-feature
git merge develop

# See all branches
git branch -a

# Delete local branch
git branch -d feature/my-feature

# Delete remote branch
git push origin --delete feature/my-feature

# View commit history
git log --oneline --graph --all

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Stash changes temporarily
git stash
git stash pop

# Working with tags
git tag                           # List all tags
git tag -l "v1.0.*"              # List tags matching pattern
git tag -a v1.0.0-rc.1 -m "RC1"  # Create release candidate tag
git tag -a v1.0.0 -m "Release"   # Create official release tag
git push origin v1.0.0            # Push tag to remote
git checkout v1.0.0               # Checkout code at tag
git show v1.0.0                   # Show tag details
git diff v1.0.0-rc.1 v1.0.0      # Compare RC with final release
```

---

## Tagging Strategy Rationale

### Why We Use Release Candidate Tags

Our company uses a two-tag system for each release, which differs from basic Git Flow but provides important benefits:

**The Problem We Solve:**
- Need to know exactly what features went into a release
- Need to track changes made during release stabilization
- Need clear audit trail for compliance

**Our Solution:**
1. Tag `develop` with `-rc.1` notation before creating release branch
2. Tag `main` with final version after release is merged

**Benefits:**
- ✅ Clear feature freeze moment
- ✅ Can compare candidate vs. final: `git diff v1.0.0-rc.1 v1.0.0`
- ✅ Audit trail: "What was originally scoped for this release?"
- ✅ Industry standard notation (Semantic Versioning compliant)
- ✅ Tools understand pre-release versions correctly

**Alternative Considered:**
- Only tagging `main` (standard Git Flow)
- Would lose visibility into what was originally scoped vs. what was fixed during stabilization

### Migration from `-dev` to `-rc` Notation

**Previous Naming:** `v1.0.0-dev`  
**New Naming:** `v1.0.0-rc.1`

**Why the Change:**
- `-dev` suggests "development" not "release candidate"
- `-rc` is industry standard for release candidates
- Semantic Versioning officially supports `-rc` notation
- Better tool compatibility
- Clearer intent to team members
- Supports multiple candidates: `-rc.1`, `-rc.2`, etc.

**Process Impact:** None - same workflow, just better naming

---

## Best Practices

### Understanding Branch Updates vs Merges

**✅ ALLOWED: Updating your feature branch (no PR needed)**
```bash
# Pulling develop changes INTO your feature branch
git checkout develop
git pull origin develop
git checkout feature/my-feature
git merge develop  # Merging develop INTO feature (local operation)
git push origin feature/my-feature  # Pushing to YOUR feature branch
```

**❌ NOT ALLOWED: Direct merges to develop or main**
```bash
# NEVER do this - violates company policy!
git checkout develop
git merge feature/my-feature  # NO! Must use PR
git push origin develop  # NO! Never push directly to develop
```

**✅ CORRECT WAY: Use Pull Request**
- Create PR in Azure DevOps UI
- Get required approvals
- Merge via PR interface

### DO ✅

- **Always create a feature branch** for new work
- **Pull latest changes** from develop before starting work
- **Update your feature branch** with latest develop changes regularly (merge develop INTO your feature)
- **Always use Pull Requests** to merge into develop or main (NEVER push directly)
- **Commit frequently** with meaningful messages
- **Keep feature branches short-lived** (1-3 days ideally)
- **Write descriptive PR descriptions** explaining what and why
- **Respond to PR comments** promptly
- **Delete branches** after merging
- **Tag all releases** in main branch
- **Keep commits focused** on a single purpose
- **Test your code** before creating PR

### DON'T ❌

- **Never commit directly** to main or develop
- **Never force push** to shared branches (`git push -f`)
- **Never merge without PR approval**
- **Never delete** main or develop branches
- **Never delete tags** - they are permanent version markers
- **Don't create PRs** with hundreds of file changes
- **Don't leave PRs** unattended for days
- **Don't mix** unrelated changes in one commit
- **Don't commit** sensitive data (passwords, API keys)
- **Don't ignore** merge conflicts - resolve carefully
- **Don't work** on develop branch directly

### Code Review Guidelines

**For Reviewers:**
- Review within 24 hours
- Be constructive and respectful
- Test the changes if possible
- Check for code quality, not just functionality
- Approve only when you're confident

**For Authors:**
- Keep PRs small and focused
- Provide context in the description
- Respond to all comments
- Don't take feedback personally
- Update the PR based on feedback

---

## Troubleshooting

### Merge Conflicts

```bash
# When you encounter merge conflicts
git checkout develop
git pull origin develop
git checkout feature/my-feature
git merge develop

# Fix conflicts in your editor
# Then:
git add .
git commit -m "Resolve merge conflicts"
git push
```

### Accidentally Committed to Wrong Branch

```bash
# If you committed to develop instead of feature branch
git checkout develop
git reset --soft HEAD~1  # Undo commit, keep changes
git stash  # Save changes temporarily

git checkout -b feature/my-feature  # Create proper branch
git stash pop  # Restore changes
git add .
git commit -m "Your message"
```

### Need to Update Feature Branch

```bash
# Option 1: Merge (preserves history)
git checkout feature/my-feature
git merge develop

# Option 2: Rebase (cleaner history)
git checkout feature/my-feature
git rebase develop
```

---

## Additional Resources

- [Git Flow Original Article](https://nvie.com/posts/a-successful-git-branching-model/)
- [Azure DevOps Git Documentation](https://learn.microsoft.com/azure/devops/repos/git/)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

**Document Version:** 1.0  
**Last Updated:** October 2025  
**Maintained By:** Development Team