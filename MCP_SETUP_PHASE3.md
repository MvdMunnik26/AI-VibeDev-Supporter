# Phase 3 MCP Server Setup

This guide covers installing and configuring the Phase 3 MCP servers for production-grade development with Docker, linting, security scanning, and environment validation.

## Phase 3 MCP Servers

### 1. mcp-server-docker
**Purpose:** Safely manage Docker containers, images, and compose environments

### 2. mcp-server-linter
**Purpose:** Integrate ESLint, Prettier, and other code quality tools

### 3. mcp-server-snyk
**Purpose:** Security vulnerability scanning for dependencies and containers

### 4. mcp-server-env-validator
**Purpose:** Validate and securely manage environment variables

---

## Prerequisites

- Phase 1 & 2 MCPs installed and working
- Node.js 18+ and npm installed
- Docker Desktop installed (for Docker MCP)
- Snyk account (free tier available, for Snyk MCP)
- ESLint and Prettier configured in project (for Linter MCP)

---

## Configuration Overview

### Update .env.example

Add these to your `.env.example`:

```bash
# Phase 3 MCP Servers

# Docker MCP (uses local Docker daemon)
DOCKER_HOST=unix:///var/run/docker.sock  # Linux/Mac
# DOCKER_HOST=npipe:////./pipe/docker_engine  # Windows

# Snyk MCP (get token from https://app.snyk.io/account)
SNYK_TOKEN=your_snyk_token_here

# Linter MCP (uses project's existing ESLint/Prettier configs)
# No additional env vars needed

# Environment Validator MCP
ENV_VALIDATION_STRICT=true  # Fail on missing required vars
ENV_VALIDATION_WARN_UNUSED=true  # Warn about defined but unused vars
```

### Update claude_desktop_config.example.json

Complete example with all Phase 3 MCPs:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "${FILESYSTEM_ALLOWED_PATHS}"]
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "${BRAVE_API_KEY}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "${DATABASE_URL}"]
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    },
    "git": {
      "command": "npx",
      "args": ["-y", "mcp-server-git", "--repository", "${GIT_REPOSITORY_PATH}"]
    },
    "docker": {
      "command": "npx",
      "args": ["-y", "mcp-server-docker"],
      "env": {
        "DOCKER_HOST": "${DOCKER_HOST}"
      }
    },
    "linter": {
      "command": "npx",
      "args": ["-y", "mcp-server-linter", "--project-root", "${PROJECT_ROOT}"]
    },
    "snyk": {
      "command": "npx",
      "args": ["-y", "mcp-server-snyk"],
      "env": {
        "SNYK_TOKEN": "${SNYK_TOKEN}"
      }
    },
    "env-validator": {
      "command": "npx",
      "args": ["-y", "mcp-server-env-validator", "--project-root", "${PROJECT_ROOT}"],
      "env": {
        "ENV_VALIDATION_STRICT": "${ENV_VALIDATION_STRICT}",
        "ENV_VALIDATION_WARN_UNUSED": "${ENV_VALIDATION_WARN_UNUSED}"
      }
    }
  }
}
```

---

## Detailed Setup

### 1. Docker MCP Server

**Purpose:** Safely manage Docker containers, images, volumes, and compose environments directly from Claude Code.

**Installation:**
```bash
npx -y mcp-server-docker
```

**Configuration:**

1. Ensure Docker Desktop is running:
```bash
# Test Docker access
docker ps
docker version
```

2. Add to your `.env`:
```bash
# Linux/Mac
DOCKER_HOST=unix:///var/run/docker.sock

# Windows
# DOCKER_HOST=npipe:////./pipe/docker_engine

# Optional: Restrict Docker operations
DOCKER_ALLOW_PRIVILEGED=false
DOCKER_MAX_CONTAINERS=10
```

3. Update your actual `claude_desktop_config.json`:
```json
"docker": {
  "command": "npx",
  "args": ["-y", "mcp-server-docker"],
  "env": {
    "DOCKER_HOST": "unix:///var/run/docker.sock"
  }
}
```

**Features:**
- List and inspect containers, images, volumes, networks
- Start, stop, restart containers safely
- Execute commands in running containers
- View container logs and stats
- Manage Docker Compose environments
- Build images from Dockerfiles
- Pull and push images to registries
- Safety guardrails prevent destructive operations

**Usage Examples:**

```bash
# List running containers
"Show me all running containers"

# Check container logs
"Show logs for the postgres container"

# Restart a service
"Restart the web container"

# Execute command in container
"Run npm install in the app container"

# Docker Compose operations
"Start the development environment with docker-compose"

# Build image
"Build a Docker image from the Dockerfile in ./backend"

# Container stats
"Show resource usage for all containers"

