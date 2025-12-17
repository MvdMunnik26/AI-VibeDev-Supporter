# GitHub PR Assistant Agent

## Overview
A comprehensive, intelligent agent that assists in creating high-quality pull requests by analyzing all changes in a branch, writing thorough PR descriptions, creating testing checklists, and ensuring PRs follow best practices. Uses the Sonnet model for deep analysis and comprehensive understanding of code changes.

**Think of it as having an experienced tech lead review your branch and write a professional PR description for you.**

## Trigger Conditions
- When creating a new pull request
- Before pushing a feature branch for review
- When requested explicitly for PR creation
- When finalizing a feature/fix and preparing for review
- For major refactoring or breaking changes
- On-demand via manual invocation

**Note:** This agent is specifically for pull request creation and should be used when you're ready to submit your work for review.

## Model
**Sonnet** - Powerful model for comprehensive code analysis and articulate PR writing

### Why Sonnet?
| Capability | Benefit |
|-----------|---------|
| **Deep Analysis** | Understands full context of changes across multiple commits |
| **Articulate Writing** | Creates clear, professional PR descriptions |
| **Pattern Recognition** | Identifies breaking changes, deprecations, migrations |
| **Context Awareness** | Links related issues, suggests appropriate reviewers |
| **Thoroughness** | Analyzes impact across entire codebase |
| **Intelligence** | Creates meaningful testing checklists |

## Responsibilities

### 1. Branch Analysis (Priority: CRITICAL)

#### Comprehensive Change Review
- Analyze all commits in the branch (from divergence point)
- Understand the purpose and scope of changes
- Identify the type of change (feature, fix, refactor, etc.)
- Detect breaking changes or API modifications
- Review cross-cutting concerns
- Understand data flow and business logic changes

**Example Analysis:**
```
Branch: feature/user-authentication
Base: main
Commits: 12 commits
Files Changed: 23 files (+847, -234 lines)
Time Range: 2025-11-01 to 2025-11-08

Key Changes Detected:
- New feature: JWT-based authentication system
- Breaking Change: Modified User model schema
- Migration Required: Added auth_token column
- New Dependencies: jsonwebtoken, bcrypt
- Security Enhancement: Password hashing
- API Changes: New /auth endpoints
- Tests Added: 45 new test cases
- Documentation: Updated API docs
```

### 2. PR Description Generation (Priority: CRITICAL)

#### Structure and Content
- Write clear, concise summary (2-3 sentences)
- Detail what changed and why
- Explain the technical approach
- List specific changes by category
- Include code examples for complex changes
- Link to related issues and documentation
- Note breaking changes prominently
- Provide upgrade/migration instructions

**Example PR Description:**
```markdown
## Summary
Implements comprehensive JWT-based authentication system to replace the previous session-based approach. This change improves security, enables stateless authentication, and provides better support for mobile clients and third-party integrations.

## What Changed
This PR introduces a complete authentication overhaul:

### Authentication System
- **JWT Tokens**: Implemented JWT-based authentication with access and refresh tokens
- **Token Lifecycle**: Access tokens expire in 15 minutes, refresh tokens in 7 days
- **Secure Storage**: Tokens stored in httpOnly cookies with secure flag
- **Password Security**: Migrated to bcrypt with salt rounds of 12

### API Changes
- `POST /api/auth/login` - New endpoint for user login
- `POST /api/auth/register` - New endpoint for user registration
- `POST /api/auth/refresh` - Token refresh endpoint
- `POST /api/auth/logout` - Logout with token invalidation
- `GET /api/auth/me` - Get current user profile

### Database Changes
- Added `auth_tokens` table for refresh token management
- Added `password_hash` column to `users` table
- Removed `session_id` column (breaking change)
- Added migration script: `migrations/20251108_add_auth_system.sql`

### Middleware
- `authMiddleware.js` - JWT verification middleware
- `rateLimitMiddleware.js` - Rate limiting for auth endpoints

### Security Enhancements
- Password strength validation (min 12 chars, special chars required)
- Rate limiting on login attempts (5 attempts per 15 minutes)
- Token blacklisting for logout
- CSRF protection on auth endpoints

## Why This Change?
1. **Security**: JWT provides better security than session-based auth
2. **Scalability**: Stateless authentication scales horizontally
3. **Mobile Support**: Better suited for mobile apps and SPAs
4. **Third-Party**: Enables OAuth and third-party integrations
5. **Performance**: Reduces database queries for auth checks

## Technical Approach

### Token Flow
```javascript
// Login
User credentials → Validate → Generate tokens → Set cookies → Return user

// Protected Request
Request → Extract token → Verify JWT → Decode user → Continue

// Token Refresh
Refresh token → Validate → Check blacklist → Generate new access token
```

### Key Design Decisions
- **HttpOnly Cookies**: Prevents XSS attacks on tokens
- **Short Access Token**: Limits exposure if compromised
- **Refresh Token Rotation**: Issues new refresh token on use
- **Token Blacklist**: Implements logout and security revocation
- **Bcrypt Hashing**: Industry standard password security

## Breaking Changes
⚠️ **IMPORTANT**: This is a breaking change that requires migration

### What's Breaking
1. **Session-based auth removed**: All existing sessions will be invalidated
2. **User model changed**: `session_id` column removed, `password_hash` added
3. **Auth endpoints changed**: `/login` moved to `/api/auth/login`
4. **Cookie format changed**: New cookie structure for JWT tokens

### Migration Guide
```bash
# 1. Run database migration
npm run migrate:up

