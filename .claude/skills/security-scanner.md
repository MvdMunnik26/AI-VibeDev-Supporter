# Security Scanner Skill

## Purpose
Scan code for common security vulnerabilities following OWASP Top 10 guidelines.

## When to Use
- Before committing code
- During code reviews
- When modifying authentication/authorization logic
- When handling user input or database queries
- When working with sensitive data

## What This Skill Checks

### 1. Secrets and Credentials
- API keys, tokens, passwords in code
- Hardcoded credentials
- Exposed connection strings
- Private keys or certificates

### 2. Injection Vulnerabilities
- SQL injection risks (unparameterized queries)
- Command injection (shell execution with user input)
- Code injection (eval, exec with user data)
- XSS vulnerabilities (unescaped output)

### 3. Authentication & Authorization
- Weak password requirements
- Missing authentication checks
- Insecure session management
- Missing authorization validation

### 4. Data Exposure
- Sensitive data in logs
- Unencrypted sensitive data storage
- Information leakage in error messages
- Missing data validation

### 5. Configuration Issues
- Debug mode enabled
- Insecure default settings
- Missing security headers
- Exposed admin interfaces

## How to Use

When invoked, this skill will:
1. Scan the specified files or directories
2. Identify potential security issues
3. Categorize by severity (Critical, High, Medium, Low)
4. Provide specific remediation recommendations
5. Reference relevant OWASP guidelines

## Example Usage

```
User: "Scan this file for security issues"
Assistant: Uses security-scanner skill to analyze the code
```

## Scan Checklist

For each file, check:
- [ ] No hardcoded secrets or credentials
- [ ] All user inputs are validated and sanitized
- [ ] Database queries use parameterized statements
- [ ] Authentication is properly implemented
- [ ] Authorization checks are in place
- [ ] Sensitive data is encrypted
- [ ] Error messages don't leak information
- [ ] Security headers are set
- [ ] Dependencies have no known vulnerabilities
- [ ] Logging doesn't contain sensitive data

## Severity Levels

**Critical**: Immediate security risk (exposed credentials, SQL injection)
**High**: Significant vulnerability (missing auth, XSS)
**Medium**: Potential risk (weak validation, info leakage)
**Low**: Best practice improvement (missing headers, code quality)

## Output Format

```
Security Scan Results
=====================

File: path/to/file.js

[CRITICAL] Hardcoded API Key (Line 15)
  Issue: API key found in code
  Code: const apiKey = "sk_live_12345..."
  Fix: Move to environment variable
  Reference: OWASP A02:2021 - Cryptographic Failures

[HIGH] SQL Injection Risk (Line 42)
  Issue: Unparameterized SQL query with user input
  Code: db.query(`SELECT * FROM users WHERE id = ${userId}`)
  Fix: Use parameterized queries: db.query('SELECT * FROM users WHERE id = ?', [userId])
  Reference: OWASP A03:2021 - Injection

Summary:
- Critical: 1
- High: 1
- Medium: 0
- Low: 0

Recommendation: Fix critical and high severity issues before committing.
```

## Best Practices

1. **Always scan before committing**
2. **Fix critical issues immediately**
3. **Document why high/medium issues might be false positives**
4. **Keep dependencies updated**
5. **Use .gitignore properly to exclude sensitive files**

## Integration

This skill works with:
- `env-validator` - Validates environment variable usage
- `security-first-agent` - Automated pre-commit scanning
- `dependency-auditor` - Checks for vulnerable packages

## Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [CWE Top 25](https://cwe.mitre.org/top25/)
