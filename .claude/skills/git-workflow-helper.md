# Git Workflow Helper Skill

## Purpose
Guide developers through proper git workflows, ensure quality commits, and maintain clean git history.

## When to Use
- Creating commits
- Writing commit messages
- Creating branches
- Making pull requests
- Reviewing changes before committing
- Merging branches

## What This Skill Helps With

### 1. Commit Messages
- Follow conventional commits format
- Write clear, meaningful messages
- Include proper context and reasoning
- Reference issues when applicable

### 2. Branch Management
- Proper branch naming conventions
- Feature/fix/hotfix branch strategies
- Clean branch hygiene
- Safe merging practices

### 3. Pre-Commit Checks
- Review changed files
- Ensure no secrets are committed
- Verify tests pass
- Check for debug code

### 4. Pull Request Creation
- Write comprehensive PR descriptions
- Create testing checklists
- Link related issues
- Provide context for reviewers

## Conventional Commits Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semicolons)
- `refactor`: Code refactoring (no functional changes)
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Maintenance tasks (dependencies, config)
- `ci`: CI/CD changes
- `build`: Build system changes
- `revert`: Revert previous commit

### Examples

**Good Commit Messages:**
```
feat(auth): add password reset functionality

Implement password reset flow with email verification.
Users can now request a password reset link via email.

Closes #123
```

```
fix(api): prevent race condition in user registration

Add transaction locking to prevent duplicate user creation
when multiple requests arrive simultaneously.

Fixes #456
```

```
refactor(database): migrate from MongoDB to PostgreSQL

- Update all models to use SQL
- Add migration scripts
- Update tests
- Update documentation

Breaking Change: Requires database migration

BREAKING CHANGE: MongoDB is no longer supported
```

**Bad Commit Messages:**
```
Fixed stuff
WIP
Update file.js
asdf
trying to fix bug
```

## Branch Naming Conventions

```
<type>/<short-description>
```

### Examples
```
feature/user-authentication
fix/login-validation-error
hotfix/security-patch
refactor/database-layer
docs/api-documentation
chore/update-dependencies
```

### Branch Strategies

**Feature Branches:**
```bash
git checkout -b feature/new-dashboard
# Make changes
git add .
git commit -m "feat(dashboard): add analytics widget"
git push -u origin feature/new-dashboard
# Create PR
```

**Bug Fixes:**
```bash
git checkout -b fix/login-error
# Fix the bug
git add .
git commit -m "fix(auth): resolve login redirect issue"
git push -u origin fix/login-error
# Create PR
```

**Hotfixes (urgent production fixes):**
```bash
git checkout -b hotfix/security-vulnerability
# Fix critical issue
git add .
git commit -m "fix(security): patch XSS vulnerability"
git push -u origin hotfix/security-vulnerability
# Create PR for immediate review
```

## Pre-Commit Workflow

### 1. Review Changes
```bash
git status
git diff
```

### 2. Check for Issues
- [ ] No secrets or credentials
- [ ] No debug code (console.log, debugger, etc.)
- [ ] No commented-out code (unless intentional)
- [ ] Tests are passing
- [ ] Code is properly formatted

### 3. Stage Changes Selectively
```bash
# Stage specific files
git add src/components/Header.js
git add src/styles/header.css

# Or stage all changes
git add .

# Review what's staged
git diff --staged
```

### 4. Commit with Message
```bash
git commit -m "feat(header): add search functionality"
```

### 5. Push to Remote
```bash
git push
```

## Pull Request Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Detailed list of changes
- What was added/removed/modified
- Why these changes were necessary

## Testing Checklist
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] No console errors
- [ ] Works in all target browsers/environments

## Screenshots (if applicable)
Add screenshots for UI changes

## Related Issues
Closes #123
Fixes #456

## Additional Notes
Any additional context for reviewers
```

## Common Workflows

### Making Your First Commit
```bash
# 1. Check current status
git status

# 2. Review changes
git diff

# 3. Stage files
git add .

# 4. Commit with message
git commit -m "feat(init): initial project setup"

# 5. Push to remote
git push origin main
```

### Creating a Feature
```bash
# 1. Create and checkout branch
git checkout -b feature/user-profile

# 2. Make changes and commit regularly
git add src/profile.js
git commit -m "feat(profile): add profile component"

# 3. Continue development
git add src/profile.css
git commit -m "style(profile): add profile styling"

# 4. Push branch
git push -u origin feature/user-profile

# 5. Create pull request on GitHub
```

### Fixing a Bug
```bash
# 1. Create fix branch
git checkout -b fix/validation-error

# 2. Fix the bug
git add src/validation.js
git commit -m "fix(validation): correct email regex pattern"

# 3. Add tests
git add tests/validation.test.js
git commit -m "test(validation): add email validation tests"

# 4. Push and create PR
git push -u origin fix/validation-error
```

### Updating Your Branch
```bash
# Keep your branch up to date with main
git checkout main
git pull
git checkout feature/your-branch
git merge main

# Or use rebase for cleaner history
git checkout feature/your-branch
git rebase main
```

## Git Safety Rules

### Never Do These:
1. ❌ Force push to main/master
2. ❌ Commit directly to main (use branches)
3. ❌ Commit secrets or credentials
4. ❌ Rewrite public history (--force)
5. ❌ Commit without reviewing changes
6. ❌ Use generic commit messages

### Always Do These:
1. ✅ Review changes before committing
2. ✅ Write meaningful commit messages
3. ✅ Use branches for features/fixes
4. ✅ Keep commits focused and atomic
5. ✅ Pull before pushing
6. ✅ Test before committing

## Fixing Common Mistakes

### Forgot to Add Files
```bash
git add forgotten-file.js
git commit --amend --no-edit
```

### Wrong Commit Message
```bash
git commit --amend -m "correct message"
```

### Committed to Wrong Branch
```bash
# Save changes
git stash

# Switch to correct branch
git checkout correct-branch

# Apply changes
git stash pop
```

### Accidentally Committed Secrets
```bash
# Remove file from last commit
git rm --cached .env
git commit --amend -m "remove .env file"

# Rotate the exposed secrets immediately!
```

## Integration

Works with:
- `security-scanner` - Pre-commit security checks
- `security-first-agent` - Automated pre-commit validation
- `code-reviewer` - Code quality checks

## Commit Message Examples by Type

### Feature (feat)
```
feat(auth): implement OAuth 2.0 authentication
feat(api): add user search endpoint
feat(ui): add dark mode support
```

### Fix (fix)
```
fix(login): resolve session timeout issue
fix(api): handle null response in user endpoint
fix(ui): correct button alignment on mobile
```

### Documentation (docs)
```
docs(readme): add installation instructions
docs(api): update endpoint documentation
docs(contributing): add code review guidelines
```

### Refactor (refactor)
```
refactor(database): optimize query performance
refactor(auth): simplify authentication flow
refactor(components): extract reusable Button component
```

### Test (test)
```
test(auth): add integration tests for login flow
test(api): increase coverage for user endpoints
test(utils): add unit tests for date helpers
```

### Chore (chore)
```
chore(deps): update dependencies to latest versions
chore(config): update ESLint rules
chore(build): optimize webpack configuration
```

## Resources

- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Git Best Practices](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project)
- [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)
