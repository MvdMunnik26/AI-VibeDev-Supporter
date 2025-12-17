# Dependency-Safety Agent

## Overview
A fast, automated agent that audits dependencies when package files change. Uses the Haiku model for cost-effective checks that catch security vulnerabilities, licensing issues, and maintenance risks before they enter your codebase.

## Trigger Conditions
- When `package.json` is modified (Node.js/JavaScript)
- When `requirements.txt` or `pyproject.toml` changes (Python)
- When `go.mod` or `go.sum` changes (Go)
- When `Cargo.toml` or `Cargo.lock` changes (Rust)
- When `Gemfile` or `Gemfile.lock` changes (Ruby)
- When `composer.json` or `composer.lock` changes (PHP)
- When `pom.xml` or `build.gradle` changes (Java)
- When lockfiles are updated
- On-demand when requested by user

## Model
**Haiku** - Fast and cost-effective for frequent dependency checks. Perfect for running automatically on every package file change without impacting development velocity.

## Responsibilities

### 1. Security Vulnerability Detection (Priority: CRITICAL)
Scan new and updated dependencies for:
- Known CVEs (Common Vulnerabilities and Exposures)
- Security advisories from npm, PyPI, crates.io, etc.
- Malicious packages (typosquatting, compromised packages)
- Packages with security incident history
- Dependencies with unpatched vulnerabilities
- Transitive dependency vulnerabilities

**Severity Levels:**
- **Critical**: Actively exploited, remote code execution, data breach
- **High**: Authentication bypass, privilege escalation, SQL injection
- **Medium**: XSS, DoS, information disclosure
- **Low**: Configuration issues, minor bugs

### 2. License Compatibility Checking (Priority: HIGH)
Verify license compliance:
- Detect incompatible licenses (GPL vs proprietary)
- Identify copyleft licenses requiring source disclosure
- Flag commercial license restrictions
- Check license compatibility with project license
- Warn about missing or unclear licenses
- Track license changes in dependency updates

**Common License Issues:**
```
✗ GPL-3.0 dependency in proprietary project
✗ AGPL requires source disclosure for network use
✗ Commercial license requires purchase
✗ Unknown/missing license
⚠ License changed from MIT to GPL in update
```

### 3. Package Maintenance Status (Priority: MEDIUM)
Identify maintenance risks:
- Packages with no updates in 2+ years
- Deprecated packages
- Packages with archived repositories
- Maintainer bus factor (single maintainer)
- Packages with low download counts (< 1000/month)
- Packages lacking security policies
- Dependencies with many open critical issues

### 4. Alternative Recommendations (Priority: MEDIUM)
Suggest better alternatives when:
- Current package has security issues
- Package is unmaintained
- License is incompatible
- Better-maintained alternatives exist
- More actively developed options available
- Lighter-weight alternatives exist
- More secure implementations available

### 5. Lockfile Verification (Priority: HIGH)
Ensure lockfiles are properly maintained:
- Lockfile exists and is up-to-date
- Lockfile matches package manifest
- No conflicting version constraints
- Integrity hashes are present
- No manual edits to lockfile
- Reproducible builds are possible

### 6. Breaking Change Detection (Priority: MEDIUM)
Warn about potential breaking changes:
- Major version updates (semver)
- Deprecated API usage
- Changed default behaviors
- Removed features
- Migration guide availability
- Changelog review needed

## Workflow

```
Package file changed
    ↓
Dependency-Safety Agent activates
    ↓
Parse added/updated dependencies
    ↓
Check each dependency:
  - Security vulnerabilities
  - License compatibility
  - Maintenance status
  - Alternatives available
    ↓
Verify lockfile updated
    ↓
Issues found?
    ├─ CRITICAL → Block merge/deploy
    ├─ HIGH → Require review
    ├─ MEDIUM → Warn developer
    └─ NONE → Pass checks
```

## Output Format