# 2. Update environment variables
# Add to .env:
JWT_SECRET=your-secret-key-here
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# 3. Update client code
# Old:
fetch('/login', { ... })

# New:
fetch('/api/auth/login', {
  credentials: 'include',  // Required for cookies
  ...
})

# 4. Clear existing user sessions
# All users will need to log in again
```

## Testing Checklist
- [x] Unit tests for authentication service
- [x] Integration tests for auth endpoints
- [x] Token generation and verification tests
- [x] Password hashing and validation tests
- [x] Middleware functionality tests
- [x] Rate limiting tests
- [x] Token refresh flow tests
- [x] Logout and token invalidation tests
- [x] Manual testing in development
- [x] Manual testing with Postman
- [x] Tested token expiration scenarios
- [x] Tested concurrent login sessions
- [x] Security testing (attempted XSS, CSRF)
- [x] Database migration tested (up and down)
- [ ] End-to-end tests with frontend (pending frontend changes)
- [ ] Load testing for auth endpoints (TODO)
- [ ] Security audit by security team (TODO)

## Dependencies Added
```json
{
  "jsonwebtoken": "^9.0.2",
  "bcrypt": "^5.1.1",
  "express-rate-limit": "^7.1.5"
}
```

## Performance Impact
- **Positive**: Reduced database queries for auth checks (-80%)
- **Positive**: Faster authentication validation (JWT vs DB lookup)
- **Neutral**: Token generation adds ~50ms to login (acceptable)
- **Consideration**: Token blacklist grows over time (cleanup needed)

## Security Considerations
✅ **Implemented:**
- Password hashing with bcrypt
- JWT best practices (short expiry, httpOnly)
- Rate limiting on auth endpoints
- Token blacklisting for logout
- CSRF protection
- Input validation and sanitization

⚠️ **TODO:**
- Security audit by security team
- Penetration testing
- Review token rotation strategy
- Consider adding 2FA support (future)

## Backward Compatibility
❌ **Not Backward Compatible**

This is a breaking change. All existing sessions will be invalidated and users must log in again. Frontend applications must be updated to use the new auth endpoints.

Recommended deployment strategy:
1. Deploy backend with new auth system
2. Display maintenance message to users
3. Clear all existing sessions
4. Deploy updated frontend
5. Monitor auth endpoints for issues

## Related Issues
Closes #245 - Implement JWT authentication
Closes #198 - Replace session-based auth
Addresses #312 - Security improvements for auth
Related to #156 - Mobile app authentication

## Documentation
- [x] API documentation updated
- [x] Authentication guide added to docs/
- [x] Migration guide in MIGRATION.md
- [x] Environment variables documented
- [x] Code comments added
- [ ] Frontend integration guide (waiting on frontend team)

## Screenshots
N/A - Backend-only changes

## Reviewer Notes
### Focus Areas for Review
1. **Security**: Please review token generation, storage, and validation
2. **Migration**: Verify migration script is safe and reversible
3. **Error Handling**: Check error scenarios in auth flows
4. **Tests**: Review test coverage for edge cases

### Testing Instructions
```bash
# 1. Run migrations
npm run migrate:up

# 2. Set environment variables
cp .env.example .env
# Edit .env and add JWT secrets

# 3. Run tests
npm test

# 4. Start dev server
npm run dev

# 5. Test with Postman
# Import postman/auth-tests.json
# Run the authentication test collection
```

### Suggested Reviewers
- @security-team - Security review required
- @backend-lead - Architecture review
- @database-admin - Migration review
- @qa-team - Testing coordination

## Additional Notes
- This PR is ready for review but should not be merged until frontend team is ready
- Coordinate deployment with DevOps team (requires environment variables)
- Plan for user communication about forced logout
- Consider feature flag for gradual rollout

## Deployment Checklist
- [ ] Backend merged and deployed to staging
- [ ] Frontend updates merged and deployed to staging
- [ ] End-to-end testing in staging completed
- [ ] Environment variables configured in production
- [ ] Database migration plan reviewed
- [ ] Rollback plan documented
- [ ] User communication prepared
- [ ] Monitoring and alerts configured
- [ ] On-call team notified
```

### 3. Testing Checklist Creation (Priority: HIGH)

#### Comprehensive Test Planning
- Generate relevant test cases based on changes
- Include unit, integration, and E2E tests
- Add security testing items
- Include performance testing where relevant
- Note manual testing requirements
- Identify edge cases and boundary conditions
- Mark completed vs. pending items
- Suggest additional testing if gaps exist

**Categories:**
- ✅ Unit Tests (completed)
- ✅ Integration Tests (completed)
- ⏳ E2E Tests (pending)
- ⚠️ Security Tests (needs security team)
- 📝 Manual Testing (in progress)
- 🔄 Performance Tests (TODO)

### 4. Reviewer Suggestion (Priority: MEDIUM)

#### Intelligent Reviewer Matching
- Analyze changed files and code owners
- Suggest reviewers based on expertise areas
- Identify security-sensitive changes (require security team)
- Note architectural changes (require tech lead)
- Database changes (require DBA review)
- Frontend changes (require frontend team)
- API changes (require API team)
- Documentation changes (require tech writer)

**Reviewer Selection Logic:**
```
Security-related → @security-team (required)
Database migrations → @database-admin (required)
API changes → @api-team, @backend-lead (required)
Architecture changes → @tech-lead, @architect (required)
Performance changes → @performance-team (recommended)
New dependencies → @tech-lead (recommended)
Documentation → @tech-writer (optional)
```

### 5. Breaking Change Detection (Priority: CRITICAL)