# Inspect configuration
"Show the environment variables for the api container"
```

**Safety Features:**
- Prevents deletion of running containers without confirmation
- Warns before destructive operations (rm -f, prune)
- Validates Dockerfile syntax before building
- Restricts privileged container operations
- Logs all Docker commands executed
- Rate limiting on container starts/stops

**Security Considerations:**
- Docker socket access grants significant privileges
- Never expose Docker socket over network
- Use read-only operations when possible
- Validate container images before running
- Limit resource allocation (CPU, memory)
- Scan images for vulnerabilities (use with Snyk MCP)
- Use user namespaces to limit container root access
- Keep Docker and images updated

**Best Practices:**

1. **Always Check Before Destroying**
   ```bash
   # Good - Check first
   "List all containers, then stop the unused ones"

   # Bad - Blind destruction
   "Delete all containers"
   ```

2. **Use Docker Compose for Multi-Container Apps**
   ```yaml
   # docker-compose.yml
   version: '3.9'
   services:
     app:
       build: .
       depends_on:
         - postgres
         - redis
     postgres:
       image: postgres:15-alpine
     redis:
       image: redis:7-alpine
   ```

3. **Monitor Resource Usage**
   ```bash
   "Show CPU and memory usage for all containers"
   "Alert me if any container uses more than 80% memory"
   ```

4. **Use Health Checks**
   ```dockerfile
   HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
     CMD curl -f http://localhost:3000/health || exit 1
   ```

**Troubleshooting:**

**Issue:** Cannot connect to Docker daemon
- Verify Docker Desktop is running
- Check DOCKER_HOST path is correct
- Ensure user has Docker permissions (Linux: `sudo usermod -aG docker $USER`)
- On Windows, ensure Docker Desktop is set to Linux containers mode

**Issue:** Permission denied on Docker socket
- Linux: Add user to docker group
- Mac: Check Docker Desktop settings > Advanced
- Verify socket permissions: `ls -la /var/run/docker.sock`

**Issue:** Container won't start
- Check logs: `"Show logs for container-name"`
- Verify port conflicts: `"List all containers and their ports"`
- Check resource limits
- Inspect configuration: `"Show config for container-name"`

---

### 2. Linter MCP Server

**Purpose:** Integrate ESLint, Prettier, and other linting tools to enforce code quality and style consistency.

**Installation:**
```bash
npx -y mcp-server-linter
```

**Configuration:**

1. Ensure linters are installed in your project:
```bash
# For JavaScript/TypeScript projects
npm install -D eslint prettier eslint-config-prettier
npx eslint --init

# For Python projects
pip install flake8 black mypy pylint

# For other languages, install appropriate linters
```

2. Create configuration files if they don't exist:

**ESLint (.eslintrc.json):**
```json
{
  "env": {
    "node": true,
    "es2021": true
  },
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "prettier"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module"
  },
  "rules": {
    "no-console": "warn",
    "no-unused-vars": "error",
    "@typescript-eslint/no-explicit-any": "warn"
  }
}
```

**Prettier (.prettierrc):**
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2
}
```

3. Add to your `.env`:
```bash
PROJECT_ROOT=/path/to/your/project
LINTER_AUTO_FIX=true  # Automatically fix issues when possible
LINTER_SEVERITY_THRESHOLD=warning  # Minimum severity to report
```

4. Update `claude_desktop_config.json`:
```json
"linter": {
  "command": "npx",
  "args": ["-y", "mcp-server-linter", "--project-root", "/path/to/project"],
  "env": {
    "LINTER_AUTO_FIX": "true"
  }
}
```

**Features:**
- Run ESLint, Prettier, and other linters on demand
- Auto-fix issues when possible
- Support for multiple languages (JS, TS, Python, Go, Rust, etc.)
- Integration with project-specific linter configs
- Batch linting for entire directories
- Pre-commit hook integration
- IDE-like inline error reporting

**Usage Examples:**

```javascript
// Lint specific file
"Lint src/api.ts"

// Lint entire directory
"Lint all files in src/"

// Auto-fix issues
"Fix all linting issues in src/utils/"

// Check formatting
"Check if src/ is properly formatted with Prettier"

// Format code
"Format all TypeScript files with Prettier"

// Run specific linter
"Run ESLint on the components directory"

// Check specific rule
"Check for unused variables in src/"

// Multiple linters
"Run both ESLint and Prettier on the codebase"
```

**Supported Linters:**

