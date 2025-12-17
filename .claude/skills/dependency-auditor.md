# Dependency Auditor Skill

## Purpose
Audit project dependencies for security vulnerabilities, outdated packages, license compatibility issues, and supply chain risks across multiple languages and package managers.

## When to Use
- Before deploying to production
- During dependency updates
- After adding new packages
- During security reviews
- As part of CI/CD pipeline
- When investigating security incidents
- During project setup and onboarding
- Regularly (weekly/monthly) for maintenance

## What This Skill Checks

### 1. Known Security Vulnerabilities (CVEs)
- Critical vulnerabilities requiring immediate action
- High-severity issues with known exploits
- Medium/low severity issues for awareness
- Transitive dependency vulnerabilities
- Zero-day vulnerabilities in dependency chain

### 2. Outdated Packages
- Major version updates available
- Security patches available
- End-of-life (EOL) versions
- Breaking changes in newer versions
- Recommended upgrade paths

### 3. License Compatibility
- License conflicts (GPL vs MIT, etc.)
- Restrictive licenses affecting distribution
- Missing or unclear licenses
- License changes in updates
- Compliance with organizational policies

### 4. Deprecated Packages
- Officially deprecated packages
- Unmaintained packages (no updates >2 years)
- Packages with security advisories
- Better alternatives available
- Migration recommendations

### 5. Unmaintained Dependencies
- No commits in 2+ years
- Unresponded security issues
- Abandoned repositories
- No maintainer activity
- Fork recommendations

### 6. Supply Chain Security
- Package integrity verification
- Malicious package detection
- Typosquatting attempts
- Suspicious package behavior
- Maintainer account compromises

## Tools and Platforms

### JavaScript/Node.js

#### npm audit
```bash
# Basic audit
npm audit

# Detailed report with JSON output
npm audit --json

# Audit production dependencies only
npm audit --production

# Fix vulnerabilities automatically
npm audit fix

# Force fix (may introduce breaking changes)
npm audit fix --force

# Audit specific package
npm audit --package=package-name
```

#### Snyk for npm
```bash
# Install Snyk CLI
npm install -g snyk

# Authenticate
snyk auth

# Test project
snyk test

# Monitor project (continuous monitoring)
snyk monitor

# Test and fix
snyk test --severity-threshold=high
snyk fix
```

#### Yarn audit
```bash
# Audit dependencies
yarn audit

# Audit and fix
yarn audit --json
yarn upgrade-interactive

# Selective auditing
yarn audit --groups dependencies
```

### Python

#### pip-audit
```bash
# Install pip-audit
pip install pip-audit

# Audit current environment
pip-audit

# Audit requirements file
pip-audit -r requirements.txt

# Output as JSON
pip-audit --format json

# Fix vulnerabilities
pip-audit --fix

# Check specific vulnerability database
pip-audit --vulnerability-service osv
```

#### Safety
```bash
# Install Safety
pip install safety

# Check dependencies
safety check

# Check requirements file
safety check -r requirements.txt

# Output JSON report
safety check --json

# Only show vulnerabilities above threshold
safety check --full-report
```

#### pipenv check
```bash
# Check Pipfile.lock for vulnerabilities
pipenv check

# Check and output detailed report
pipenv check --output json
```

### Ruby

#### bundler-audit
```bash
# Install bundler-audit
gem install bundler-audit

# Update vulnerability database
bundle audit update

# Check for vulnerabilities
bundle audit check

# Check and update in one command
bundle audit check --update

# Verbose output
bundle audit check --verbose
```

#### Dependabot (Ruby)
Configuration in `.github/dependabot.yml`:
```yaml
version: 2
updates:
  - package-ecosystem: "bundler"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

### Java/Maven

#### OWASP Dependency-Check
```bash
# Add to pom.xml
<plugin>
  <groupId>org.owasp</groupId>
  <artifactId>dependency-check-maven</artifactId>
  <version>8.4.0</version>
  <executions>
    <execution>
      <goals>
        <goal>check</goal>
      </goals>
    </execution>
  </executions>
</plugin>

# Run check
mvn dependency-check:check

# Generate report
mvn dependency-check:aggregate
```

#### Snyk for Maven
```bash
# Test Maven project
snyk test --file=pom.xml