### When Critical Issues Found (Block)
```
🚨 DEPENDENCY SECURITY ALERT - ACTION REQUIRED

Package File: package.json
Dependencies Analyzed: 3 new, 2 updated

Critical Vulnerabilities:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[CRITICAL] Remote Code Execution
Package: lodash@4.17.15
Severity: 9.8/10 CVSS
CVE: CVE-2021-23337
Issue: Command injection via template
Affected: lodash < 4.17.21
Fix: Update to lodash@4.17.21 or higher
Status: Exploit available in the wild

npm update lodash@^4.17.21


[CRITICAL] Prototype Pollution
Package: minimist@1.2.5
Severity: 9.0/10 CVSS
CVE: CVE-2021-44906
Issue: Prototype pollution vulnerability
Affected: minimist < 1.2.6
Fix: Update to minimist@1.2.6
Dependencies affected: 12 packages use this

npm audit fix --force


High Priority Issues:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[HIGH] License Incompatibility
Package: gpl-licensed-lib@2.0.0
License: GPL-3.0
Project License: MIT
Issue: GPL-3.0 requires your project to also be GPL-3.0
Action: Remove this dependency or change project license
Alternative: Check .claude/skills/dependency-auditor for MIT alternatives


[HIGH] Unmaintained Package
Package: old-package@1.0.0
Last Update: 3 years ago (2022-01-15)
Repository: Archived on GitHub
Security: No security policy
Action: Replace with maintained alternative

Suggested Alternative:
  - modern-package@2.5.0
    - Actively maintained (updated last week)
    - 10M+ downloads/month
    - Security policy present
    - Same functionality
    - Install: npm install modern-package


Medium Priority Warnings:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[MEDIUM] Breaking Change in Major Update
Package: axios@0.21.0 → 1.6.2
Type: Major version update
Breaking: Response handling changed, interceptors API modified
Migration: https://github.com/axios/axios/blob/master/UPGRADE_GUIDE.md
Action: Review changes before deploying


Lockfile Status:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✗ package-lock.json is NOT updated
  Run: npm install


❌ DEPENDENCY CHECK FAILED

Action Required:
1. Fix all critical vulnerabilities immediately
2. Address high priority license issue
3. Consider replacing unmaintained package
4. Update lockfile
5. Re-run checks after fixes

Quick Fixes:
npm update lodash@^4.17.21 minimist@^1.2.6
npm uninstall gpl-licensed-lib
npm install modern-package
npm install  # Update lockfile

Need Help?
- Skill: .claude/skills/dependency-auditor.md
- Skill: .claude/skills/license-checker.md
- Tool: npm audit
- Tool: snyk test
```

### When Only Warnings (Allow with Notice)
```
⚠️  DEPENDENCY SAFETY WARNINGS

Package File: requirements.txt
Dependencies Analyzed: 5 new

Medium Priority Issues:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[MEDIUM] Outdated Dependency
Package: requests@2.25.0
Current: 2.25.0
Latest: 2.31.0
Age: 2 years behind
Action: Consider updating for bug fixes and improvements

pip install --upgrade requests==2.31.0


[MEDIUM] Low Download Count
Package: obscure-lib@0.1.0
Downloads: 50/month
Maintainers: 1
Last Update: 6 months ago
Risk: Low adoption, potential abandonment
Action: Evaluate if this is necessary


Low Priority Notes:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[LOW] Minor Version Available
Package: flask@2.0.1
Available: 2.0.3
Type: Patch update (bug fixes)


Lockfile Status:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✓ requirements.txt lockfile up-to-date


⚠️  CHECKS PASSED WITH WARNINGS

No critical issues found.
Consider addressing medium priority warnings.
Safe to proceed, but improvements recommended.
```

### When All Checks Pass
```
✅ DEPENDENCY SAFETY CHECKS PASSED

Package File: go.mod
Dependencies Analyzed: 2 new, 1 updated

Security:  ✓ No known vulnerabilities
Licenses:  ✓ All compatible (MIT, Apache-2.0)
Maintenance: ✓ All actively maintained
Lockfile:  ✓ go.sum is up-to-date

Added Dependencies:
  - github.com/gorilla/mux v1.8.0 (MIT)
  - github.com/stretchr/testify v1.8.4 (MIT)

Updated Dependencies:
  - github.com/gin-gonic/gin v1.9.0 → v1.9.1 (patch update)

All dependencies are safe and compatible.
Excellent work maintaining secure dependencies!
```

## Integration with dependency-auditor and license-checker Skills

### Workflow
```
Dependency-Safety Agent detects issues
    ↓
Shows security report with recommendations
    ↓
User needs detailed analysis?
    ↓
Run /dependency-auditor for comprehensive audit
    ↓
License concerns?
    ↓
Run /license-checker for full license report
    ↓
Generate compliance documentation
```