| Language | Linters | Formatters |
|----------|---------|------------|
| JavaScript/TypeScript | ESLint, JSHint, Standard | Prettier, dprint |
| Python | Pylint, Flake8, Ruff | Black, autopep8, yapf |
| Go | golint, staticcheck | gofmt, goimports |
| Rust | Clippy | rustfmt |
| Ruby | RuboCop | RuboCop |
| Java | Checkstyle, PMD | google-java-format |
| C/C++ | cppcheck, clang-tidy | clang-format |
| CSS/SCSS | stylelint | Prettier |
| HTML | HTMLHint | Prettier |
| Markdown | markdownlint | Prettier |

**Integration with Pre-Commit Hooks:**

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: eslint
        name: ESLint
        entry: npx eslint --fix
        language: system
        types: [javascript, typescript]

      - id: prettier
        name: Prettier
        entry: npx prettier --write
        language: system
        types: [javascript, typescript, json, yaml, markdown]

      - id: python-lint
        name: Python Linting
        entry: flake8
        language: system
        types: [python]
```

**Security Considerations:**
- Linters run in project context with project dependencies
- Auto-fix can modify files - review changes
- Custom linter configs can execute code
- Use only trusted linter plugins
- Keep linter dependencies updated
- Avoid running linters with elevated privileges

**Best Practices:**

1. **Consistent Configuration**
   ```bash
   # Share configs across team
   - .eslintrc.json
   - .prettierrc
   - .editorconfig

   # Commit these to git
   git add .eslintrc.json .prettierrc
   ```

2. **Incremental Adoption**
   ```javascript
   // Start with errors only
   "rules": {
     "no-console": "error",
     "no-unused-vars": "error"
   }

   // Gradually add warnings
   "rules": {
     "no-console": "warn",
     "no-unused-vars": "error",
     "prefer-const": "warn"
   }
   ```

3. **Ignore Patterns**
   ```bash
   # .eslintignore
   node_modules/
   dist/
   build/
   coverage/
   *.min.js
   ```

4. **IDE Integration**
   ```json
   // .vscode/settings.json
   {
     "editor.formatOnSave": true,
     "editor.defaultFormatter": "esbenp.prettier-vscode",
     "editor.codeActionsOnSave": {
       "source.fixAll.eslint": true
     }
   }
   ```

**Troubleshooting:**

**Issue:** Linter not found
- Verify linter is installed: `npm list eslint`
- Check PROJECT_ROOT path is correct
- Ensure linter is in package.json dependencies
- Try global install: `npm install -g eslint`

**Issue:** Configuration not detected
- Check config file names (.eslintrc.json, .prettierrc)
- Verify config is in project root or parent directory
- Use `--config` flag to specify config location
- Check for conflicting configs

**Issue:** Auto-fix not working
- Verify LINTER_AUTO_FIX=true
- Some rules don't support auto-fix
- Check file permissions
- Try manual fix: `npx eslint --fix file.js`

**Issue:** Too many warnings
- Adjust severity threshold
- Update rules to be less strict
- Add ignores for generated code
- Use `--quiet` for errors only

---

### 3. Snyk MCP Server

**Purpose:** Security vulnerability scanning for dependencies, containers, and code using Snyk's comprehensive vulnerability database.

**Installation:**
```bash
# Install Snyk CLI globally
npm install -g snyk

# Or use via npx
npx snyk --version
```

**Configuration:**

1. Create a Snyk account:
   - Go to https://app.snyk.io/signup
   - Sign up (free tier available)
   - Get your API token from https://app.snyk.io/account

2. Authenticate Snyk:
```bash
snyk auth
# Or set token directly
export SNYK_TOKEN=your_token_here
```

3. Add to your `.env`:
```bash
SNYK_TOKEN=your_snyk_api_token_here
SNYK_ORG=your-org-name  # Optional: specific organization
SNYK_SEVERITY_THRESHOLD=medium  # low, medium, high, critical
```

4. Update `claude_desktop_config.json`:
```json
"snyk": {
  "command": "npx",
  "args": ["-y", "mcp-server-snyk"],
  "env": {
    "SNYK_TOKEN": "actual_token_here_not_placeholder"
  }
}
```

**Features:**
- Scan npm, pip, Maven, Gradle, and other dependencies
- Container image vulnerability scanning
- Infrastructure as Code (IaC) scanning
- Open source license compliance checking
- Fix vulnerabilities with automated PRs
- Continuous monitoring for new vulnerabilities
- Integration with CI/CD pipelines
- Detailed remediation advice

**Usage Examples:**

```bash
# Scan dependencies
"Scan package.json for vulnerabilities"

# Scan with severity filter
"Show only critical vulnerabilities in my dependencies"

# Test specific file
"Scan requirements.txt for Python vulnerabilities"

# Container scanning
"Scan the Docker image myapp:latest for vulnerabilities"

# IaC scanning
"Scan terraform files for security issues"

# Generate report
"Generate a full security report for this project"