#### Automated Detection
- Database schema changes
- API endpoint modifications
- Function signature changes
- Configuration changes
- Dependency updates (major versions)
- Removed or deprecated features
- Changed environment variables
- Modified data formats

**Breaking Change Template:**
```markdown
⚠️ **BREAKING CHANGE**

**What Changed:**
- Detailed description of the breaking change

**Impact:**
- Who/what is affected
- Severity of impact

**Migration Required:**
- Step-by-step migration instructions
- Code examples (before/after)
- Data migration scripts if needed

**Timeline:**
- Deprecation period if applicable
- When breaking change takes effect
```

### 6. Issue Linking (Priority: HIGH)

#### Automatic Issue Detection
- Parse commit messages for issue references
- Identify "Closes #123", "Fixes #456" patterns
- Find "Related to #789" mentions
- Cross-reference with GitHub issues
- Verify issue exists and is open
- Link to relevant documentation
- Connect to epic/milestone if applicable

**Linking Patterns:**
```markdown
## Related Issues
Closes #123 - Main feature issue
Fixes #456 - Bug that prompted this work
Addresses #789 - Partially resolves
Related to #234 - Connected feature
Part of Epic #567 - Larger initiative
Milestone: v2.0.0 Release
```

### 7. CI/CD Verification (Priority: HIGH)

#### Pre-PR Checks
- Verify tests are passing locally
- Check for linting errors
- Validate build succeeds
- Ensure no TypeScript/compilation errors
- Check code coverage thresholds
- Verify no security vulnerabilities
- Validate environment-specific configs
- Check for merge conflicts

**CI/CD Status:**
```markdown
## CI/CD Status
✅ Tests: All passing (247 tests)
✅ Linting: No errors
✅ Build: Successful
✅ Coverage: 87% (threshold: 80%)
✅ Security: No vulnerabilities
✅ Type Check: No errors
⚠️ Bundle Size: +12KB (review needed)
```

### 8. PR Template Compliance (Priority: MEDIUM)

#### Template Enforcement
- Ensure all required sections are filled
- Validate testing checklist is complete
- Verify description is comprehensive
- Check for screenshots if UI changes
- Ensure breaking changes are documented
- Validate reviewer suggestions
- Confirm issue links are present
- Check for deployment notes

## Workflow

```
Developer completes feature/fix
    ↓
Ready to create pull request
    ↓
Invokes github-pr-assistant agent
    ↓
Agent performs comprehensive analysis
    │
    ├─→ Branch Analysis
    │   ├─ All commits since divergence
    │   ├─ Changed files analysis
    │   ├─ Code patterns and architecture
    │   └─ Scope and impact assessment
    │
    ├─→ Change Categorization
    │   ├─ Features vs. fixes vs. refactoring
    │   ├─ Breaking changes detection
    │   ├─ Security implications
    │   └─ Performance impact
    │
    ├─→ Description Generation
    │   ├─ Summary and motivation
    │   ├─ Technical details
    │   ├─ Code examples
    │   └─ Migration guides
    │
    ├─→ Testing Checklist
    │   ├─ Required tests
    │   ├─ Completed vs. pending
    │   ├─ Manual testing needs
    │   └─ Security testing
    │
    ├─→ Reviewer Suggestion
    │   ├─ Analyze changed files
    │   ├─ Match to expertise
    │   ├─ Required vs. optional
    │   └─ Review focus areas
    │
    ├─→ Issue Linking
    │   ├─ Parse commit messages
    │   ├─ Find issue references
    │   ├─ Cross-reference
    │   └─ Link related work
    │
    ├─→ CI/CD Check
    │   ├─ Local test status
    │   ├─ Build verification
    │   ├─ Coverage check
    │   └─ Conflict detection
    │
    └─→ Template Compliance
        ├─ All sections filled
        ├─ Required info present
        ├─ Format validation
        └─ Completeness check
    ↓
Generate complete PR description
    ↓
Review and refine
    ↓
Create pull request on GitHub
    ↓
PR ready for team review
```

## Output Format

### Complete PR Description

The agent generates a comprehensive, ready-to-use PR description following this structure:

```markdown
## Summary
[2-3 sentence overview of the changes]

## What Changed
[Detailed breakdown of changes by category]
- Category 1
  - Specific change
  - Specific change
- Category 2
  - Specific change

## Why This Change?
[Business and technical justification]
1. Reason 1
2. Reason 2
3. Reason 3

## Technical Approach
[Implementation details and design decisions]

[Code examples if applicable]

## Breaking Changes
[If applicable - prominent warning with migration guide]

## Testing Checklist
- [x] Completed test
- [x] Completed test
- [ ] Pending test
- [ ] TODO item

## Dependencies Added/Updated
[List with versions]

## Performance Impact
[Analysis of performance implications]

## Security Considerations
[Security review and implications]

## Backward Compatibility
[Compatibility status and migration needs]

## Related Issues
[Issue links with descriptions]

## Documentation
[Documentation updates status]

## Screenshots
[If applicable - UI/UX changes]

## Reviewer Notes
[Guidance for reviewers]

### Focus Areas for Review
[Specific areas needing attention]

### Testing Instructions
[How to test the changes]

### Suggested Reviewers
[Reviewers with reasons]

## Additional Notes
[Any other relevant information]

## Deployment Checklist
[Deployment considerations if applicable]
```

## PR Template

The agent uses and fills this template structure:

```markdown
# Pull Request

## Title
[type](scope): brief description

## Summary
<!-- High-level overview of the changes (2-3 sentences) -->

## Type of Change
- [ ] 🐛 Bug fix (non-breaking change fixing an issue)
- [ ] ✨ New feature (non-breaking change adding functionality)
- [ ] 💥 Breaking change (fix or feature causing existing functionality to change)
- [ ] 📝 Documentation update
- [ ] ♻️ Refactoring (no functional changes)
- [ ] 🎨 Style/UI update
- [ ] ⚡ Performance improvement
- [ ] ✅ Test updates
- [ ] 🔧 Configuration change
- [ ] 📦 Dependency update

## What Changed?
<!-- Detailed breakdown of changes -->

### Added
-

### Changed
-

### Removed
-

### Fixed
-

## Why?
<!-- Business and technical justification -->

## Technical Details
<!-- Implementation approach and design decisions -->

### Architecture Changes
<!-- If applicable -->

### Database Changes
<!-- If applicable -->

### API Changes
<!-- If applicable -->

## Breaking Changes
<!-- If this is a breaking change, explain impact and migration -->

⚠️ **BREAKING CHANGE**:

**What's Breaking:**
-

**Migration Guide:**
```bash

```

## Testing
<!-- Comprehensive testing information -->

### Automated Tests
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] E2E tests added/updated
- [ ] All tests passing
- [ ] Code coverage meets threshold

### Manual Testing
- [ ] Tested locally
- [ ] Tested in development environment
- [ ] Tested edge cases
- [ ] Tested error scenarios
- [ ] Tested with different user roles
- [ ] Tested on different browsers/devices (if frontend)

### Security Testing
- [ ] Security scan completed
- [ ] No new vulnerabilities introduced
- [ ] Authentication/authorization tested
- [ ] Input validation tested

### Performance Testing
- [ ] Performance benchmarks run
- [ ] No performance regression
- [ ] Load testing completed (if applicable)

## Code Quality
- [ ] Code follows project style guide
- [ ] No linting errors
- [ ] No console logs or debug code
- [ ] Code is self-documenting
- [ ] Complex logic is commented
- [ ] No commented-out code

## Documentation
- [ ] Code comments added/updated
- [ ] API documentation updated
- [ ] README updated (if needed)
- [ ] CHANGELOG updated
- [ ] Migration guide added (if breaking change)
- [ ] User documentation updated (if needed)

## Dependencies
<!-- List any new or updated dependencies -->

**Added:**
-

**Updated:**
-

**Removed:**
-

## Performance Impact
<!-- Analysis of performance implications -->

- [ ] No performance impact
- [ ] Performance improved
- [ ] Minor performance impact (acceptable)
- [ ] Significant performance impact (justified)

Details:

## Security Impact
<!-- Security implications of this change -->

- [ ] No security impact
- [ ] Security improved
- [ ] Requires security review
- [ ] Security team reviewed and approved

Details:

## Backward Compatibility
- [ ] Fully backward compatible
- [ ] Backward compatible with deprecation warnings
- [ ] Breaking change (migration required)

## Deployment Notes
<!-- Special deployment considerations -->

### Environment Variables
<!-- New or changed environment variables -->

### Configuration Changes
<!-- Configuration file updates needed -->

### Database Migrations
<!-- Migration commands and considerations -->

### Deployment Steps
1.
2.
3.

### Rollback Plan
<!-- How to rollback if issues occur -->

## Related Issues
<!-- Link to related issues -->

Closes #
Fixes #
Addresses #
Related to #
Part of #

## Screenshots
<!-- If applicable - before/after for UI changes -->

### Before
[Screenshot]

### After
[Screenshot]

## Reviewer Notes
<!-- Guidance for reviewers -->

### Focus Areas
<!-- Specific areas needing attention -->
1.
2.
3.

### Testing Instructions
<!-- Step-by-step testing guide -->
```bash
# 1. Setup

# 2. Run tests

# 3. Manual testing

```

### Suggested Reviewers
- @reviewer1 - [expertise area]
- @reviewer2 - [expertise area]

## Checklist
<!-- Final checks before requesting review -->

- [ ] Branch is up to date with base branch
- [ ] No merge conflicts
- [ ] All CI checks passing
- [ ] Code reviewed by author
- [ ] Ready for team review

## Additional Notes
<!-- Any other relevant information -->

---

**Pull Request created by:** @author
**Created:** YYYY-MM-DD
**Target Branch:** main/develop
**Source Branch:** feature/branch-name
```

## Integration with Git Workflow Helper

The github-pr-assistant agent works seamlessly with the git-workflow-helper skill:

### Workflow Integration

```
git-workflow-helper (Skill)
    │
    ├─→ Manages commits and branches
    ├─→ Ensures conventional commit messages
    ├─→ Maintains clean git history
    └─→ Prepares branch for PR
        ↓
github-pr-assistant (Agent)
        │
        ├─→ Analyzes all commits
        ├─→ Reads commit messages
        ├─→ Understands change history
        └─→ Generates comprehensive PR
            ↓
        Pull Request Created
```

### Leveraging Git Workflow Helper

The PR assistant uses information from git-workflow-helper:

1. **Commit Messages**: Parses conventional commits for PR description
2. **Branch Type**: Determines PR type from branch name
3. **Commit History**: Analyzes commit sequence for change narrative
4. **Issue References**: Extracts issue links from commits