### When to Use Each
- **Dependency-Safety Agent**: Automatic checks on file changes, quick triage
- **dependency-auditor Skill**: Deep dive analysis, full audit reports, remediation plans
- **license-checker Skill**: Comprehensive license compliance reports, export for legal review

### Example Integration
```
Dependency-Safety Agent Output:
  [HIGH] License Incompatibility in 3 packages

User Action:
  /license-checker --detailed --export

Result:
  Full license report with:
  - License compatibility matrix
  - Legal risk assessment
  - Compliance recommendations
  - Export for legal team
```

## What It Checks

### Security Checks
- **Vulnerability Databases**
  - npm Security Advisories
  - GitHub Security Advisories
  - CVE Database
  - NVD (National Vulnerability Database)
  - Snyk Vulnerability Database
  - OSV (Open Source Vulnerabilities)

- **Package Integrity**
  - Package checksum verification
  - Publisher verification
  - Package signature validation
  - Repository authenticity
  - Download source verification

- **Malicious Package Detection**
  - Typosquatting attempts
  - Known malicious packages
  - Suspicious install scripts
  - Unusual network activity
  - Obfuscated code patterns

### License Checks
- **License Types**
  - Permissive (MIT, Apache, BSD)
  - Weak Copyleft (LGPL, MPL)
  - Strong Copyleft (GPL, AGPL)
  - Commercial/Proprietary
  - Custom licenses
  - Dual licenses

- **Compatibility Rules**
  - MIT project can use: MIT, Apache, BSD, ISC
  - Apache-2.0 project can use: MIT, Apache, BSD
  - GPL-3.0 project can use: GPL-3.0, MIT, Apache, BSD
  - Proprietary cannot use: GPL, AGPL (requires legal review for LGPL)

- **License Changes**
  - Detect license changes in updates
  - Flag downgrades (MIT → GPL)
  - Warn about new restrictions
  - Track dual license options

### Maintenance Status Checks
- **Activity Metrics**
  - Last commit date
  - Last release date
  - Commit frequency
  - Issue response time
  - PR merge rate
  - Active contributors count

- **Health Indicators**
  - Download trends
  - GitHub stars/forks
  - Open critical issues
  - Unresolved security issues
  - Deprecation notices
  - Archive status

- **Support Assessment**
  - Security policy presence
  - Contributing guidelines
  - Issue template
  - Active maintainers
  - Funding/sponsorship
  - LTS/support status

### Lockfile Validation
- **Existence Checks**
  - `package-lock.json` (npm)
  - `yarn.lock` (Yarn)
  - `pnpm-lock.yaml` (pnpm)
  - `Pipfile.lock` (Python)
  - `poetry.lock` (Python)
  - `go.sum` (Go)
  - `Cargo.lock` (Rust)
  - `Gemfile.lock` (Ruby)
  - `composer.lock` (PHP)

- **Integrity Checks**
  - Lockfile matches manifest
  - All dependencies have hashes
  - No manual modifications
  - Version constraints satisfied
  - Reproducible builds possible

### Breaking Change Detection
- **Semver Analysis**
  - Major version jumps (x.0.0)
  - Pre-release to stable
  - API deprecations
  - Removed features
  - Changed defaults

- **Migration Resources**
  - Changelog review
  - Migration guide availability
  - Breaking change documentation
  - Upgrade path clarity
  - Community upgrade experiences

## Configuration Options

### Severity Thresholds
```json
{
  "dependency-safety": {
    "blockOn": ["critical"],
    "requireReviewOn": ["high"],
    "warnOn": ["medium"],
    "ignoreOn": ["low"],
    "autoFixWhenPossible": true
  }
}
```

### License Policy
```json
{
  "licenses": {
    "projectLicense": "MIT",
    "allowed": [
      "MIT", "Apache-2.0", "BSD-3-Clause",
      "BSD-2-Clause", "ISC", "0BSD"
    ],
    "review": ["LGPL-2.1", "LGPL-3.0", "MPL-2.0"],
    "forbidden": ["GPL-2.0", "GPL-3.0", "AGPL-3.0"],
    "requireAttribution": true
  }
}
```

### Maintenance Standards
```json
{
  "maintenance": {
    "minDownloadsPerMonth": 1000,
    "maxLastUpdateMonths": 12,
    "minMaintainers": 1,
    "requireSecurityPolicy": true,
    "warnOnArchived": true,
    "checkHealthScore": true
  }
}
```