# Monitor
snyk monitor --file=pom.xml
```

### Java/Gradle

#### Gradle dependency verification
```bash
# Check for updates
./gradlew dependencyUpdates

# OWASP Dependency-Check plugin
# Add to build.gradle
plugins {
    id "org.owasp.dependencycheck" version "8.4.0"
}

# Run check
./gradlew dependencyCheckAnalyze
```

### Go

#### go list
```bash
# Check for vulnerabilities
go list -m -u all

# Update dependencies
go get -u ./...

# Tidy dependencies
go mod tidy

# Verify dependencies
go mod verify
```

#### govulncheck
```bash
# Install govulncheck
go install golang.org/x/vuln/cmd/govulncheck@latest

# Check for vulnerabilities
govulncheck ./...

# Output JSON
govulncheck -json ./...
```

#### Nancy (Sonatype)
```bash
# Install Nancy
go install github.com/sonatype-nexus-community/nancy@latest

# Check go.sum
go list -json -m all | nancy sleuth
```

### Rust

#### cargo-audit
```bash
# Install cargo-audit
cargo install cargo-audit

# Update vulnerability database
cargo audit fetch

# Audit dependencies
cargo audit

# Audit with detailed output
cargo audit --json
```

### .NET/C#

#### dotnet list package
```bash
# Check for outdated packages
dotnet list package --outdated

# Check for vulnerable packages
dotnet list package --vulnerable

# Check for deprecated packages
dotnet list package --deprecated

# Include transitive dependencies
dotnet list package --vulnerable --include-transitive
```

### PHP/Composer

#### Composer audit
```bash
# Audit dependencies
composer audit

# Audit with detailed format
composer audit --format=json

# Update packages
composer update --with-all-dependencies
```

#### Local PHP Security Checker
```bash
# Install
curl -fsSL https://github.com/fabpot/local-php-security-checker/releases/download/v2.0.6/local-php-security-checker_2.0.6_linux_amd64 -o local-php-security-checker

# Run check
./local-php-security-checker
```

## Multi-Language Support

### Universal Tools

#### Snyk (All Languages)
```bash
# Auto-detect project type and test
snyk test

# Monitor multiple projects
snyk test --all-projects

# Test specific file
snyk test --file=package.json
```

#### OWASP Dependency-Check (Multi-language)
```bash
# Scan directory
dependency-check --project "My Project" --scan ./src

# Multiple formats
dependency-check --format ALL --project "My Project" --scan ./src
```

#### GitHub Dependabot
Configuration in `.github/dependabot.yml`:
```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"

  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "weekly"

  - package-ecosystem: "bundler"
    directory: "/"
    schedule:
      interval: "weekly"

  - package-ecosystem: "maven"
    directory: "/"
    schedule:
      interval: "weekly"

  - package-ecosystem: "gomod"
    directory: "/"
    schedule:
      interval: "weekly"
```

## Severity Levels and Prioritization

### Severity Classification

#### Critical (CVSS 9.0-10.0)
- **Action**: Immediate fix required (within 24 hours)
- **Examples**: Remote code execution, authentication bypass
- **Response**: Deploy hotfix, notify security team
- **Blockers**: Block deployments until resolved

#### High (CVSS 7.0-8.9)
- **Action**: Fix within 7 days
- **Examples**: SQL injection, XSS, data exposure
- **Response**: Schedule urgent fix, assess impact
- **Blockers**: Block production deployments

#### Medium (CVSS 4.0-6.9)
- **Action**: Fix within 30 days
- **Examples**: CSRF, information disclosure
- **Response**: Include in next sprint
- **Blockers**: Monitor and track

#### Low (CVSS 0.1-3.9)
- **Action**: Fix in regular maintenance
- **Examples**: Denial of service (limited impact)
- **Response**: Include in backlog
- **Blockers**: No blocking

### Prioritization Matrix

```
Priority = (Severity × Exploitability × Exposure) / (Fix Difficulty)

High Priority:
- Critical vulnerabilities in production
- High severity with public exploits
- Direct dependencies with easy fixes

Medium Priority:
- Medium severity vulnerabilities
- High severity in dev dependencies
- Transitive dependencies requiring updates