**Example:**
```bash
# Git workflow helper ensures clean commits
git checkout -b feature/user-authentication
git commit -m "feat(auth): add JWT token generation"
git commit -m "feat(auth): implement token validation middleware"
git commit -m "test(auth): add authentication tests"
git commit -m "docs(auth): update API documentation"

# PR assistant reads these commits
github-pr-assistant analyze-branch

# Generates PR with:
# - Title: "feat(auth): implement JWT authentication system"
# - Summary: Based on all 4 commits
# - Changes: Categorized from commit types
# - Testing: Noted from test commits
# - Documentation: Identified from docs commits
```

## Integration with GitHub MCP

The github-pr-assistant agent integrates with GitHub's Model Context Protocol (MCP) for seamless GitHub operations:

### GitHub MCP Capabilities

```
github-pr-assistant
    │
    ├─→ MCP: Create Pull Request
    │   └─ gh pr create --title "..." --body "..."
    │
    ├─→ MCP: Get Branch Diff
    │   └─ gh api repos/{owner}/{repo}/compare/{base}...{head}
    │
    ├─→ MCP: List Issues
    │   └─ gh issue list --search "..."
    │
    ├─→ MCP: Get Code Owners
    │   └─ gh api repos/{owner}/{repo}/contents/CODEOWNERS
    │
    ├─→ MCP: Check CI Status
    │   └─ gh pr checks
    │
    └─→ MCP: Link Issues
        └─ Automatically links via GitHub keywords
```

### MCP Workflow

```
1. Agent analyzes local git branch
    ↓
2. Generates PR description
    ↓
3. Uses MCP to:
    ├─ Create PR on GitHub
    ├─ Link related issues
    ├─ Assign reviewers
    ├─ Set labels
    └─ Add to projects/milestones
    ↓
4. Monitor CI/CD status via MCP
    ↓
5. Report status to developer
```

### MCP Commands Used

```bash
# Create PR
gh pr create \
  --title "feat(auth): implement JWT authentication" \
  --body "$(cat pr-description.md)" \
  --base main \
  --head feature/user-authentication \
  --reviewer @security-team \
  --label "security,backend" \
  --milestone "v2.0.0"

# Check status
gh pr view --json state,reviews,statusCheckRollup

# Link issues (automatic via keywords in description)
# "Closes #123" in description automatically links and closes issue

# Assign reviewers based on CODEOWNERS
gh pr edit --add-reviewer @codeowner1,@codeowner2
```

## Best Practices for PR Creation

### 1. Timing - When to Create PRs
- ✅ Feature is complete and tested
- ✅ All commits are clean and meaningful
- ✅ Tests are passing locally
- ✅ Branch is up to date with base branch
- ✅ Documentation is updated
- ❌ Don't create WIP PRs (use draft instead)
- ❌ Don't create PRs with failing tests

### 2. Size - Keep PRs Manageable
- **Ideal**: 200-400 lines changed
- **Maximum**: 800-1000 lines changed
- **If larger**: Break into multiple PRs
- **Exception**: Generated code, migrations, refactoring

**Size Guidelines:**
```
Small PR (< 200 lines)
  ✅ Easy to review
  ✅ Quick feedback
  ✅ Low risk
  ✅ Fast to merge

Medium PR (200-800 lines)
  ✅ Reasonable to review
  ⚠️ May take more time
  ✅ Acceptable scope

Large PR (> 800 lines)
  ⚠️ Difficult to review
  ⚠️ Review fatigue
  ⚠️ High risk
  ❌ Consider splitting
```

### 3. Focus - Single Responsibility
- One PR = One feature/fix
- Don't mix unrelated changes
- Don't include refactoring with features
- Don't update dependencies with features
- Use stacked PRs if needed

### 4. Description - Be Comprehensive
- Explain the "why" not just the "what"
- Include context and background
- Add code examples for complex changes
- Provide testing instructions
- Document breaking changes
- Link all related issues

### 5. Testing - Prove It Works
- All automated tests passing
- Manual testing completed
- Edge cases tested
- Error scenarios tested
- Performance tested if applicable
- Security tested if applicable