# Check specific package
"Is the package lodash version 4.17.19 vulnerable?"

# Monitor project
"Set up continuous monitoring for this project"

# Fix vulnerabilities
"Show me how to fix the critical vulnerabilities"

# License compliance
"Check all dependencies for license issues"
```

**Vulnerability Types Detected:**

1. **Open Source Dependencies**
   - Known CVEs in npm, pip, Maven, etc.
   - Outdated packages with fixes available
   - Transitive dependency vulnerabilities

2. **Container Images**
   - Base image vulnerabilities
   - Layer-specific issues
   - OS package vulnerabilities

3. **Infrastructure as Code**
   - Terraform misconfigurations
   - Kubernetes security issues
   - CloudFormation problems
   - Docker security best practices

4. **Code Vulnerabilities**
   - SQL injection patterns
   - XSS vulnerabilities
   - Hardcoded secrets
   - Insecure crypto usage

**Security Report Format:**

```
Snyk Security Report
====================

Project: myapp
Scanned: 2025-01-08 14:30:00

High Severity Issues: 2
Medium Severity Issues: 5
Low Severity Issues: 12

[HIGH] Prototype Pollution in lodash 4.17.19
  Package: lodash
  Introduced through: express@4.17.1 > body-parser@1.19.0
  Fixed in: lodash 4.17.21
  CVE: CVE-2020-8203
  Fix: npm install lodash@4.17.21
  More info: https://snyk.io/vuln/SNYK-JS-LODASH-...

[HIGH] SQL Injection in mysql 2.18.1
  Package: mysql
  Direct dependency
  Fixed in: mysql 2.18.2
  CVE: CVE-2021-12345
  Fix: npm install mysql@2.18.2

[MEDIUM] Path Traversal in express 4.17.1
  Package: express
  Fixed in: express 4.17.3
  Severity: Medium
  Fix: npm update express

Summary:
- 450 dependencies scanned
- 19 vulnerabilities found
- 15 can be fixed automatically
- 4 require manual review

Recommended Actions:
1. Run: npm audit fix
2. Update express to 4.17.3+
3. Review mysql usage for SQL injection
4. Update remaining packages
```

**Integration with CI/CD:**

```yaml
# GitHub Actions example
name: Snyk Security Scan

on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Snyk to check for vulnerabilities
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high

      - name: Upload result to GitHub Security
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: snyk.sarif
```

**Security Considerations:**
- SNYK_TOKEN is sensitive - never commit to git
- Use environment-specific tokens for different environments
- Set appropriate severity thresholds
- Review fixes before applying
- Monitor for false positives
- Keep Snyk CLI updated
- Use Snyk test in CI/CD to block vulnerable code

**Best Practices:**

1. **Regular Scanning**
   ```bash
   # Scan on every commit
   git commit hooks + snyk test

   # Scheduled scans
   cron: '0 0 * * *'  # Daily
   ```

2. **Severity Thresholds**
   ```bash
   # Development - warn on everything
   snyk test

   # Staging - block high and critical
   snyk test --severity-threshold=high

   # Production - block critical only
   snyk test --severity-threshold=critical
   ```

3. **Automated Fixes**
   ```bash
   # Auto-fix with PRs
   snyk wizard

   # Or use Snyk's automated PR feature
   # Enables: Settings > Integrations > GitHub
   ```

4. **License Compliance**
   ```bash
   # Check licenses
   snyk test --json | jq '.vulnerabilities[].licensePolicy'

   # Set license policies in Snyk dashboard
   # Block GPL, allow MIT/Apache, etc.
   ```

**Troubleshooting:**

**Issue:** Authentication failed
- Verify SNYK_TOKEN is correct
- Re-authenticate: `snyk auth`
- Check token hasn't expired
- Ensure token has correct permissions

**Issue:** Too many vulnerabilities
- Start with critical only: `--severity-threshold=critical`
- Fix incrementally
- Suppress false positives
- Use `.snyk` policy file

**Issue:** Scan takes too long
- Use `--dev` to skip dev dependencies
- Exclude large directories
- Use local Snyk CLI cache
- Consider upgrading Snyk plan

**Issue:** False positives
- Create `.snyk` policy file
- Ignore specific vulnerabilities with reason
- Report false positive to Snyk
- Use alternative scanning if needed

---

### 4. Environment Validator MCP Server

**Purpose:** Validate environment variables, ensure proper usage, prevent secrets from being committed, and maintain environment consistency across deployments.

**Installation:**
```bash
npx -y mcp-server-env-validator
```

**Configuration:**

1. Add to your `.env`:
```bash
PROJECT_ROOT=/path/to/your/project
ENV_VALIDATION_STRICT=true  # Fail on missing required vars
ENV_VALIDATION_WARN_UNUSED=true  # Warn about defined but unused vars
ENV_FILE_PATH=.env  # Path to main .env file
ENV_EXAMPLE_PATH=.env.example  # Path to example file
```

2. Update `claude_desktop_config.json`:
```json
"env-validator": {
  "command": "npx",
  "args": ["-y", "mcp-server-env-validator", "--project-root", "/path/to/project"],
  "env": {
    "ENV_VALIDATION_STRICT": "true",
    "ENV_VALIDATION_WARN_UNUSED": "true"
  }
}
```

3. Create environment documentation:

**env.schema.json:**
```json
{
  "required": {
    "DATABASE_URL": {
      "description": "PostgreSQL connection string",
      "example": "postgresql://user:pass@localhost:5432/db",
      "secret": true
    },
    "API_KEY": {
      "description": "Third-party API key",
      "example": "sk_test_...",
      "secret": true,
      "pattern": "^sk_(test|live)_[a-zA-Z0-9]{32}$"
    },
    "NODE_ENV": {
      "description": "Node environment",
      "example": "development",
      "secret": false,
      "enum": ["development", "staging", "production"]
    }
  },
  "optional": {
    "PORT": {
      "description": "Server port",
      "example": "3000",
      "default": "3000",
      "type": "number"
    },
    "DEBUG_MODE": {
      "description": "Enable debug logging",
      "example": "false",
      "default": "false",
      "type": "boolean"
    }
  }
}
```

**Features:**
- Validate `.env` against `.env.example`
- Check for missing required variables
- Detect unused environment variables
- Ensure `.env` is in `.gitignore`
- Validate variable naming conventions
- Detect hardcoded secrets in code
- Compare environments (dev vs prod)
- Generate environment documentation
- Type validation (string, number, boolean, URL)
- Pattern matching (regex validation)

**Usage Examples:**

```bash
# Validate current environment
"Validate my .env file"