Low Priority:
- Low severity issues
- No known exploits
- Complex fix requiring major refactoring
```

### Risk Assessment

```javascript
// Risk scoring example
function calculateRisk(vulnerability) {
  const severityScore = {
    critical: 10,
    high: 7,
    medium: 4,
    low: 2
  };

  const exploitabilityScore = {
    active: 3,      // Actively exploited
    public: 2,      // Public exploit available
    theoretical: 1  // Theoretical only
  };

  const exposureScore = {
    production: 3,
    staging: 2,
    development: 1
  };

  return severityScore[vulnerability.severity] *
         exploitabilityScore[vulnerability.exploitability] *
         exposureScore[vulnerability.exposure];
}
```

## How to Fix Vulnerabilities

### Strategy 1: Direct Update
```bash
# JavaScript
npm update package-name
npm audit fix

# Python
pip install --upgrade package-name

# Ruby
bundle update package-name

# Go
go get -u package-name

# Rust
cargo update package-name
```

### Strategy 2: Version Pinning
```json
// package.json
{
  "dependencies": {
    "vulnerable-package": "1.2.4"  // Fixed version
  }
}
```

```python
# requirements.txt
vulnerable-package==1.2.4  # Fixed version
```

### Strategy 3: Patch Files
```bash
# Create patch for npm packages
npx patch-package package-name

# Apply patches automatically
npm install
```

### Strategy 4: Replace with Alternative
```bash
# Replace deprecated/vulnerable package
npm uninstall old-package
npm install new-secure-package

# Update imports in code
```

### Strategy 5: Fork and Fix
```bash
# Fork the repository
git clone https://github.com/original/package
cd package

# Fix vulnerability
# ... make changes ...

# Install from your fork
npm install github:yourname/package#fixed-branch
```

### Strategy 6: Vendor the Dependency
```bash
# Copy dependency into your codebase
# Maintain it yourself (last resort)
mkdir vendor
cp -r node_modules/package vendor/package
```

## Automated Dependency Updates

### GitHub Dependabot Setup

Create `.github/dependabot.yml`:
```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
      day: "monday"
      time: "09:00"
    open-pull-requests-limit: 5
    reviewers:
      - "security-team"
    assignees:
      - "lead-developer"
    labels:
      - "dependencies"
      - "security"
    commit-message:
      prefix: "deps"
      prefix-development: "deps-dev"
    ignore:
      - dependency-name: "package-to-ignore"
        versions: ["1.x", "2.x"]
    allow:
      - dependency-type: "direct"
      - dependency-type: "production"
```

### Renovate Bot Setup

Create `renovate.json`:
```json
{
  "extends": ["config:base"],
  "schedule": ["before 5am on monday"],
  "labels": ["dependencies"],
  "assignees": ["@lead-dev"],
  "packageRules": [
    {
      "matchUpdateTypes": ["major"],
      "labels": ["major-update"],
      "assignees": ["@senior-dev"]
    },
    {
      "matchDepTypes": ["devDependencies"],
      "automerge": true,
      "minimumReleaseAge": "3 days"
    },
    {
      "matchPackagePatterns": ["^@types/"],
      "automerge": true
    }
  ],
  "vulnerabilityAlerts": {
    "enabled": true,
    "labels": ["security"],
    "assignees": ["@security-team"]
  }
}
```

### Snyk Automated Fixes

```yaml
# .snyk policy file
version: v1.25.0
patch: {}
ignore: {}
exclude: {}

# Enable auto-fix PRs
# Configure in Snyk dashboard:
# - Auto-fix vulnerabilities
# - Auto-dependency upgrade PRs
# - Test PRs before merging
```

### Custom Automation Script

```bash
#!/bin/bash
# automated-dependency-check.sh

set -e

echo "Starting dependency audit..."

# Check for different package managers
if [ -f "package.json" ]; then
  echo "Running npm audit..."
  npm audit --audit-level=high || true
  npm outdated || true
fi

if [ -f "requirements.txt" ]; then
  echo "Running pip-audit..."
  pip-audit -r requirements.txt || true
fi

if [ -f "Gemfile" ]; then
  echo "Running bundler-audit..."
  bundle audit check --update || true
fi

if [ -f "go.mod" ]; then
  echo "Running govulncheck..."
  govulncheck ./... || true
fi

