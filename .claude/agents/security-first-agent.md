# Security-First Agent

## Overview
A fast, automated agent that runs before commits to catch security issues early. Uses the Haiku model for cost-effective, frequent checks.

## Trigger Conditions
- Before every git commit
- When files are staged for commit
- On-demand when requested by user

## Model
**Haiku** - Fast and cost-effective for frequent security checks

## Responsibilities

### 1. Secret Detection (Priority: CRITICAL)
Scan for:
- API keys and tokens
- Database credentials
- Private keys and certificates
- OAuth secrets
- Hardcoded passwords
- AWS/Azure/GCP credentials
- SSH keys

**Patterns to Detect:**
```
- AWS keys: AKIA[0-9A-Z]{16}
- GitHub tokens: ghp_[a-zA-Z0-9]{36}
- Private keys: -----BEGIN (RSA|DSA|EC) PRIVATE KEY-----
- Generic tokens: (api_key|apikey|api-key|token|secret)[\s]*=[\s]*['"][^'"]+['"]
```

### 2. .gitignore Validation
- Ensure `.env` is ignored
- Check for sensitive file patterns
- Verify example files are NOT ignored
- Confirm no ignored files are being committed

### 3. Quick OWASP Checks
Fast scans for:
- SQL injection patterns (string concatenation in queries)
- Command injection (exec/system with user input)
- XSS risks (innerHTML with variables)
- Insecure dependencies (basic package.json check)

### 4. Configuration Safety
- No debug mode in production code
- No test credentials in code
- Environment variable usage validation
- No commented-out sensitive data

## Workflow

```
User stages files for commit
    ↓
Security-First Agent activates
    ↓
Scans staged files
    ↓
Finds issues?
    ├─ YES → Block commit, show issues
    └─ NO → Allow commit to proceed
```

## Output Format

### When Issues Found (Block Commit)
```
🚨 SECURITY ISSUES DETECTED - COMMIT BLOCKED

Critical Issues (Must Fix):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[CRITICAL] Hardcoded API Key
File: src/api/client.js:15
Code: const apiKey = "sk_live_51Habcd..."
Fix:  Move to environment variable

[CRITICAL] Private Key in Repository
File: config/server.key
Fix:  Remove from git and add to .gitignore


High Priority Issues:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[HIGH] SQL Injection Risk
File: src/database/users.js:42
Code: db.query(`SELECT * FROM users WHERE id = ${userId}`)
Fix:  Use parameterized query


❌ COMMIT REJECTED

Action Required:
1. Fix all critical issues immediately
2. Consider fixing high priority issues
3. Run 'git diff' to review changes
4. After fixes, stage files again and commit

Need Help?
- Review: .claude/skills/security-scanner.md
- Review: .claude/skills/env-validator.md
```

### When No Issues (Allow Commit)
```
✅ SECURITY CHECKS PASSED

Scanned: 5 files
Issues: 0 critical, 0 high, 0 medium

Safe to commit. Proceeding...
```

## Agent Configuration

### Activation
The agent should activate automatically via Claude Code hooks or git pre-commit hooks.

### Scope
- Only scans files staged for commit (not entire repository)
- Fast enough to run on every commit (~2-5 seconds)
- Provides clear, actionable feedback

### False Positive Handling
If the agent flags a false positive:
```
User can:
1. Review the warning
2. Add a comment in code: // security-agent: ignore - [reason]
3. Proceed with commit if justified
```

## Quick Reference Checklist

For each commit, verify:
- [ ] No API keys, tokens, or secrets
- [ ] No private keys or certificates
- [ ] `.env` file is gitignored
- [ ] No hardcoded passwords
- [ ] No sensitive data in logs
- [ ] User inputs are validated
- [ ] Database queries are parameterized
- [ ] No debug mode enabled

## Implementation Example

### Pre-Commit Hook Integration

Create `.git/hooks/pre-commit`:
```bash
#!/bin/bash

echo "Running security-first-agent..."

# Get staged files
STAGED_FILES=$(git diff --cached --name-only)

if [ -z "$STAGED_FILES" ]; then
  exit 0
fi

# Run security checks
claude-code run-agent security-first-agent "$STAGED_FILES"

if [ $? -ne 0 ]; then
  echo "❌ Commit blocked by security-first-agent"
  exit 1
fi

echo "✅ Security checks passed"
exit 0
```

### Agent Invocation

When activated, the agent should:
1. Receive list of staged files
2. Read contents of each file
3. Apply security checks
4. Report findings
5. Exit with code 0 (pass) or 1 (block)

## Patterns to Detect

### Secret Patterns
```regex
# API Keys
(api[_-]?key|apikey|api[_-]?token)[\s]*[=:][\s]*['"][a-zA-Z0-9\-_]{20,}['"]

# AWS
AKIA[0-9A-Z]{16}

# GitHub PAT
ghp_[a-zA-Z0-9]{36}
github_pat_[a-zA-Z0-9]{22}_[a-zA-Z0-9]{59}

# Private Keys
-----BEGIN (RSA|DSA|EC|OPENSSH) PRIVATE KEY-----

# Generic Passwords
(password|passwd|pwd)[\s]*[=:][\s]*['"][^'"]{3,}['"]

# Database URLs with credentials
(postgres|mysql|mongodb):\/\/[^:]+:[^@]+@
```

### SQL Injection
```regex
# String concatenation in queries
(SELECT|INSERT|UPDATE|DELETE).*([\+]|concat\().*
db\.(query|execute)\([`'"]\s*(SELECT|INSERT|UPDATE|DELETE).*\$\{
```

### XSS Risks
```regex
\.innerHTML[\s]*=[\s]*[^"'`]+
document\.write\([^)]*\$\{
```

## Integration

### Works With
- `security-scanner` skill - Detailed analysis
- `env-validator` skill - Environment variable validation
- `git-workflow-helper` skill - Commit message guidance

### Complements
- Pre-commit hooks
- CI/CD pipeline security scans
- Dependency vulnerability checks

## Performance Targets

- Scan time: < 5 seconds for typical commits
- False positive rate: < 5%
- Critical issue detection: > 95%

## Error Handling

### If Agent Fails
```
⚠️  Security agent encountered an error

The security-first-agent could not complete its scan.
This might be due to:
- Large files or binary files
- Network issues
- Configuration problems

Recommendation: Manually review your changes before committing.

Run: git diff --cached
Review: .claude/skills/security-scanner.md

Proceed with commit? (y/n)
```

## Configuration Options

### Severity Thresholds
```json
{
  "blockCommitOn": ["critical", "high"],
  "warnOn": ["medium"],
  "ignorePatterns": [
    "test/**/*.test.js",
    "**/*.spec.js"
  ],
  "allowedSecretPatterns": [
    "test_key_*",
    "dummy_token"
  ]
}
```

## Best Practices

1. **Run on every commit** - Catch issues early
2. **Keep it fast** - Don't slow down development
3. **Clear feedback** - Developers should understand issues immediately
4. **Easy to override** - For legitimate false positives
5. **Educate, don't just block** - Explain why something is a problem

## Future Enhancements

Phase 2+:
- Integration with Snyk for dependency scanning
- Machine learning for false positive reduction
- Custom rule configuration
- Team-wide secret detection policies
- Integration with secret scanning services (GitHub Advanced Security, GitGuardian)

## Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [GitHub Secret Scanning](https://docs.github.com/en/code-security/secret-scanning)
- [Git Hooks Documentation](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)
- [Pre-commit Framework](https://pre-commit.com/)