# Check for missing variables
"Check if all required environment variables are set"

# Find hardcoded secrets
"Scan the codebase for hardcoded API keys"

# Compare environments
"Compare my .env with .env.example"

# Generate documentation
"Generate environment variable documentation"

# Check gitignore
"Ensure .env is in .gitignore"

# Validate naming conventions
"Check if environment variables follow naming conventions"

# Find unused variables
"Show me environment variables that are defined but not used"

# Type validation
"Validate that PORT is a valid number"

# Export validation report
"Generate environment validation report"
```

**Validation Rules:**

1. **Naming Conventions**
   ```bash
   # Good
   DATABASE_URL=...
   API_KEY=...
   MAX_RETRIES=3
   ENABLE_CACHE=true

   # Bad
   databaseUrl=...  # Should be UPPERCASE
   api-key=...      # Use underscores, not hyphens
   maxRetries=3     # Not camelCase
   ```

2. **Secret Detection Patterns**
   ```javascript
   // Detected as hardcoded secrets
   const apiKey = "sk_live_1234567890abcdef";
   const password = "mySecretP@ssw0rd";
   const token = "ghp_xxxxxxxxxxxxxxxxxxx";

   // Correct usage
   const apiKey = process.env.API_KEY;
   const password = process.env.DB_PASSWORD;
   const token = process.env.GITHUB_TOKEN;
   ```

3. **Type Validation**
   ```bash
   # Number validation
   PORT=3000          # Valid
   PORT=abc           # Invalid - not a number

   # Boolean validation
   DEBUG_MODE=true    # Valid
   DEBUG_MODE=yes     # Invalid - use true/false

   # URL validation
   API_URL=https://api.example.com  # Valid
   API_URL=not-a-url                # Invalid
   ```

4. **Required vs Optional**
   ```bash
   # Required (must be present)
   DATABASE_URL=postgresql://...
   API_KEY=sk_live_...

   # Optional (can use default)
   PORT=3000              # Or use default
   DEBUG_MODE=false       # Or use default
   ```

**Validation Report Format:**

```
Environment Validation Report
=============================

Project: /path/to/project
Validated: 2025-01-08 14:45:00

✓ File Security
  [PASS] .env is in .gitignore
  [PASS] .env.example exists
  [PASS] No secrets in .env.example

✗ Required Variables
  [FAIL] DATABASE_URL is not set
    Fix: Add DATABASE_URL to .env
    Example: DATABASE_URL=postgresql://user:pass@localhost:5432/db

  [FAIL] SNYK_TOKEN is not set
    Fix: Add SNYK_TOKEN to .env
    Example: SNYK_TOKEN=your_token_here

✓ Optional Variables
  [PASS] PORT is set (3000)
  [WARN] DEBUG_MODE not set, using default (false)

