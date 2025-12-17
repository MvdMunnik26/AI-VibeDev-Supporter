# Starting New Projects Checklist

This checklist ensures you set up new projects with all the best practices and tools from this AI-dev-setup framework.

---

## Pre-Project Setup

### 1. Environment Preparation
- [ ] Claude Code installed and configured
- [ ] All MCP servers installed (10 total)
- [ ] Environment variables configured (.env from .env.example)
- [ ] Git configured (name, email, GPG signing optional)
- [ ] Node.js/Python/Java/Go installed (as needed)

### 2. Repository Initialization
- [ ] Create new repository (GitHub, GitLab, etc.)
- [ ] Initialize with README.md
- [ ] Add LICENSE file
- [ ] Create .gitignore (use templates from this project)
- [ ] Set up branch protection rules

---

## Phase 1: Foundation (Security First)

### Security Setup
- [ ] Copy `.gitignore` template
- [ ] Create `.env.example` with all required variables
- [ ] Set up `.env` locally (never commit)
- [ ] Run `security-scanner` on initial code
- [ ] Run `env-validator` to ensure no secrets in code
- [ ] Enable `security-first-agent` for pre-commit checks

### Git Workflow
- [ ] Set up branch naming convention (feature/, fix/, hotfix/)
- [ ] Configure commit message format (conventional commits)
- [ ] Use `git-workflow-helper` for guidance
- [ ] Set up pre-commit hooks

### Skills to Use
- ✅ security-scanner
- ✅ env-validator
- ✅ git-workflow-helper

### Agent to Enable
- ✅ security-first-agent (Haiku)

---

## Phase 2: Quality (Documentation & Testing)

### Code Quality
- [ ] Run `code-reviewer` on existing code
- [ ] Set up linting (ESLint, Prettier, etc.)
- [ ] Configure code formatter
- [ ] Run `pre-commit-reviewer` before major commits

### Documentation
- [ ] Generate README.md using `documentation-generator`
- [ ] Create API documentation if applicable
- [ ] Add inline code comments for complex logic
- [ ] Set up `documentation-guardian` to monitor updates
- [ ] Create CONTRIBUTING.md
- [ ] Create CHANGELOG.md

### Testing
- [ ] Use `test-generator` to create initial test suite
- [ ] Set up testing framework (Jest, PyTest, JUnit, etc.)
- [ ] Aim for 80%+ test coverage
- [ ] Add integration tests for critical flows
- [ ] Add E2E tests for user workflows

### Skills to Use
- ✅ code-reviewer
- ✅ documentation-generator
- ✅ test-generator

### Agents to Enable
- ✅ pre-commit-reviewer (Sonnet)
- ✅ documentation-guardian (Haiku)

---

## Phase 3: Deployment (CI/CD & Dependencies)

### CI/CD Pipeline
- [ ] Use `ci-cd-setup` to create pipeline
- [ ] Configure build stage
- [ ] Configure test stage
- [ ] Configure security scanning stage
- [ ] Configure deployment stage
- [ ] Set up multi-environment deploys (dev, staging, prod)
- [ ] Configure secrets in CI/CD platform
- [ ] Test deployment to staging

### Dependency Management
- [ ] Run `dependency-auditor` on all dependencies
- [ ] Fix critical and high severity vulnerabilities
- [ ] Use `license-checker` to ensure license compliance
- [ ] Enable `dependency-safety-agent` for automatic checks
- [ ] Set up Dependabot or Renovate for updates
- [ ] Pin dependency versions in lockfiles

### Pull Request Workflow
- [ ] Create PR template (.github/pull_request_template.md)
- [ ] Use `github-pr-assistant` to create professional PRs
- [ ] Configure required reviewers
- [ ] Set up CI/CD checks for PRs

### Skills to Use
- ✅ ci-cd-setup
- ✅ dependency-auditor
- ✅ license-checker

### Agents to Enable
- ✅ dependency-safety-agent (Haiku)
- ✅ github-pr-assistant (Sonnet)

---

## Phase 4: Polish (Accessibility & Final Touches)