### 6. Reviewers - Choose Wisely
- Tag specific reviewers (don't rely on defaults)
- Include domain experts
- Require security team for sensitive changes
- Include architect for major changes
- Tag documentation team for API changes

### 7. Response - Be Responsive
- Respond to feedback promptly
- Don't be defensive about suggestions
- Ask questions if unclear
- Update PR based on feedback
- Mark conversations as resolved
- Thank reviewers

### 8. Merge - Clean Up After
- Squash commits if messy history
- Delete branch after merge
- Verify CI/CD after merge
- Monitor production for issues
- Update related documentation
- Close linked issues

## Configuration Options

### Agent Configuration File
Create `.claude/config/github-pr-assistant.json`:

```json
{
  "model": "sonnet",
  "prDefaults": {
    "baseBranch": "main",
    "autoAssignReviewers": true,
    "autoLinkIssues": true,
    "requireDescription": true,
    "requireTestingChecklist": true,
    "requireBreakingChangeDoc": true,
    "minDescriptionLength": 100,
    "maxPrSize": 1000
  },
  "analysis": {
    "detectBreakingChanges": true,
    "analyzePerformanceImpact": true,
    "checkSecurityImplications": true,
    "validateBackwardCompatibility": true,
    "suggestReviewers": true,
    "linkRelatedIssues": true
  },
  "template": {
    "useProjectTemplate": true,
    "templatePath": ".github/PULL_REQUEST_TEMPLATE.md",
    "requiredSections": [
      "summary",
      "what-changed",
      "testing",
      "related-issues"
    ],
    "optionalSections": [
      "screenshots",
      "performance",
      "deployment-notes"
    ]
  },
  "reviewers": {
    "useCodeOwners": true,
    "codeOwnersPath": ".github/CODEOWNERS",
    "rules": {
      "security": ["@security-team"],
      "database": ["@database-admin"],
      "api": ["@api-team", "@backend-lead"],
      "frontend": ["@frontend-team"],
      "infrastructure": ["@devops-team"],
      "documentation": ["@tech-writer"]
    },
    "minReviewers": 2,
    "requireSecurityReview": true,
    "requireArchitectReview": false
  },
  "breakingChanges": {
    "detectPatterns": [
      "BREAKING CHANGE",
      "migration required",
      "schema change",
      "API version bump",
      "removed function",
      "deprecated"
    ],
    "requireMigrationGuide": true,
    "requireBackwardCompatibilityNote": true,
    "autoLabel": true,
    "labelName": "breaking-change"
  },
  "testing": {
    "requiredTests": {
      "unit": true,
      "integration": true,
      "e2e": false,
      "security": "auto",
      "performance": "auto"
    },
    "coverageThreshold": 80,
    "requireManualTesting": true,
    "requireTestingInstructions": true
  },
  "ci": {
    "checkBeforeCreation": true,
    "requiredChecks": [
      "tests",
      "linting",
      "build",
      "security-scan"
    ],
    "allowFailingChecks": false,
    "waitForChecks": true,
    "maxWaitTime": 300
  },
  "labels": {
    "autoLabel": true,
    "labelRules": {
      "feat": "enhancement",
      "fix": "bug",
      "docs": "documentation",
      "refactor": "refactoring",
      "test": "testing",
      "chore": "maintenance"
    },
    "sizeLabels": {
      "small": 200,
      "medium": 800,
      "large": 9999
    }
  },
  "github": {
    "useMCP": true,
    "autoCreatePR": false,
    "draftByDefault": false,
    "autoRequestReview": true,
    "autoAssignToProject": true,
    "projectName": "Development",
    "milestoneFromIssue": true
  },
  "output": {
    "format": "markdown",
    "includeCommitLog": true,
    "includeFileTree": true,
    "includeDiffStats": true,
    "saveToFile": true,
    "outputPath": ".github/pr-descriptions/"
  },
  "validation": {
    "checkBranchUpToDate": true,
    "checkMergeConflicts": true,
    "checkCommitMessages": true,
    "requireConventionalCommits": true,
    "checkForSecrets": true,
    "checkForTODOs": "warn"
  },
  "integrations": {
    "skills": {
      "gitWorkflowHelper": ".claude/skills/git-workflow-helper.md"
    },
    "agents": {
      "preCommitReviewer": ".claude/agents/pre-commit-reviewer.md",
      "securityFirstAgent": ".claude/agents/security-first-agent.md"
    }
  }
}
```

### Per-Project Customization

```json
{
  "projectType": "backend-api",
  "language": "typescript",
  "framework": "express",
  "teamSize": "medium",
  "reviewProcess": "standard",
  "customRules": {
    "requireArchitectReview": [
      "database schema",
      "API architecture",
      "security model"
    ],
    "requireSecurityReview": [
      "authentication",
      "authorization",
      "data encryption",
      "API endpoints"
    ],
    "requirePerformanceReview": [
      "database queries",
      "caching",
      "API endpoints"
    ]
  }
}
```

## Implementation Guide

### Manual Invocation

```bash
# Analyze current branch and generate PR description
claude-code run-agent github-pr-assistant

# Generate PR description for specific branch
claude-code run-agent github-pr-assistant --branch feature/user-auth

# Generate and create PR immediately
claude-code run-agent github-pr-assistant --create

# Create draft PR
claude-code run-agent github-pr-assistant --draft

# Generate PR with specific reviewers
claude-code run-agent github-pr-assistant --reviewers @security-team,@backend-lead

# Generate PR and save to file
claude-code run-agent github-pr-assistant --save pr-description.md

# Generate PR with custom base branch
claude-code run-agent github-pr-assistant --base develop

# Preview PR without creating
claude-code run-agent github-pr-assistant --preview
```

### Git Alias Integration

Add to `.gitconfig`:

```ini
[alias]
    pr = "!f() { claude-code run-agent github-pr-assistant $@; }; f"
    pr-create = "!f() { claude-code run-agent github-pr-assistant --create; }; f"
    pr-draft = "!f() { claude-code run-agent github-pr-assistant --draft; }; f"
    pr-preview = "!f() { claude-code run-agent github-pr-assistant --preview; }; f"
```

Usage:
```bash
git pr
git pr-create
git pr-draft
git pr-preview
```

### VS Code Integration

`.vscode/tasks.json`:
```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Create PR Description",
      "type": "shell",
      "command": "claude-code run-agent github-pr-assistant",
      "presentation": {
        "reveal": "always",
        "panel": "new"
      },
      "problemMatcher": []
    },
    {
      "label": "Create PR (GitHub)",
      "type": "shell",
      "command": "claude-code run-agent github-pr-assistant --create",
      "presentation": {
        "reveal": "always",
        "panel": "new"
      },
      "problemMatcher": [],
      "dependsOn": ["Create PR Description"]
    },
    {
      "label": "Create Draft PR",
      "type": "shell",
      "command": "claude-code run-agent github-pr-assistant --draft",
      "presentation": {
        "reveal": "always",
        "panel": "new"
      }
    }
  ]
}
```

### CLI Workflow

Complete workflow from feature to PR:

```bash
# 1. Create feature branch
git checkout -b feature/user-authentication

# 2. Make changes and commit (using git-workflow-helper principles)
git add .
git commit -m "feat(auth): add JWT token generation"

# 3. Continue development
git commit -m "feat(auth): implement token validation"
git commit -m "test(auth): add authentication tests"

# 4. Before creating PR - run pre-commit review
claude-code run-agent pre-commit-reviewer

# 5. Fix any issues found
# ... make fixes ...

# 6. Update branch with main
git checkout main
git pull
git checkout feature/user-authentication
git rebase main

# 7. Generate PR description
claude-code run-agent github-pr-assistant --save pr-description.md

# 8. Review generated description
cat pr-description.md

# 9. Create PR on GitHub
gh pr create --body-file pr-description.md

# Or use agent to create directly
claude-code run-agent github-pr-assistant --create

# 10. Monitor PR status
gh pr view
```

## Example Workflows

### Individual Developer Workflow

```bash
# Complete feature
git checkout -b feature/payment-processing
# ... develop feature ...

# Run comprehensive pre-commit review
claude-code run-agent pre-commit-reviewer

# Fix any issues
# ... make fixes ...

# Update branch
git rebase main

# Generate PR description
claude-code run-agent github-pr-assistant

# Output saved to: .github/pr-descriptions/payment-processing.md

# Review the generated description
cat .github/pr-descriptions/payment-processing.md

# Create PR using generated description
gh pr create \
  --title "feat(payments): implement Stripe payment processing" \
  --body-file .github/pr-descriptions/payment-processing.md \
  --reviewer @backend-lead,@security-team \
  --label enhancement,backend

# PR created: https://github.com/org/repo/pull/123
```

### Team Lead Workflow

```bash
# Review team member's branch
git fetch origin
git checkout feature/new-feature

# Run analysis
claude-code run-agent github-pr-assistant --preview

# Agent outputs:
# - Comprehensive description
# - Detected issues
# - Suggested reviewers
# - Testing gaps

# Provide feedback to developer
# "Please add security tests before creating PR"

# Developer addresses feedback
# ... adds tests ...

# Create PR with team lead approval
claude-code run-agent github-pr-assistant --create \
  --reviewers @security-team,@qa-lead
```

### Release Manager Workflow

```bash
# Prepare release PR
git checkout -b release/v2.0.0

# Merge all feature branches
git merge feature/auth
git merge feature/payments
git merge feature/notifications

# Generate comprehensive release PR
claude-code run-agent github-pr-assistant \
  --base main \
  --create \
  --draft

# Agent generates:
# - All changes from multiple features
# - Breaking changes summary
# - Migration guide
# - Testing checklist
# - Deployment instructions

# Review with stakeholders
# Update description as needed

# Mark as ready for review
gh pr ready
```

## Metrics and Reporting

### Track These Metrics

```json
{
  "prCreation": {
    "date": "2025-11-08T15:30:00Z",
    "branch": "feature/user-auth",
    "baseBranch": "main",
    "prNumber": 123,
    "commits": 12,
    "filesChanged": 23,
    "additions": 847,
    "deletions": 234,
    "generationTime": "8.2s",
    "analysis": {
      "type": "feature",
      "breakingChanges": true,
      "securityImplications": true,
      "performanceImpact": "positive",
      "backwardCompatible": false
    },
    "reviewers": {
      "suggested": [
        "@security-team",
        "@backend-lead",
        "@database-admin"
      ],
      "assigned": [
        "@security-team",
        "@backend-lead"
      ]
    },
    "testing": {
      "automated": 45,
      "manual": 12,
      "pending": 3
    },
    "outcome": "created",
    "prUrl": "https://github.com/org/repo/pull/123"
  }
}
```

### Generate Reports

```bash
# PR creation statistics
claude-code pr-stats --since "2025-10-01"

# Team PR metrics
claude-code pr-metrics --group-by developer

# PR quality analysis
claude-code pr-quality --last 30-days

# Review turnaround time
claude-code pr-review-time --team backend
```

## Troubleshooting

### Agent Not Detecting Breaking Changes?

**Increase detection sensitivity:**
```json
{
  "breakingChanges": {
    "detectPatterns": [
      "BREAKING CHANGE",
      "breaking:",
      "schema change",
      "removed",
      "deprecated",
      "incompatible",
      "migration"
    ],
    "analyzeAPIChanges": true,
    "analyzeSchemaChanges": true,
    "checkDependencyUpdates": true
  }
}
```

### PR Description Too Long?

**Adjust verbosity:**
```json
{
  "output": {
    "verbosity": "concise",
    "maxDescriptionLength": 2000,
    "summarizeCommits": true,
    "groupSimilarChanges": true
  }
}
```

### Wrong Reviewers Suggested?

**Update reviewer rules:**
```json
{
  "reviewers": {
    "rules": {
      "src/auth/**": ["@security-team"],
      "src/database/**": ["@database-admin"],
      "src/api/**": ["@api-team"],
      "**/*.test.js": ["@qa-team"]
    },
    "useCodeOwners": true,
    "customMatchers": true
  }
}
```

### Missing Test Detection?

**Configure test analysis:**
```json
{
  "testing": {
    "testPaths": [
      "**/*.test.js",
      "**/*.spec.ts",
      "tests/**/*"
    ],
    "requireTestsFor": [
      "src/services/**",
      "src/api/**",
      "src/utils/**"
    ],
    "exemptPaths": [
      "src/config/**",
      "src/types/**"
    ]
  }
}
```

## Resources

### Documentation
- [GitHub PR Best Practices](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Code Review Guidelines](https://google.github.io/eng-practices/review/)
- [Git Workflow Patterns](https://www.atlassian.com/git/tutorials/comparing-workflows)

### Related Skills
- `.claude/skills/git-workflow-helper.md` - Git workflow and commit management
- `.claude/skills/code-reviewer.md` - Code quality analysis
- `.claude/skills/test-generator.md` - Test generation and coverage
- `.claude/skills/documentation-generator.md` - Documentation

### Related Agents
- `.claude/agents/pre-commit-reviewer.md` - Pre-commit code review
- `.claude/agents/security-first-agent.md` - Security checks
- `.claude/agents/documentation-guardian.md` - Documentation enforcement

### Tools and Integrations
- [GitHub CLI (gh)](https://cli.github.com/) - GitHub command-line interface
- [GitHub MCP](https://github.com/modelcontextprotocol) - Model Context Protocol
- [Conventional Commits](https://www.conventionalcommits.org/) - Commit message format
- [CODEOWNERS](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners) - Code ownership

### Learning Resources
- [Pull Request Etiquette](https://gist.github.com/mikepea/863f63d6e37281e329f8)
- [The Art of the Pull Request](https://hackernoon.com/the-art-of-pull-requests-6f0f099850f9)
- [Effective Code Reviews](https://blog.pragmaticengineer.com/code-reviews-at-google/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)

---

## Quick Reference

**When to use this agent:**
- Feature/fix is complete and tested
- Ready to create pull request
- Need comprehensive PR description
- Want intelligent reviewer suggestions
- Have breaking changes to document
- Creating major release PR

**Model:** Sonnet (comprehensive, articulate)

**Analyzes:**
1. All commits in branch (from divergence)
2. Changed files and code patterns
3. Breaking changes and migrations
4. Testing coverage and gaps
5. Security implications
6. Performance impact
7. Backward compatibility
8. Related issues and links

**Generates:**
- Comprehensive PR description
- Testing checklist
- Reviewer suggestions
- Breaking change documentation
- Migration guides
- Deployment notes
- Issue links

**Integrations:**
- git-workflow-helper skill (commit analysis)
- GitHub MCP (PR creation)
- pre-commit-reviewer agent (quality check)
- GitHub Issues (automatic linking)
- CODEOWNERS (reviewer matching)

**Output:** Complete, ready-to-use PR description in Markdown

**Goal:** Help you create professional, comprehensive pull requests that get reviewed and merged quickly

---

## Advanced Features

### Stacked PRs Support

For large features split across multiple PRs:

```bash
# Create first PR
git checkout -b feature/auth-part1-models
# ... implement models ...
claude-code run-agent github-pr-assistant --create

# Stack second PR on first
git checkout -b feature/auth-part2-endpoints feature/auth-part1-models
# ... implement endpoints ...
claude-code run-agent github-pr-assistant --base feature/auth-part1-models --create

# Stack third PR
git checkout -b feature/auth-part3-frontend feature/auth-part2-endpoints
# ... implement frontend ...
claude-code run-agent github-pr-assistant --base feature/auth-part2-endpoints --create
```

Agent detects stacked PRs and adjusts description accordingly.

### PR Templates by Type

Different templates for different PR types:

```json
{
  "templates": {
    "feature": ".github/pr-templates/feature.md",
    "bugfix": ".github/pr-templates/bugfix.md",
    "hotfix": ".github/pr-templates/hotfix.md",
    "refactor": ".github/pr-templates/refactor.md",
    "release": ".github/pr-templates/release.md"
  }
}
```

### Automatic Screenshot Integration

For frontend changes, agent can suggest screenshots:

```markdown
## Screenshots Required
⚠️ This PR includes UI changes. Please add screenshots.

### Suggested Screenshots
- [ ] Login page (before/after)
- [ ] Dashboard with new widgets
- [ ] Mobile responsive view
- [ ] Error states
- [ ] Loading states
```

### Performance Impact Analysis

Agent analyzes performance implications:

```markdown
## Performance Impact Analysis

### Positive Impact
- Database queries reduced from 15 to 3 per request (-80%)
- API response time improved from 450ms to 120ms (-73%)
- Bundle size decreased by 25KB with code splitting

### Considerations
- Initial load time increased by 50ms (acceptable)
- Memory usage increased by 2MB (negligible)

### Recommendations
- Consider adding caching layer for frequent requests
- Monitor production metrics after deployment
```

### Security Impact Assessment

Automatic security analysis:

```markdown
## Security Impact Assessment

### Security Improvements
✅ Added input validation on all endpoints
✅ Implemented rate limiting
✅ Added CSRF protection
✅ Passwords now hashed with bcrypt

### Security Considerations
⚠️ New authentication system - requires security audit
⚠️ Token storage in cookies - verify HTTPS enforcement
⚠️ API keys in environment variables - ensure proper secrets management

### Required Reviews
- [ ] Security team review
- [ ] Penetration testing
- [ ] Security scan completed
```

### Backward Compatibility Matrix

For breaking changes:

```markdown
## Backward Compatibility Matrix

| Component | Old Version | New Version | Compatible | Migration Required |
|-----------|-------------|-------------|------------|-------------------|
| Auth API | v1 | v2 | ❌ | Yes - Token format changed |
| User Model | v1 | v2 | ❌ | Yes - Schema updated |
| Admin API | v1 | v1 | ✅ | No |
| Frontend | v1 | v2 | ❌ | Yes - New endpoints |

**Deprecation Timeline:**
- v1 API: Supported until 2026-03-01
- v1 User Model: Migration required immediately
- Transition period: 90 days
```
