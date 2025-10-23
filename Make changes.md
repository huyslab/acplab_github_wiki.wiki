# Make changes: commits, issues, and PRs

Development with GitHub seems intuitive: you just make changes to files, commit them, and push them to the remote repository. However, as our team grows and the codebase becomes more complex, we need a more structured approach to manage changes effectively. This means to keep record of all changes made, communicate them clearly, and avoid conflicts when working collaboratively. This document outlines the recommended workflow for making changes using issues and pull requests (PRs), along with best practices for commit messages to leverage semantic versioning.

# How to make changes (in general)

**The current approach we're using revolves around issues and pull requests.**

1. **Create an issue**
   * When creating an issue, make sure the title or body has a (relatively) clear description of the issue.
   * It would be better to include metadata for issues, such as assignees (who can help or tackle the issue), labels/types, and projects.
   * If it's related to other issues, it might be worthwhile to mention them so that these issues can be cross-referenced. This can be helpful when addressing multiple issues with a single branch.

2. **Create a new branch for the issue(s)**
   * Since the main branch is now protected, we need to create a new branch for the issues we want to solve.
   * When starting to work on the feature branch, a good practice is to rebase on the main branch to keep the feature updated and minimize conflicts.

3. **Commit changes**
   * If we're now using semantic release for automatic version bumping, which is a great tool to keep track of important changes, it would be better to use [**conventional commits**](https://www.conventionalcommits.org/en/v1.0.0/#summary).
   * However, it's fine to write casually as long as the PR merge commit follows the conventional commit style.
   * See below for more

4. **Open a pull request**
   * Once a branch is ready to merge into the main branch, we can open a pull request on GitHub.
   * The major protection rule for main is to have at least one person review and approve the pull request.
   * So it's crucial to designate a reviewer (or more). To help with the review process, the code owner can also review the code and leave comments, and we can ask Copilot for help to review the code.
   * When the pull request is approved, one can choose to merge, squash, or rebase. I prefer merge since it keeps all the commit history, but squash can also be very helpful to create a cohesive and integrated commit.
   * See below for more

5. **Wait for the automatic release and chill!**

# How to make changes (in real cases)

One thing I realized from taking the approach above was that sometimes a change can be just one line or even one word. Do we really bother to create a branch and PR, and even bump up the version just for that?

**The answer: It depends on the impact, not the size.**

## Decision Framework

Use this flowchart to decide your approach:

### Ask yourself: "Does this change affect users or collaborators?"

**YES** → Use the full workflow (issue → branch → PR)
- Bug fixes that affect functionality
- New features, even small ones
- Changes to APIs or interfaces
- Performance improvements
- Breaking changes

**NO** → Consider a simplified approach
- Fixing typos in documentation
- Updating comments
- Formatting/style changes that don't affect behavior
- Internal refactoring with no external impact

## Workflow Options

### Option 1: Full Workflow (Recommended for Most Changes)
```
Issue (#123) → Branch (feature/fix-scoring) → Commits → PR → Merge → Release
```
**When to use**: Any user-facing change, bug fixes, new features

**Example**:
```bash
# Even for a one-line fix
git checkout -b fix/correct-typo-in-calculation
git commit -m "fix: correct division by zero in scoring"
# Open PR, get review, merge
# Result: Patch release (0.3.0 → 0.3.1)
```

### Option 2: Direct Commit to Main (Use Sparingly)
```
Quick fix → Commit directly → No PR
```
**When to use**: Documentation typos, README updates, comment fixes

**Requirements**:
- Must have permission to push to main (limited team members)
- Change must be trivial and non-functional
- Still use conventional commit format

**Example**:
```bash
git checkout main
git pull
git commit -m "docs: fix typo in README"
git push
# Result: No release (docs commits don't trigger releases)
```

### Option 3: Hotfix Workflow (Urgent Issues)
```
Critical Bug → Hotfix Branch → Fast-track PR → Merge → Immediate Release
```
**When to use**: Production bugs, security issues, critical failures

**Process**:
1. Create hotfix branch from main: `git checkout -b hotfix/critical-bug`
2. Make minimal fix
3. Use `fix:` or `fix!:` commit message depending on severity
4. Open PR with "HOTFIX" label
5. Request immediate review
6. Merge and deploy

**Example**:
```bash
git checkout -b hotfix/data-loss-bug
git commit -m "fix!: prevent data loss in save function"
# Emergency PR review and merge
# Result: Major or patch release depending on breaking nature
```

## Practical Guidelines

### Size Doesn't Equal Impact

❌ **Don't skip the workflow for:**
```javascript
// One-line change, but affects users
- return score * 100;  // This was wrong
+ return score / 100;  // This is correct
```
**Why**: This is a bug fix that affects behavior → Use full workflow

✅ **Can skip PR for:**
```javascript
// Fixing a typo in a comment
- // Calcualte the score
+ // Calculate the score
```
**Why**: No functional impact → Direct commit acceptable (if you have permissions)

### When in Doubt, Use the Full Workflow

The overhead of creating a PR is minimal, and benefits include:
- Code review catches issues
- Creates discussion thread
- Maintains audit trail
- Trains semantic-release habits

## Batching Small Changes

If you have multiple small changes (e.g., several typos, multiple documentation updates), consider:

1. **Batch them in one PR**:
```bash
git checkout -b docs/cleanup-documentation
git commit -m "fix typo in README"
git commit -m "update installation guide"
git commit -m "clarify API documentation"
# Squash and merge with: "docs: cleanup and improve documentation"
```

2. **Use a single semantic commit for the batch**:
```bash
docs: improve documentation clarity

- Fix typos in README
- Update installation guide  
- Clarify API examples
```

## Team Agreements