if [ -f "Cargo.toml" ]; then
  echo "Running cargo-audit..."
  cargo audit || true
fi

# Generate report
echo "Generating combined report..."
cat <<EOF > security-report.md
# Dependency Security Report
Generated: $(date)

## Summary
See tool outputs above for details.

## Action Items
- Review all CRITICAL and HIGH vulnerabilities
- Update packages with security patches
- Document any accepted risks

EOF

echo "Audit complete. Check security-report.md"
```

## Lockfile Management

### Purpose of Lockfiles
- Ensure reproducible builds
- Lock exact versions including transitive dependencies
- Detect unexpected changes
- Facilitate security auditing

### Lockfile Best Practices

#### JavaScript (package-lock.json / yarn.lock)
```bash
# Always commit lockfiles
git add package-lock.json
git commit -m "Update dependencies"

# Regenerate lockfile if corrupted
rm package-lock.json
npm install

# Verify lockfile integrity
npm ci  # Clean install from lockfile
```

#### Python (Pipfile.lock / poetry.lock)
```bash
# Generate lockfile
pipenv lock
poetry lock

# Install from lockfile
pipenv sync
poetry install --no-root

# Update lockfile
pipenv update
poetry update
```

#### Ruby (Gemfile.lock)
```bash
# Generate lockfile
bundle install

# Update all gems
bundle update

# Update specific gem
bundle update gem-name

# Install from lockfile
bundle install --frozen
```

#### Go (go.sum)
```bash
# Go automatically manages go.sum
go mod tidy

# Verify checksums
go mod verify

# Update dependencies
go get -u ./...
go mod tidy
```

### Lockfile Verification

```bash
# Verify lockfile hasn't been tampered with
# JavaScript
npm ci

# Python
pip install --require-hashes -r requirements.txt

# Ruby
bundle install --frozen

# Go
go mod verify
```

## Supply Chain Security

### Package Integrity Verification

#### npm
```bash
# Verify package signatures
npm install --ignore-scripts  # Disable post-install scripts

# Check package integrity
npm audit signatures

# Use npm provenance
npm publish --provenance
```

#### Python
```bash
# Use hashes for verification
pip install --require-hashes -r requirements.txt

# Generate requirements with hashes
pip-compile --generate-hashes requirements.in
```

### Malicious Package Detection

#### Warning Signs
- Unusual permissions requested
- Obfuscated code
- External network calls during install
- Suspicious dependencies
- Typosquatting (simillar-package vs similar-package)
- Recently created packages with many downloads
- No source repository
- Maintainer account recently created

#### Prevention Measures

```bash
# Use private registry
npm config set registry https://private-registry.company.com

# Scope packages
npm install @company/package-name

# Verify package source
npm view package-name repository

# Check package size
npm view package-name dist.size

# Review install scripts
cat node_modules/package-name/package.json | jq .scripts
```

### Software Bill of Materials (SBOM)

#### Generate SBOM
```bash
# Using CycloneDX
npm install -g @cyclonedx/cyclonedx-npm
cyclonedx-npm --output-file sbom.json

# Using Syft
syft packages dir:. -o json > sbom.json

# Using SPDX
# Various tools support SPDX format
```

#### SBOM Analysis
```bash
# Analyze SBOM for vulnerabilities
grype sbom:sbom.json

# Compare SBOMs
diff sbom-old.json sbom-new.json
```

### Supply Chain Policies

```yaml
# .github/workflows/supply-chain-security.yml
name: Supply Chain Security

on: [push, pull_request]

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Generate SBOM
        uses: anchore/sbom-action@v0
        with:
          format: cyclonedx-json

      - name: Scan for vulnerabilities
        uses: anchore/scan-action@v3
        with:
          path: "."
          fail-build: true
          severity-cutoff: high

      - name: Check signatures
        run: npm audit signatures

      - name: Verify checksums
        run: |
          if [ -f "go.mod" ]; then
            go mod verify
          fi
```

## Best Practices

### 1. Regular Auditing Schedule
```bash
# Daily: Critical security checks
npm audit --audit-level=critical

# Weekly: Full dependency audit
npm audit
npm outdated

# Monthly: Deep review
- Review all dependencies
- Check for unmaintained packages
- Update major versions
- Clean up unused dependencies
```

### 2. Dependency Hygiene
```bash
# Remove unused dependencies
npm uninstall unused-package