### Accessibility (Frontend Projects)
- [ ] Run `accessibility-checker` on all pages/components
- [ ] Fix Level A issues (critical)
- [ ] Fix Level AA issues (important)
- [ ] Test with keyboard navigation
- [ ] Test with screen reader (NVDA, JAWS, VoiceOver)
- [ ] Check color contrast
- [ ] Add ARIA labels where needed
- [ ] Test with zoom at 200%
- [ ] Add captions to videos
- [ ] Test form accessibility

### Final Review
- [ ] Review all documentation is up-to-date
- [ ] Verify all tests pass
- [ ] Run full security audit
- [ ] Check license compliance
- [ ] Review CI/CD pipeline works end-to-end
- [ ] Verify deployment process
- [ ] Test rollback procedures
- [ ] Review monitoring and alerting
- [ ] Check error logging is set up

### Skills to Use
- ✅ accessibility-checker

---

## MCP Servers to Enable

### Phase 1 MCPs
- [ ] `@modelcontextprotocol/server-filesystem` - File access
- [ ] `@modelcontextprotocol/server-github` - GitHub integration
- [ ] `@modelcontextprotocol/server-brave-search` - Documentation search

### Phase 2 MCPs
- [ ] `@modelcontextprotocol/server-postgres` - Database access (if applicable)
- [ ] `@modelcontextprotocol/server-memory` - Project context
- [ ] `mcp-server-git` - Advanced git operations

### Phase 3 MCPs
- [ ] `mcp-server-docker` - Container management
- [ ] `mcp-server-linter` - Code linting
- [ ] `mcp-server-snyk` - Security scanning
- [ ] `mcp-server-env-validator` - Environment validation

---

## Project-Specific Configuration

### Environment Variables Template

Create your `.env.example`:

```bash
# Database
DATABASE_URL=postgresql://user:password@host:port/database

# API Keys
API_KEY=your_api_key_here
API_SECRET=your_api_secret_here

# Authentication
JWT_SECRET=your_jwt_secret
SESSION_SECRET=your_session_secret

# External Services
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=user@example.com
SMTP_PASSWORD=password

# Environment
NODE_ENV=development
PORT=3000
DEBUG=false

# Feature Flags
FEATURE_NEW_UI=false
```

### CI/CD Configuration

Choose your platform and use `ci-cd-setup`:

**GitHub Actions:** `.github/workflows/ci.yml`
**GitLab CI:** `.gitlab-ci.yml`
**CircleCI:** `.circleci/config.yml`

---

## Recommended Git Hooks

### Pre-commit
```bash
#!/bin/bash
# Run security checks
security-first-agent

# Run linter
npm run lint

# Run tests
npm test
```

### Pre-push
```bash
#!/bin/bash
# Run full test suite
npm run test:all

# Run security audit
npm audit

# Check for secrets
env-validator
```

---

## Documentation Checklist

Your project should have:

- [ ] **README.md** with:
  - [ ] Project description
  - [ ] Installation instructions
  - [ ] Configuration guide
  - [ ] Usage examples
  - [ ] API documentation (if applicable)
  - [ ] Contributing guidelines
  - [ ] License

- [ ] **CONTRIBUTING.md** with:
  - [ ] Code of conduct
  - [ ] Development setup
  - [ ] Coding standards
  - [ ] PR process
  - [ ] Testing requirements

- [ ] **CHANGELOG.md** with:
  - [ ] Version history
  - [ ] Release notes
  - [ ] Breaking changes

- [ ] **LICENSE** file

- [ ] **API.md** (if applicable) with:
  - [ ] Endpoint documentation
  - [ ] Request/response examples
  - [ ] Authentication
  - [ ] Error codes

---

## Testing Checklist

- [ ] **Unit Tests**
  - [ ] All functions/methods tested
  - [ ] Edge cases covered
  - [ ] Error conditions tested
  - [ ] Mocks used appropriately

- [ ] **Integration Tests**
  - [ ] API endpoints tested
  - [ ] Database operations tested
  - [ ] External service integrations tested

- [ ] **E2E Tests**
  - [ ] Critical user flows tested
  - [ ] Happy path tested
  - [ ] Error scenarios tested