To avoid confusion, we should agree on:

1. **Who can commit directly to main?**
   - Recommendation: Only for `docs:` and `chore:` commits
   - Suggested limit: Project leads only

2. **What constitutes a "hotfix"?**
   - Production is broken
   - Data loss or security vulnerability
   - Users cannot complete core workflows

3. **When to bundle vs. separate?**
   - Separate: Different types of changes (feat + fix)
   - Bundle: Multiple similar changes (several typo fixes)

## Common Scenarios

### "I noticed a typo while working on a feature"

**Option A**: Fix it in your feature branch
```bash
# In your feature branch
git commit -m "fix: correct calculation typo"
git commit -m "feat: add new assessment task"
# Both changes go in the same PR
```

**Option B**: Fix it separately
```bash
# Create a quick fix branch
git checkout -b fix/typo-in-calculation
git commit -m "fix: correct variable name typo"
# Quick PR, then return to feature work
```

### "I need to update dependencies"
```bash
git checkout -b chore/update-dependencies
git commit -m "chore: update lodash to 4.17.21"
git commit -m "chore: update testing libraries"
# PR with: "chore: update project dependencies"
# Result: No release (chore commits don't trigger releases)
```

### "I'm refactoring code but not changing behavior"
```bash
git checkout -b refactor/clean-up-scoring-logic
git commit -m "refactor: extract scoring calculation to separate function"
git commit -m "refactor: improve variable naming"
# PR with: "refactor: improve scoring module organization"  
# Result: No release, but still good to review
```

## Summary: When to Use What

| Scenario | Workflow | Example Commit | Release? |
|----------|----------|----------------|----------|
| Bug fix (user-facing) | Full workflow | `fix: correct calculation` | Patch |
| New feature | Full workflow | `feat: add new task` | Minor |
| Breaking change | Full workflow | `feat!: change API` | Major |
| Documentation typo | Direct commit* | `docs: fix typo` | No |
| Code refactoring | Full workflow | `refactor: clean up` | No |
| Dependency update | Full workflow | `chore: update deps` | No |
| Critical production bug | Hotfix workflow | `fix!: prevent crash` | Varies |

\* Only if you have permissions; otherwise use full workflow

**Golden Rule**: If you're unsure, use the full workflow. The few extra minutes spent on a PR are worth the safety and collaboration benefits.

# How to take the advantage of semantic release

**Semantic-release analyzes ALL commits since the last release and uses the HIGHEST release type** to determine the version bump.

### Example PR with Multiple Commits

Let's say you have a PR with these commits:
```bash
commit 1: "docs: update README file"           # → No release
commit 2: "fix: correct scoring calculation"    # → Patch (0.3.0 → 0.3.1)  
commit 3: "feat: add new reversal condition"   # → Minor (0.3.0 → 0.4.0)
commit 4: "chore: update dependencies"         # → No release
```

**Result**: Semantic-release will bump the **minor** version (0.3.0 → 0.4.0) because `feat` is the highest release type among all commits.

### Release Type Hierarchy

The hierarchy is: **Breaking Change > Minor > Patch > No Release**

```
BREAKING CHANGE (feat!) → Major release (1.0.0 → 2.0.0)
feat                   → Minor release (1.0.0 → 1.1.0)  
fix, perf             → Patch release (1.0.0 → 1.0.1)
docs, chore, style    → No release
```

## Real-World Workflow Example

Here's how the workflow would look:

### 1. **Feature Branch Development**
```bash
# On feature branch
git commit -m "chore: setup new task structure"
git commit -m "feat: implement new cognitive assessment"  
git commit -m "fix: correct timing calculation"
git commit -m "docs: add task documentation"
```

### 2. **Create Pull Request**
- PR title: "Add new cognitive assessment task"
- Contains 4 commits with different types

### 3. **Merge to Main**
When the PR merges to main, semantic-release:
- Analyzes all 4 commits since last release
- Finds: `chore` (no release), `feat` (minor), `fix` (patch), `docs` (no release)
- **Determines: Minor release** because `feat` is the highest impact
- Bumps version: `0.3.0` → `0.4.0`
- Updates `experiment.html` with `version: "0.4.0"`

## Different Scenarios

### Scenario A: Only Fixes
```bash
fix: correct response timing
fix: update scoring algorithm  
docs: update comments
```
**Result**: Patch release (0.3.0 → 0.3.1)

### Scenario B: Breaking Change Present
```bash
feat: add new task type
fix: correct calculation
feat!: change data structure
```
**Result**: Major release (0.3.0 → 1.0.0) - because of `feat!`

### Scenario C: No Release-Worthy Changes
```bash
docs: update README
chore: refactor code structure
style: fix formatting
```
**Result**: No release - version stays 0.3.0

## Commit Message Best Practices for Your Team

To make this work smoothly:

### **Individual Commits Can Be Casual**
```bash
# During development, commits can be informal
git commit -m "wip: working on new task"
git commit -m "fix bug in scoring"
git commit -m "add more test cases"
```

### **Important: PR Merge Commit**
When you merge the PR, either:

**Option 1: Squash and Merge** (Recommended)
- Use GitHub's "Squash and merge" 
- Write one semantic commit message:
  ```
  feat: add new cognitive assessment task
  
  - Implemented reversal learning condition
  - Added scoring algorithm
  - Updated documentation
  ```

**Option 2: Merge Commit**
- The merge commit message should be semantic:
  ```
  feat: merge cognitive assessment feature (#123)
  ```

## Summary

- **Multiple commits = Highest impact wins**
- **Order doesn't matter** - semantic-release looks at all commits
- **Team-friendly** - individual commits can be informal, just make the PR merge semantic
- **Predictable** - you always know what version bump you'll get