# Audit what you install
npm view package-name repository
npm view package-name dependencies

# Use exact versions for critical dependencies
npm install --save-exact critical-package
```

### 3. Security Policies

Create `SECURITY.md`:
```markdown
# Security Policy

## Dependency Management

### Supported Versions
- Production: Latest stable versions only
- Security patches: Applied within 7 days

### Reporting Vulnerabilities
Contact: security@company.com

### Update Policy
- Critical: Immediate (< 24 hours)
- High: Within 7 days
- Medium: Within 30 days
- Low: Next release cycle

### Testing Requirements
All dependency updates require:
- Passing CI/CD tests
- Security scan approval
- Manual testing for major updates
```

### 4. Dependency Selection Criteria

Before adding a dependency, check:
- [ ] Active maintenance (commits in last 6 months)
- [ ] Good documentation
- [ ] Test coverage >80%
- [ ] Reasonable number of dependencies
- [ ] Compatible license
- [ ] Good community support (GitHub stars, NPM downloads)
- [ ] No known security issues
- [ ] Alternatives considered

### 5. Version Management

```json
// package.json - version strategies
{
  "dependencies": {
    // Exact version (maximum stability)
    "critical-package": "1.2.3",

    // Patch updates only (recommended)
    "stable-package": "~1.2.3",

    // Minor updates (some risk)
    "flexible-package": "^1.2.3",

    // Latest (high risk, dev only)
    "dev-tool": "*"
  }
}
```

### 6. Dependency Documentation

```javascript
// dependencies.md
/**
 * Package: express
 * Version: ^4.18.0
 * Purpose: Web framework for API endpoints
 * Alternatives: Fastify, Koa
 * Update policy: Patch updates automatic, minor/major manual
 * Security: Monitor CVEs, update within 7 days
 * Owner: @backend-team
 */
```

## Integration with CI/CD

### GitHub Actions

```yaml
name: Dependency Security

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 0 * * 1'  # Weekly on Monday

jobs:
  security-audit:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run npm audit
        run: npm audit --audit-level=high
        continue-on-error: true

      - name: Check outdated packages
        run: npm outdated
        continue-on-error: true

      - name: Run Snyk test
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
        with:
          args: --severity-threshold=high

      - name: Upload results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: snyk.sarif

  python-audit:
    runs-on: ubuntu-latest
    if: hashFiles('requirements.txt') != ''

    steps:
      - uses: actions/checkout@v3

      - name: Setup Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install pip-audit
        run: pip install pip-audit

      - name: Run pip-audit
        run: pip-audit -r requirements.txt --format json --output pip-audit-report.json

      - name: Upload report
        uses: actions/upload-artifact@v3
        with:
          name: pip-audit-report
          path: pip-audit-report.json

  dependency-review:
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'

    steps:
      - uses: actions/checkout@v3

      - name: Dependency Review
        uses: actions/dependency-review-action@v3
        with:
          fail-on-severity: high
          deny-licenses: GPL-3.0, AGPL-3.0
```

### GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - security
  - test

dependency-scanning:
  stage: security
  image: node:18
  script:
    - npm ci
    - npm audit --audit-level=high
    - npm outdated || true
  artifacts:
    reports:
      dependency_scanning: gl-dependency-scanning-report.json
  only:
    - merge_requests
    - main

snyk-test:
  stage: security
  image: snyk/snyk:node
  script:
    - snyk auth $SNYK_TOKEN
    - snyk test --severity-threshold=high --json > snyk-report.json
  artifacts:
    paths:
      - snyk-report.json
  allow_failure: true
```