- [ ] **Performance Tests** (if applicable)
  - [ ] Load testing
  - [ ] Stress testing
  - [ ] Benchmark tests

- [ ] **Security Tests**
  - [ ] Vulnerability scanning
  - [ ] Penetration testing (if applicable)
  - [ ] OWASP Top 10 checked

---

## Deployment Checklist

### Pre-Deployment
- [ ] All tests passing
- [ ] No critical vulnerabilities
- [ ] Documentation updated
- [ ] Changelog updated
- [ ] Version bumped (semantic versioning)
- [ ] Database migrations prepared (if applicable)
- [ ] Backup strategy in place

### Deployment
- [ ] Deploy to staging first
- [ ] Smoke tests on staging
- [ ] Monitor logs and metrics
- [ ] Deploy to production
- [ ] Run post-deployment smoke tests
- [ ] Monitor for errors

### Post-Deployment
- [ ] Verify application is running
- [ ] Check logs for errors
- [ ] Monitor performance metrics
- [ ] Verify database migrations (if applicable)
- [ ] Test rollback procedure
- [ ] Update status page (if applicable)

---

## Monitoring & Maintenance

### Set Up
- [ ] Error tracking (Sentry, Rollbar, etc.)
- [ ] Application monitoring (DataDog, New Relic, etc.)
- [ ] Uptime monitoring (UptimeRobot, Pingdom, etc.)
- [ ] Log aggregation (CloudWatch, Splunk, etc.)
- [ ] Alerting configured

### Ongoing
- [ ] Regular dependency updates (weekly/monthly)
- [ ] Security patches applied promptly
- [ ] Log review (daily/weekly)
- [ ] Performance monitoring
- [ ] Backup verification (weekly)

---

## Team Collaboration

### Setup
- [ ] All team members have access
- [ ] MCP servers configured for team
- [ ] Shared coding standards documented
- [ ] PR review process established
- [ ] Communication channels set up

### Ongoing
- [ ] Regular code reviews
- [ ] Pair programming sessions
- [ ] Architecture decision records (ADRs)
- [ ] Knowledge sharing sessions
- [ ] Retrospectives

---

## Quick Start Command

```bash
# Initialize new project with all best practices
git clone <your-repo>
cd <your-repo>

# Copy configuration from AI-dev-setup
cp <ai-dev-setup>/.gitignore .
cp <ai-dev-setup>/.env.example .
cp <ai-dev-setup>/CONTRIBUTING.md .

# Set up environment
cp .env.example .env
# Edit .env with your values

# Install dependencies
npm install  # or pip install -r requirements.txt, etc.

# Set up pre-commit hooks
# (Use git-workflow-helper for guidance)

# Run initial checks
npm run lint
npm test
npm audit

# Ready to develop!
```

---

## Troubleshooting

### Common Issues

**Issue:** MCP servers not connecting
- Restart Claude Desktop
- Check `claude_desktop_config.json` syntax
- Verify environment variables are set
- Check MCP server logs

**Issue:** Tests failing in CI but passing locally
- Check environment differences
- Verify dependencies are installed
- Check for timezone issues
- Review test isolation

**Issue:** Deployment failing
- Check CI/CD logs
- Verify secrets are configured
- Check for breaking changes
- Review rollback procedures

---

## Resources

- **This Framework:** All skills and agents in `.claude/`
- **Setup Guides:** `SETUP.md`, `MCP_SETUP_PHASE2.md`, `MCP_SETUP_PHASE3.md`
- **Examples:** Phase completion summaries show real usage
- **Documentation:** All skills have detailed examples

---

## Final Notes

- **Security First:** Always run security checks before committing
- **Test Everything:** Automated testing saves time and catches bugs
- **Document As You Go:** Use documentation-guardian to stay current
- **Review Regularly:** Use code-reviewer and pre-commit-reviewer
- **Deploy with Confidence:** Automated pipelines reduce errors
- **Monitor Always:** Proactive monitoring prevents issues

---

**Remember:** The goal is not perfection on day one, but continuous improvement through automation and best practices!

✅ Use this checklist for every new project
✅ Adapt it to your specific needs
✅ Keep it updated as your workflow evolves