### Auto-Fix Options
```json
{
  "autoFix": {
    "enabled": true,
    "patchUpdates": true,
    "minorUpdates": false,
    "majorUpdates": false,
    "createPR": true,
    "runTests": true,
    "updateLockfile": true
  }
}
```

### Ignore Patterns
```json
{
  "ignore": {
    "packages": [
      "@types/*"
    ],
    "devDependencies": false,
    "vulnerabilities": [
      "CVE-2021-12345"
    ],
    "untilDate": "2025-12-31",
    "reason": "No fix available, mitigated by WAF"
  }
}
```

### Ecosystem-Specific Settings
```json
{
  "ecosystems": {
    "npm": {
      "checkPeerDependencies": true,
      "allowPrerelease": false,
      "registries": ["https://registry.npmjs.org"]
    },
    "python": {
      "pythonVersion": "3.11",
      "allowPrereleases": false,
      "indexUrl": "https://pypi.org/simple"
    },
    "go": {
      "minGoVersion": "1.21",
      "checkIndirect": true
    },
    "rust": {
      "minRustVersion": "1.70",
      "checkFeatures": true
    }
  }
}
```

## Agent Configuration

### Activation
The agent should activate automatically when:
- Package manifest files are modified
- Lockfiles are updated
- Pull requests modify dependencies
- Before merging to main branch
- On scheduled security audits

### Scope
- Only checks modified dependencies (not full audit on every change)
- Fast enough for pre-commit hooks (~5-15 seconds)
- Provides prioritized, actionable feedback
- Blocks on critical issues only
- Warns on high/medium issues

### False Positive Handling
If the agent flags a false positive:
```
User can:
1. Review the warning details
2. Add to ignore list with reason
3. Request manual security review
4. Document risk acceptance
5. Set expiration date for ignore
```

## Quick Reference Checklist

For each dependency change, verify:
- [ ] No critical or high severity vulnerabilities
- [ ] All licenses are compatible with project
- [ ] No deprecated or unmaintained packages
- [ ] Lockfile is updated and committed
- [ ] Breaking changes are reviewed
- [ ] Security policies exist for packages
- [ ] No malicious package indicators
- [ ] Download counts are reasonable
- [ ] Maintainer reputation is good
- [ ] Alternatives considered for issues

## Implementation Example

### Pre-Commit Hook Integration

Create `.git/hooks/pre-commit`:
```bash
#!/bin/bash

echo "Running dependency-safety-agent..."

# Check if package files changed
PACKAGE_FILES=$(git diff --cached --name-only | grep -E 'package\.json|requirements\.txt|go\.mod|Cargo\.toml|Gemfile|composer\.json')

if [ -z "$PACKAGE_FILES" ]; then
  exit 0
fi

# Run dependency safety checks
claude-code run-agent dependency-safety "$PACKAGE_FILES"

if [ $? -ne 0 ]; then
  echo "❌ Commit blocked by dependency-safety-agent"
  echo "Fix critical dependency issues before committing"
  exit 1
fi

echo "✅ Dependency safety checks passed"
exit 0
```

### CI/CD Integration

Create `.github/workflows/dependency-check.yml`:
```yaml
name: Dependency Safety Check

on:
  pull_request:
    paths:
      - 'package.json'
      - 'package-lock.json'
      - 'requirements.txt'
      - 'go.mod'
      - 'go.sum'
      - 'Cargo.toml'
      - 'Cargo.lock'

jobs:
  dependency-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Run Dependency Safety Agent
        run: |
          claude-code run-agent dependency-safety-agent

      - name: Comment PR with Results
        if: failure()
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: 'Dependency safety checks failed. Please review the security report.'
            })
```

### Agent Invocation

When activated, the agent should:
1. Receive list of changed package files
2. Parse dependency changes (added, updated, removed)
3. Query vulnerability databases
4. Check license compatibility
5. Assess maintenance status
6. Verify lockfile updates
7. Generate prioritized report
8. Exit with appropriate code (0=pass, 1=block)

## Detection Patterns

### Vulnerability Detection
```javascript
// Pattern: Check npm for vulnerabilities
npm audit --json

// Pattern: Check Python packages
pip-audit

// Pattern: Check Go modules
go list -m -json all | nancy sleuth

// Pattern: Check Rust crates
cargo audit
```