### Jenkins Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('Dependency Audit') {
            steps {
                script {
                    // npm audit
                    sh 'npm ci'
                    sh 'npm audit --audit-level=high || true'

                    // Snyk
                    sh 'snyk test --severity-threshold=high || true'

                    // Generate report
                    sh 'npm audit --json > audit-report.json'
                }
            }
        }

        stage('License Check') {
            steps {
                sh 'npx license-checker --summary'
            }
        }

        stage('SBOM Generation') {
            steps {
                sh 'cyclonedx-npm --output-file sbom.json'
                archiveArtifacts artifacts: 'sbom.json'
            }
        }
    }

    post {
        always {
            publishHTML([
                reportDir: '.',
                reportFiles: 'audit-report.json',
                reportName: 'Dependency Audit Report'
            ])
        }

        failure {
            emailext(
                subject: "Dependency vulnerabilities found",
                body: "Check console output",
                to: "security-team@company.com"
            )
        }
    }
}
```

### Pre-commit Hooks

```bash
# .husky/pre-commit
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Run quick audit on staged package files
if git diff --cached --name-only | grep -q "package.json\|package-lock.json"; then
  echo "Running npm audit..."
  npm audit --audit-level=high || {
    echo "❌ npm audit found high/critical vulnerabilities"
    echo "Run 'npm audit fix' to resolve"
    exit 1
  }
fi

# Check for common mistakes
if git diff --cached --name-only | grep -q "package-lock.json"; then
  # Ensure package.json was also updated
  if ! git diff --cached --name-only | grep -q "package.json"; then
    echo "⚠️  Warning: package-lock.json changed without package.json"
  fi
fi
```

## Output Format

```
Dependency Audit Report
=======================
Generated: 2025-11-08 10:30:00
Project: my-awesome-app
Environment: production

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CRITICAL VULNERABILITIES (2)

[CRITICAL] Remote Code Execution in lodash@4.17.19
  CVE: CVE-2020-8203
  CVSS Score: 9.8
  Package: lodash
  Current Version: 4.17.19
  Fixed Version: 4.17.21
  Path: my-app > express > lodash
  Published: 2020-07-16

  Description:
  Prototype pollution in lodash allows attackers to execute
  arbitrary code through crafted objects.

  Exploit Status: Actively exploited in the wild
  References:
  - https://nvd.nist.gov/vuln/detail/CVE-2020-8203
  - https://github.com/lodash/lodash/issues/4874

  Remediation:
  1. Update lodash to 4.17.21 or later
     $ npm update lodash
  2. If direct update fails, update parent package:
     $ npm update express
  3. Verify fix:
     $ npm audit

[CRITICAL] SQL Injection in sequelize@5.21.3
  CVE: CVE-2023-25813
  CVSS Score: 9.1
  Package: sequelize
  Current Version: 5.21.3
  Fixed Version: 6.29.0

  ⚠️  WARNING: Major version update required
  Review breaking changes: https://sequelize.org/docs/v6/other-topics/upgrade/

  Remediation:
  1. Review migration guide
  2. Update in development first:
     $ npm install sequelize@^6.29.0
  3. Run full test suite
  4. Update database queries if needed

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

HIGH VULNERABILITIES (3)

[HIGH] Cross-Site Scripting (XSS) in validator@10.11.0
  CVE: CVE-2021-3765
  CVSS Score: 7.5
  Fix: Update to validator@13.7.0
  $ npm update validator

[HIGH] Path Traversal in express@4.17.0
  CVE: CVE-2022-24999
  CVSS Score: 7.3
  Fix: Update to express@4.17.3
  $ npm update express

[HIGH] Denial of Service in ws@7.4.0
  CVE: CVE-2021-32640
  CVSS Score: 7.5
  Fix: Update to ws@7.4.6
  $ npm update ws

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

OUTDATED PACKAGES (8)

Package         Current    Latest    Type          Action
react           17.0.2     18.2.0    dependencies  Major update
@types/node     16.11.7    20.10.5   devDeps      Major update
typescript      4.5.2      5.3.3     devDeps      Major update
eslint          7.32.0     8.55.0    devDeps      Major update
jest            27.3.1     29.7.0    devDeps      Major update
webpack         5.64.0     5.89.0    devDeps      Minor update
prettier        2.5.0      3.1.1     devDeps      Major update
nodemon         2.0.15     3.0.2     devDeps      Major update

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LICENSE ISSUES (1)

[WARN] GPL-3.0 License Detected
  Package: some-package@1.2.3
  License: GPL-3.0
  Issue: Copyleft license may restrict proprietary use

  Action Required:
  - Review license compatibility with project
  - Consider alternative packages
  - Consult legal team if needed

  Alternatives:
  - alternative-package (MIT)
  - another-option (Apache-2.0)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

UNMAINTAINED PACKAGES (2)