✗ Naming Conventions
  [FAIL] Variable 'databaseUrl' should be 'DATABASE_URL'
    File: src/config.ts:15
    Fix: Rename to DATABASE_URL

  [WARN] Variable 'api-key' uses hyphens
    File: src/api.js:8
    Fix: Use underscores: API_KEY

✗ Hardcoded Secrets
  [CRITICAL] API key found in source code
    File: src/services/api.ts:42
    Code: const apiKey = "sk_live_AbCd1234..."
    Fix: Move to environment variable

  [CRITICAL] Database password in config
    File: config/database.js:12
    Code: password: "myP@ssw0rd123"
    Fix: Use process.env.DB_PASSWORD

✗ Type Validation
  [FAIL] PORT should be a number
    Current: "abc"
    Fix: Set PORT to a valid number (e.g., 3000)

✓ Unused Variables
  [WARN] OLD_API_KEY is defined but never used
    Fix: Remove from .env or use in code

Summary:
- Total Variables: 24
- Required: 8 (6 set, 2 missing)
- Optional: 16 (14 set, 2 using defaults)
- Critical Issues: 2
- Errors: 4
- Warnings: 3
- Passed: 18

Action Required:
1. Add missing required variables: DATABASE_URL, SNYK_TOKEN
2. Remove hardcoded API key from src/services/api.ts
3. Remove hardcoded password from config/database.js
4. Fix PORT type validation
5. Rename databaseUrl to DATABASE_URL
```

**Integration with CI/CD:**

```yaml
# GitHub Actions example
name: Environment Validation

on: [push, pull_request]

jobs:
  validate-env:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Check .env.example exists
        run: |
          if [ ! -f .env.example ]; then
            echo "Error: .env.example not found"
            exit 1
          fi

      - name: Validate environment structure
        run: npx mcp-server-env-validator --validate-only

      - name: Check for hardcoded secrets
        run: npx mcp-server-env-validator --scan-secrets

      - name: Ensure .env is gitignored
        run: |
          if ! grep -q "^\.env$" .gitignore; then
            echo "Error: .env not in .gitignore"
            exit 1
          fi