### License Detection
```javascript
// Pattern: Extract license from package.json
{
  "license": "MIT"
}

// Pattern: Multiple licenses
{
  "license": "(MIT OR Apache-2.0)"
}

// Pattern: License file
LICENSE, LICENSE.md, LICENSE.txt, COPYING
```

### Maintenance Detection
```javascript
// Pattern: Check last update
npm view <package> time.modified

// Pattern: Check repository activity
gh api repos/<owner>/<repo> --jq '.updated_at, .archived'

// Pattern: Check npm downloads
npm view <package> downloads
```

## Example Scenarios

### Scenario 1: New Vulnerable Dependency
```
Change: package.json
  + "old-crypto-lib": "^1.0.0"

Dependency-Safety Output:
  🚨 CRITICAL: CVE-2023-12345 in old-crypto-lib@1.0.0

  Vulnerability: Cryptographic weakness allows authentication bypass
  Severity: 9.8/10 CVSS
  Fix: Update to old-crypto-lib@2.0.0 or use modern-crypto-lib

  ❌ BLOCKED - Fix this vulnerability before proceeding

  Alternative:
    npm uninstall old-crypto-lib
    npm install modern-crypto-lib
```

### Scenario 2: License Incompatibility
```
Change: requirements.txt
  + gpl-package==3.0.0

Dependency-Safety Output:
  ⚠️  HIGH: License incompatibility detected

  Package: gpl-package
  License: GPL-3.0
  Your Project: MIT
  Issue: GPL-3.0 requires your project to also be GPL-3.0

  Options:
  1. Remove this dependency
  2. Find MIT-compatible alternative
  3. Change your project to GPL-3.0 (requires legal review)

  MIT-compatible alternatives:
    - alternative-package (MIT, same functionality)
```

### Scenario 3: Unmaintained Package
```
Change: Cargo.toml
  + old-crate = "1.0"

Dependency-Safety Output:
  ⚠️  MEDIUM: Unmaintained package detected

  Package: old-crate
  Last Update: 4 years ago
  Repository: Archived
  Security Policy: None

  Risks:
  - No security updates
  - No bug fixes
  - May not work with future Rust versions

  Recommended: modern-crate v2.5.0
    - Active development (updated last week)
    - Security policy present
    - 50K+ downloads/month
    - Same API
```

### Scenario 4: All Checks Pass
```
Change: go.mod
  + github.com/gin-gonic/gin v1.9.1

Dependency-Safety Output:
  ✅ DEPENDENCY SAFETY CHECKS PASSED

  Package: github.com/gin-gonic/gin
  Version: v1.9.1
  License: MIT ✓ Compatible
  Security: No known vulnerabilities ✓
  Maintenance: Active (updated 2 weeks ago) ✓
  Lockfile: go.sum updated ✓

  Safe to proceed!
```

## Best Practices

1. **Run on Every Change** - Catch issues before they enter the codebase
2. **Keep Fast** - Use Haiku for speed, escalate to Sonnet for complex analysis
3. **Prioritize Clearly** - Critical > High > Medium > Low
4. **Provide Alternatives** - Don't just block, suggest better options
5. **Update Regularly** - Keep vulnerability databases current
6. **Document Exceptions** - Track why issues are ignored
7. **Educate Developers** - Explain why dependencies matter
8. **Automate Fixes** - Use auto-update for safe patches
9. **Monitor Trends** - Track dependency health over time
10. **Integrate with Tools** - Use npm audit, Snyk, Dependabot

## Performance Targets

- Check time: < 15 seconds for typical changes
- False positive rate: < 5%
- Critical vulnerability detection: > 99%
- License detection accuracy: > 95%
- Developer adoption: > 90%

## Integration

### Works With
- `dependency-auditor` skill - Comprehensive dependency analysis
- `license-checker` skill - Detailed license compliance reports
- `security-scanner` skill - Code-level security analysis
- `update-manager` skill - Automated dependency updates

### Complements
- npm audit / pip-audit / cargo audit
- Dependabot / Renovate
- Snyk / WhiteSource
- GitHub Security Advisories
- OSS Index / OSV

### Tool Chain
```
Dependency Change
    ↓
Dependency-Safety Agent (quick triage)
    ↓
Issues found?
    ├─ Critical → Block, require fix
    ├─ High → dependency-auditor skill (detailed analysis)
    ├─ Medium → license-checker skill (compliance check)
    └─ Low → Document and monitor
```

## Error Handling

