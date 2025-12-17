# Environment Variable Validator Skill

## Purpose
Validate environment variables, ensure proper usage, and prevent secrets from being committed to version control.

## When to Use
- Before committing code
- When adding new environment variables
- Setting up new projects
- During deployment preparation
- When reviewing configuration files

## What This Skill Checks

### 1. .env File Security
- `.env` is in `.gitignore`
- `.env.example` exists with placeholder values
- No actual secrets in `.env.example`
- Required variables are documented

### 2. Environment Variable Usage
- All sensitive data uses env vars (no hardcoded values)
- Proper naming conventions (UPPERCASE_WITH_UNDERSCORES)
- Required variables have defaults or validation
- Documentation exists for each variable

### 3. Configuration Files
- Config files don't contain secrets
- Example configs use placeholder values
- Sensitive configs are gitignored
- Setup documentation is clear

### 4. Common Mistakes
- Exposing secrets in frontend code
- Committing `.env` files
- Missing required environment variables
- Inadequate documentation

## Environment Variable Categories

### Critical (Must be in .env)
- Database credentials
- API keys and tokens
- Encryption keys
- OAuth secrets
- Private certificates

### Sensitive (Should be in .env)
- Service URLs with embedded credentials
- Third-party API endpoints
- Email service credentials
- Payment gateway keys

### Configuration (Can be in .env)
- Feature flags
- Port numbers
- Service endpoints (public)
- Timeout values

### Public (Don't need .env)
- Public URLs
- Default UI settings
- Non-sensitive feature toggles

## Validation Checklist

- [ ] `.env` is in `.gitignore`
- [ ] `.env.example` exists
- [ ] All secrets use environment variables
- [ ] No environment variables in git history
- [ ] Documentation explains each variable
- [ ] Required variables are validated on startup
- [ ] Frontend doesn't expose backend secrets
- [ ] CI/CD environment is configured
- [ ] Local development setup is documented
- [ ] Production variables are different from dev

## Output Format

```
Environment Variable Validation Report
======================================

✓ .env File Security
  [PASS] .env is in .gitignore
  [PASS] .env.example exists
  [PASS] .env.example has no real secrets

✗ Environment Variable Usage
  [FAIL] Hardcoded API key found in src/api.js:15
    Code: const apiKey = "sk_test_12345"
    Fix: Use process.env.API_KEY

  [WARN] Missing .env.example entry for STRIPE_WEBHOOK_SECRET
    Fix: Add STRIPE_WEBHOOK_SECRET=your_webhook_secret_here

✓ Configuration Files
  [PASS] config.json uses environment variables
  [PASS] No secrets in configuration

✗ Documentation
  [WARN] DATABASE_URL not documented in README or SETUP.md
    Fix: Add setup instructions for DATABASE_URL

Summary:
- Critical Issues: 1 (hardcoded secret)
- Warnings: 2 (missing documentation)
- Passed Checks: 5

Action Required:
1. Remove hardcoded API key from src/api.js
2. Add missing variables to .env.example
3. Document environment setup in SETUP.md
```

## Best Practices

### 1. Naming Conventions
```bash
# Good
DATABASE_URL=postgres://...
API_KEY=sk_live_...
SMTP_PASSWORD=...

# Bad
db_url=postgres://...
apiKey=sk_live_...
password=...
```

### 2. .env.example Template
```bash
# Database Configuration
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# API Keys (Get from https://example.com/api-keys)
API_KEY=your_api_key_here
API_SECRET=your_api_secret_here

# Email Configuration
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your_email@example.com
SMTP_PASSWORD=your_password_here

# Optional: Feature Flags
FEATURE_NEW_UI=false
DEBUG_MODE=false
```

### 3. Environment Variable Loading
```javascript
// Good - Validates required variables
function loadEnv() {
  const required = ['DATABASE_URL', 'API_KEY', 'API_SECRET'];
  const missing = required.filter(key => !process.env[key]);

  if (missing.length > 0) {
    throw new Error(`Missing required environment variables: ${missing.join(', ')}`);
  }
}

// Bad - No validation
const apiKey = process.env.API_KEY || 'default_key';
```

### 4. Frontend Environment Variables
```javascript
// Good - Explicitly prefix public variables
NEXT_PUBLIC_API_URL=https://api.example.com
VITE_API_URL=https://api.example.com

// Bad - Exposing backend secrets to frontend
API_SECRET=sk_live_... // Never do this!
```

## Common Vulnerabilities

### 1. Committed .env Files
**Risk**: Exposes all secrets to anyone with repo access
**Fix**:
```bash
# Remove from git history
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch .env' \
  --prune-empty --tag-name-filter cat -- --all

# Rotate all exposed secrets immediately
```

### 2. Secrets in Frontend Code
**Risk**: Secrets visible in browser dev tools
**Fix**: Only use prefixed public variables in frontend

### 3. Default Credentials
**Risk**: Using example values in production
**Fix**: Validate that production env vars differ from examples

### 4. Missing Validation
**Risk**: App runs with missing critical config
**Fix**: Validate required variables on startup

## Integration

Works with:
- `security-scanner` - Detects hardcoded secrets
- `security-first-agent` - Pre-commit validation
- `git-workflow-helper` - Ensures proper commits

## Setup Documentation Template

Include this in your SETUP.md:

```markdown
## Environment Variables

### Required Variables

| Variable | Description | Example | Where to Get |
|----------|-------------|---------|--------------|
| DATABASE_URL | PostgreSQL connection | postgres://user:pass@host:5432/db | Your database provider |
| API_KEY | Service API key | sk_live_... | https://service.com/keys |
| SMTP_PASSWORD | Email password | ... | Your email provider |

### Optional Variables

| Variable | Description | Default |
|----------|-------------|---------|
| PORT | Server port | 3000 |
| DEBUG_MODE | Enable debug | false |

### Setup Steps

1. Copy `.env.example` to `.env`
2. Fill in required variables
3. Never commit `.env` to git
4. Rotate secrets if accidentally exposed
```

## Resources

- [The Twelve-Factor App - Config](https://12factor.net/config)
- [OWASP - Configuration Management](https://cheatsheetseries.owasp.org/cheatsheets/Configuration_Management_Cheat_Sheet.html)
- [dotenv Documentation](https://github.com/motdotla/dotenv)