[WARN] No updates in 3+ years
  Package: old-package@1.0.0
  Last Updated: 2020-03-15
  Open Issues: 45 (12 security-related)

  Recommendation: Replace with maintained alternative
  Suggested: modern-package (active development)

[WARN] Deprecated package
  Package: deprecated-lib@2.1.0
  Status: Officially deprecated
  Reason: Package no longer maintained
  Migration: Use new-lib@3.0.0
  Guide: https://github.com/org/new-lib/blob/main/MIGRATION.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SUMMARY

Total Dependencies: 458
├─ Direct: 32
└─ Transitive: 426

Vulnerabilities:
├─ Critical: 2  ❌ ACTION REQUIRED
├─ High: 3      ⚠️  Fix within 7 days
├─ Medium: 7    📋 Track and fix
└─ Low: 12      ℹ️  Review in maintenance

Outdated Packages:
├─ Major updates: 6
├─ Minor updates: 2
└─ Patch updates: 15

License Issues: 1 (review required)
Unmaintained: 2 (replacement recommended)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

RECOMMENDED ACTIONS

Immediate (Critical):
1. Update lodash to fix RCE vulnerability
   $ npm update lodash@^4.17.21

2. Plan sequelize major version upgrade
   - Review breaking changes
   - Update in development environment
   - Test thoroughly before production

This Week (High Priority):
3. Update validator, express, ws
   $ npm update validator express ws

4. Review GPL-3.0 licensed package
   - Assess legal implications
   - Find alternative if needed

This Month (Maintenance):
5. Update dev dependencies (TypeScript, ESLint, Jest)
6. Replace unmaintained packages
7. Address medium/low vulnerabilities

Ongoing:
8. Enable Dependabot/Renovate for automated updates
9. Set up weekly dependency audit in CI/CD
10. Document dependency update policy

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Full report: ./audit-report.json
SBOM: ./sbom.json
Next audit: 2025-11-15
```

## Resources

### Official Documentation
- [npm audit](https://docs.npmjs.com/cli/v9/commands/npm-audit)
- [Snyk Documentation](https://docs.snyk.io/)
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
- [GitHub Dependabot](https://docs.github.com/en/code-security/dependabot)
- [pip-audit](https://github.com/pypa/pip-audit)
- [bundler-audit](https://github.com/rubysec/bundler-audit)
- [cargo-audit](https://github.com/RustSec/rustsec/tree/main/cargo-audit)

### Vulnerability Databases
- [National Vulnerability Database (NVD)](https://nvd.nist.gov/)
- [GitHub Advisory Database](https://github.com/advisories)
- [Snyk Vulnerability Database](https://security.snyk.io/)
- [CVE Details](https://www.cvedetails.com/)
- [OSV (Open Source Vulnerabilities)](https://osv.dev/)
- [RustSec Advisory Database](https://rustsec.org/)

### Security Standards
- [CVSS Calculator](https://www.first.org/cvss/calculator/3.1)
- [CWE (Common Weakness Enumeration)](https://cwe.mitre.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)

### Supply Chain Security
- [SLSA Framework](https://slsa.dev/)
- [Sigstore](https://www.sigstore.dev/)
- [in-toto](https://in-toto.io/)
- [CycloneDX SBOM Standard](https://cyclonedx.org/)
- [SPDX](https://spdx.dev/)

### Best Practices Guides
- [npm Security Best Practices](https://docs.npmjs.com/packages-and-modules/securing-your-code)
- [OWASP Dependency Management](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerable_Dependency_Management_Cheat_Sheet.html)
- [Google Open Source Security](https://opensource.google/documentation/reference/security)
- [Linux Foundation Security Best Practices](https://www.linuxfoundation.org/resources/open-source-guides/security)

### Tools Comparison
- [Snyk vs Dependabot vs WhiteSource](https://snyk.io/comparison/)
- [Security Tool Comparison Matrix](https://owasp.org/www-community/Vulnerability_Scanning_Tools)

### Integration Examples
- [GitHub Actions Security Examples](https://github.com/marketplace?type=actions&query=security)
- [GitLab Security Templates](https://docs.gitlab.com/ee/user/application_security/)
- [Jenkins Security Plugins](https://plugins.jenkins.io/ui/search/?labels=security)