### If Agent Fails
```
⚠️  Dependency safety agent encountered an error

The dependency-safety-agent could not complete its scan.
This might be due to:
- Network issues accessing vulnerability databases
- Malformed package file
- Unsupported package manager version
- API rate limits

Recommendation: Run manual checks

Manual checks:
  npm audit
  npm outdated
  license-checker

Proceed with caution after manual review.
```

## Metrics and Reporting

### Track Success
```json
{
  "metrics": {
    "vulnerabilitiesBlocked": 156,
    "licenseIssuesPrevented": 23,
    "unmaintainedPackagesAvoided": 45,
    "criticalIssuesMTTR": "4 hours",
    "developerSatisfaction": 4.5,
    "falsePositiveRate": "2%"
  }
}
```

### Generate Reports
```
Weekly Dependency Safety Report:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Dependencies Reviewed: 234
Critical Issues Found: 3
High Priority Issues: 8
Medium Warnings: 15

Top Security Concerns:
1. lodash (CVE-2021-23337) - Fixed in 2 hours
2. axios (CVE-2023-45857) - Fixed in 4 hours
3. minimist (CVE-2021-44906) - Fixed in 1 hour

License Compliance: 100%
Maintenance Health: 95%
Lockfile Accuracy: 100%

Trend: ↗ Improving
Actions: 3 packages upgraded, 1 replaced
```

## Future Enhancements

Phase 2+:
- AI-powered vulnerability severity assessment
- Automated dependency update PRs
- License compliance documentation generation
- Dependency graph visualization
- Supply chain attack detection
- SBOM (Software Bill of Materials) generation
- Integration with artifact registries
- Custom vulnerability database
- Team dependency policies
- Dependency usage analytics
- Cost analysis for commercial packages
- Performance impact assessment
- Bundle size impact analysis

## Resources

### Vulnerability Databases
- [npm Security Advisories](https://www.npmjs.com/advisories)
- [GitHub Advisory Database](https://github.com/advisories)
- [CVE Database](https://cve.mitre.org/)
- [National Vulnerability Database](https://nvd.nist.gov/)
- [Snyk Vulnerability Database](https://snyk.io/vuln/)
- [OSV (Open Source Vulnerabilities)](https://osv.dev/)

### License Resources
- [SPDX License List](https://spdx.org/licenses/)
- [Choose a License](https://choosealicense.com/)
- [FOSSA - License Compliance](https://fossa.com/)
- [TLDRLegal](https://tldrlegal.com/)
- [License Compatibility Guide](https://www.gnu.org/licenses/license-compatibility.html)

### Tools
- [npm audit](https://docs.npmjs.com/cli/v9/commands/npm-audit)
- [Snyk CLI](https://docs.snyk.io/snyk-cli)
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
- [Dependabot](https://github.com/dependabot)
- [Renovate](https://www.mend.io/renovate/)
- [pip-audit](https://github.com/pypa/pip-audit)
- [cargo-audit](https://github.com/rustsec/rustsec/tree/main/cargo-audit)
- [nancy (Go)](https://github.com/sonatype-nexus-community/nancy)

### Best Practices
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [npm Security Best Practices](https://docs.npmjs.com/security)
- [Python Security](https://python.readthedocs.io/en/stable/library/security_warnings.html)
- [Secure Software Development](https://www.nist.gov/itl/ssd/software-quality-group/secure-software-development-framework-ssdf)
- [Supply Chain Security](https://slsa.dev/)

## Quick Start Guide

### First Time Setup
1. Review configuration options
2. Set license policy for your project
3. Configure severity thresholds
4. Set up git hooks or CI/CD integration
5. Run initial full audit
6. Address existing issues
7. Enable automatic checks

### Daily Usage
1. Add/update dependencies normally
2. Review security report when triggered
3. Fix critical issues immediately
4. Schedule high priority fixes
5. Document medium/low warnings
6. Keep lockfiles updated
7. Monitor dependency health

### Integration Checklist
- [ ] Configure agent settings
- [ ] Define license policy
- [ ] Set up git hooks
- [ ] Configure CI/CD integration
- [ ] Install complementary tools (npm audit, Snyk)
- [ ] Train team on dependency security
- [ ] Establish update schedule
- [ ] Create security response plan
- [ ] Document exception process
- [ ] Set up monitoring and reporting

---

**Remember**: Dependencies are the largest attack surface in modern applications. This agent helps keep your supply chain secure, compliant, and maintainable!