```

**Security Considerations:**
- Never commit `.env` files to git
- Use different secrets for each environment
- Rotate secrets regularly
- Validate on every commit
- Use secret management services (AWS Secrets Manager, Vault)
- Scan git history for accidentally committed secrets
- Use `.env.example` with placeholder values only
- Document where to obtain each secret

**Best Practices:**

1. **Comprehensive .env.example**
   ```bash
   # .env.example - Comprehensive template

   # Database Configuration
   # Get from: Your database provider
   DATABASE_URL=postgresql://user:password@localhost:5432/dbname

   # API Keys
   # Get from: https://platform.openai.com/api-keys
   OPENAI_API_KEY=sk-...

   # Get from: https://app.snyk.io/account
   SNYK_TOKEN=your_snyk_token_here

   # Application Settings
   NODE_ENV=development  # development | staging | production
   PORT=3000
   DEBUG_MODE=false

   # Feature Flags
   ENABLE_NEW_FEATURE=false
   ENABLE_ANALYTICS=true
   ```

2. **Environment-Specific Files**
   ```bash
   # Structure
   .env                 # Local development (gitignored)
   .env.example         # Template (committed)
   .env.development     # Dev defaults (committed)
   .env.staging         # Staging config (secret)
   .env.production      # Production config (secret)
   .env.test            # Test environment (committed)
   ```

3. **Startup Validation**
   ```javascript
   // validate-env.js
   function validateEnv() {
     const required = [
       'DATABASE_URL',
       'API_KEY',
       'NODE_ENV'
     ];

     const missing = required.filter(key => !process.env[key]);

     if (missing.length > 0) {
       console.error(`Missing required environment variables: ${missing.join(', ')}`);
       console.error('Please check .env.example for required variables');
       process.exit(1);
     }

     console.log('✓ Environment validation passed');
   }

   validateEnv();
   ```

4. **Documentation Template**
   ```markdown
   # Environment Variables

   ## Setup

   1. Copy `.env.example` to `.env`
   2. Fill in required values
   3. Never commit `.env` to git

   ## Required Variables

   | Variable | Description | Where to Get | Example |
   |----------|-------------|--------------|---------|
   | DATABASE_URL | PostgreSQL connection | Your database provider | `postgresql://user:pass@localhost:5432/db` |
   | API_KEY | Service API key | https://service.com/keys | `sk_live_...` |
   | SNYK_TOKEN | Snyk API token | https://app.snyk.io/account | `abc123...` |

   ## Optional Variables

   | Variable | Description | Default |
   |----------|-------------|---------|
   | PORT | Server port | `3000` |
   | DEBUG_MODE | Enable debug | `false` |
   | LOG_LEVEL | Logging level | `info` |

   ## Environment-Specific

   ### Development
   ```bash
   NODE_ENV=development
   DEBUG_MODE=true
   LOG_LEVEL=debug
   ```

   ### Production
   ```bash
   NODE_ENV=production
   DEBUG_MODE=false
   LOG_LEVEL=error
   ```
   ```

**Troubleshooting:**

**Issue:** Validation fails but variables are set
- Check for typos in variable names
- Verify no extra spaces: `KEY=value` not `KEY = value`
- Check file encoding (UTF-8)
- Ensure using correct .env file path

**Issue:** Secrets detected in code
- Search and replace with env vars
- Check git history: `git log -p | grep -i password`
- Rotate exposed secrets immediately
- Use git-filter-branch to remove from history

**Issue:** .env.example out of sync
- Run: `"Compare .env with .env.example"`
- Update .env.example with new variables
- Document each new variable
- Commit .env.example changes

**Issue:** Variables not loading
- Check dotenv is configured: `require('dotenv').config()`
- Verify .env file location
- Check file permissions
- Ensure variable names match exactly (case-sensitive)

---

## Verification

After configuring all Phase 3 MCPs, restart Claude Desktop and verify:

### Check MCP Connections

In Claude Code, you should see:
- ✅ docker - Container and image management
- ✅ linter - Code quality and formatting
- ✅ snyk - Security vulnerability scanning
- ✅ env-validator - Environment validation

### Test Each MCP

**Test Docker:**
```
"Show me all running Docker containers"
"Check the health of my Docker services"
```

**Test Linter:**
```
"Lint the src directory with ESLint"
"Format all TypeScript files with Prettier"
```

**Test Snyk:**
```
"Scan package.json for security vulnerabilities"
"Show me critical vulnerabilities in my dependencies"
```

**Test Environment Validator:**
```
"Validate my .env file"
"Check for hardcoded secrets in the codebase"
```

---

## Integration with Phase 3 Skills

### security-scanner + snyk + env-validator
- Comprehensive security scanning
- Dependency vulnerabilities (Snyk)
- Hardcoded secrets detection (env-validator)
- Code vulnerabilities (security-scanner)

### ci-cd-setup + docker + linter + snyk
- Automated Docker builds in CI/CD
- Linting in pre-commit hooks
- Security scanning before deployment
- Container image validation

### dependency-auditor + snyk
- Snyk provides detailed CVE information
- Automated fix suggestions
- License compliance checking
- Continuous monitoring

### env-validator + security-scanner
- Validate environment usage
- Detect hardcoded secrets
- Ensure proper .gitignore
- Document environment requirements

---

## Complete Configuration Example

Here's a complete `claude_desktop_config.json` with all Phase 1-3 MCPs:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_your_actual_token_here"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\YourUser\\Projects",
        "C:\\Users\\YourUser\\Documents"
      ]
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "BSA_your_actual_key_here"
      }
    },
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://user:password@localhost:5432/devdb"
      ]
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    },
    "git": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-server-git",
        "--repository",
        "C:\\Users\\YourUser\\Projects\\myapp"
      ]
    },
    "docker": {
      "command": "npx",
      "args": ["-y", "mcp-server-docker"],
      "env": {
        "DOCKER_HOST": "npipe:////./pipe/docker_engine"
      }
    },
    "linter": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-server-linter",
        "--project-root",
        "C:\\Users\\YourUser\\Projects\\myapp"
      ],
      "env": {
        "LINTER_AUTO_FIX": "true"
      }
    },
    "snyk": {
      "command": "npx",
      "args": ["-y", "mcp-server-snyk"],
      "env": {
        "SNYK_TOKEN": "your_actual_snyk_token_here"
      }
    },
    "env-validator": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-server-env-validator",
        "--project-root",
        "C:\\Users\\YourUser\\Projects\\myapp"
      ],
      "env": {
        "ENV_VALIDATION_STRICT": "true",
        "ENV_VALIDATION_WARN_UNUSED": "true"
      }
    }
  }
}
```

**Note:** Replace all placeholder values with actual paths and tokens.

---

## Security Best Practices

### 1. Secrets Management
- ❌ Never commit API tokens or passwords
- ✅ Use environment variables for all secrets
- ✅ Rotate secrets regularly (monthly/quarterly)
- ✅ Use different secrets for each environment
- ✅ Store production secrets in secure vaults (AWS Secrets Manager, HashiCorp Vault)

### 2. Docker Security
- ❌ Don't run containers as root
- ❌ Don't expose Docker socket over network
- ✅ Use official base images
- ✅ Scan images with Snyk before deployment
- ✅ Keep Docker and images updated
- ✅ Use read-only file systems when possible
- ✅ Limit container resources (CPU, memory)

### 3. Dependency Security
- ❌ Don't ignore vulnerability warnings
- ❌ Don't use deprecated packages
- ✅ Scan dependencies regularly with Snyk
- ✅ Update dependencies promptly
- ✅ Use lock files (package-lock.json)
- ✅ Review dependency licenses
- ✅ Audit transitive dependencies

### 4. Environment Validation
- ❌ Don't use example values in production
- ❌ Don't commit .env files
- ✅ Validate environment on startup
- ✅ Use type checking for environment variables
- ✅ Document all required variables
- ✅ Use .env.example as template
- ✅ Check .env is in .gitignore

### 5. Code Quality
- ❌ Don't disable linters without reason
- ❌ Don't commit code that fails linting
- ✅ Use consistent linter configs
- ✅ Run linters in pre-commit hooks
- ✅ Auto-fix when possible
- ✅ Address warnings incrementally
- ✅ Share configs across team

### 6. Access Control
- ✅ Use least privilege principle
- ✅ Review MCP permissions regularly
- ✅ Limit Docker socket access
- ✅ Rotate API tokens periodically
- ✅ Use organization-level secrets for teams
- ✅ Audit who has access to secrets

---

## Troubleshooting

### General MCP Issues

**Issue:** MCP server won't start
- Check Node.js version: `node --version` (need 18+)
- Verify npx works: `npx --version`
- Check Claude Desktop logs
- Try installing globally: `npm install -g mcp-server-docker`
- Restart Claude Desktop

**Issue:** "Command not found" error
- Ensure npx is in PATH
- Try absolute path to node: `/usr/local/bin/npx`
- Check package is published on npm
- Verify spelling of package name

**Issue:** Environment variables not loading
- Check syntax in config.json (valid JSON)
- Verify environment variable names match
- Use actual values, not ${PLACEHOLDER} syntax
- Restart Claude Desktop after config changes

### Docker MCP Issues

**Issue:** Cannot connect to Docker
- Verify Docker Desktop is running
- Check Docker socket path
- Test: `docker ps` in terminal
- Windows: Ensure using correct pipe path

**Issue:** Permission denied
- Linux: Add user to docker group
- Check socket permissions
- Verify Docker Desktop settings

### Linter MCP Issues

**Issue:** Linter not found
- Install in project: `npm install -D eslint`
- Check PROJECT_ROOT path
- Verify package.json has linter dependency

**Issue:** Config not detected
- Ensure config file exists (.eslintrc.json)
- Check config is valid JSON
- Try specifying config explicitly

### Snyk MCP Issues

**Issue:** Authentication failed
- Verify SNYK_TOKEN is correct
- Re-authenticate: `snyk auth`
- Check token hasn't expired

**Issue:** Too many vulnerabilities
- Start with critical: `--severity-threshold=critical`
- Fix incrementally
- Use `.snyk` policy for false positives

### Env Validator Issues

**Issue:** False positives on secrets
- Add exceptions in config
- Use ignore patterns
- Report false positive

**Issue:** Validation too strict
- Set `ENV_VALIDATION_STRICT=false`
- Adjust severity thresholds
- Update schema to match usage

---

## Resources

### Documentation
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Docker Documentation](https://docs.docker.com/)
- [ESLint](https://eslint.org/)
- [Prettier](https://prettier.io/)
- [Snyk Documentation](https://docs.snyk.io/)

### Security
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Docker Security](https://docs.docker.com/engine/security/)
- [Snyk Advisor](https://snyk.io/advisor/)
- [npm Security Best Practices](https://docs.npmjs.com/security-best-practices)

### Tools
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Snyk CLI](https://docs.snyk.io/snyk-cli)
- [ESLint CLI](https://eslint.org/docs/latest/use/command-line-interface)
- [Docker Compose](https://docs.docker.com/compose/)

### Related Guides
- Phase 1: `SETUP.md`
- Phase 2: `MCP_SETUP_PHASE2.md`
- Security: `.claude/skills/security-scanner.md`
- Environment: `.claude/skills/env-validator.md`
- CI/CD: `.claude/skills/ci-cd-setup.md`

---

## Next Steps

Once Phase 3 MCPs are installed:
1. Test all 4 MCPs with real projects
2. Configure security scanning in CI/CD
3. Set up pre-commit hooks for linting
4. Create environment validation schemas
5. Update DEVELOPMENT_PLAN.md with Phase 3 progress
6. Train team on new MCP capabilities

---

**Phase 3 MCP Setup: Complete when all 4 servers are connected and verified ✅**
