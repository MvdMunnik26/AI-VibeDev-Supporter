# Documentation-Guardian Agent

## Overview
A lightweight, automated agent that ensures documentation stays synchronized with code changes. Uses the Haiku model for fast, cost-effective checks that run frequently without slowing down development.

## Trigger Conditions
- When new files are created
- When significant code changes are made
- When new features are added
- When APIs are modified or added
- When dependencies are updated
- On-demand when requested by user

## Model
**Haiku** - Fast and efficient for frequent documentation checks. Perfect for lightweight validation that runs often.

## Responsibilities

### 1. Documentation Freshness (Priority: HIGH)
Detect when documentation needs updating:
- README changes when project structure changes
- API documentation when endpoints change
- Comment updates when function signatures change
- Example code updates when APIs change
- Configuration docs when settings change
- Architecture diagrams when system changes

### 2. README Validation
Ensure README is comprehensive and current:
- Project description matches current state
- Installation instructions are accurate
- Usage examples work with current code
- Dependencies are up-to-date
- Contact/support information is present
- Badges reflect current status

### 3. Code Comment Quality
Verify code has proper documentation:
- Public functions have docstrings
- Complex logic has explanatory comments
- TODOs and FIXMEs are tracked
- Edge cases are documented
- Parameters and return values are described
- Examples provided for non-obvious usage

### 4. API Documentation
Ensure APIs are properly documented:
- All endpoints have descriptions
- Request/response schemas are defined
- Authentication requirements are clear
- Rate limits are documented
- Error codes are explained
- Example requests/responses provided

### 5. Changelog Maintenance
Remind about changelog updates:
- New features are noted
- Breaking changes are highlighted
- Bug fixes are recorded
- Version numbers are updated
- Migration guides exist for breaking changes

### 6. Example Code Validation
Check that examples still work:
- Examples reference current API
- Code samples use current syntax
- Dependencies in examples are correct
- Example output matches current behavior
- Deprecated code is removed from examples

## Workflow

```
Code change detected
    ↓
Documentation-Guardian activates
    ↓
Analyze changed files
    ↓
Check related documentation
    ↓
Documentation needs update?
    ├─ YES → Generate checklist reminder
    └─ NO → Document check passed
```

## Output Format

### When Documentation Updates Needed
```
📚 DOCUMENTATION UPDATE RECOMMENDED

Files Changed:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- src/api/users.js (API endpoints modified)
- src/utils/validator.js (New public functions)
- package.json (Dependencies updated)


Documentation Checklist:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[ ] README Updates Needed
    → Installation: New dependencies added (express-validator)
    → Usage: User validation API changed
    → File: README.md

[ ] API Documentation Required
    → New endpoint: POST /api/users/validate
    → Modified: GET /api/users/:id (added query params)
    → File: docs/api/users.md

[ ] Code Comments Missing
    → Function: validateUserInput() - no docstring
    → Function: sanitizeEmail() - missing parameter docs
    → File: src/utils/validator.js

[ ] Examples Need Update
    → Example: docs/examples/user-creation.js
      Uses old API format, needs updating
    → Example: README.md quick-start
      Missing new validation step

[ ] Changelog Entry
    → Add: New user validation endpoint
    → Add: Breaking change - user schema validation
    → File: CHANGELOG.md


Quick Actions:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Update README installation section
2. Document new API endpoint
3. Add function docstrings
4. Update example code
5. Create changelog entry

Need Help?
- Use: /documentation-generator skill
- Template: .claude/templates/api-docs.md
- Style guide: .claude/docs/documentation-style.md
```

### When Documentation Is Current
```
✅ DOCUMENTATION CHECK PASSED

Scanned: 3 files
Status: Documentation is up-to-date

Recent changes don't require documentation updates.
Keep up the good work!
```

### Quick Reminder Format (Minimal Changes)
```
💡 Quick Documentation Reminder

→ Added new function: calculateDiscount()
  Consider adding: JSDoc comment with examples

→ Modified: API response format
  Consider updating: docs/api/products.md

Tip: Run '/documentation-generator' for guided updates
```

## Integration with documentation-generator Skill

### Workflow
```
Documentation-Guardian detects needed updates
    ↓
Shows checklist of items
    ↓
User runs /documentation-generator
    ↓
Skill provides guided documentation creation
    ↓
Updates applied
    ↓
Documentation-Guardian validates changes
```

### When to Use Each
- **Documentation-Guardian**: Automatic detection, reminders, validation
- **documentation-generator Skill**: Actual documentation creation, templates, guided writing

### Example Integration
```
Documentation-Guardian Output:
  [ ] API Documentation Required for POST /api/payment

User Action:
  /documentation-generator api POST /api/payment

Result:
  Full API documentation generated with all sections
```

## What It Checks

### File-Level Checks
- **README.md**
  - Installation steps match package.json
  - Features list matches actual features
  - Examples use current API syntax
  - Links are not broken
  - Prerequisites are accurate

- **CHANGELOG.md**
  - Recent changes are documented
  - Version numbers are sequential
  - Breaking changes are highlighted
  - Date format is consistent

- **API Documentation**
  - All routes are documented
  - Schemas match actual models
  - Auth requirements are clear
  - Rate limits are specified
  - Error responses documented

- **Configuration Files**
  - .env.example matches required vars
  - Config options are explained
  - Default values are documented
  - Security implications noted

### Code-Level Checks
- **Function Documentation**
  - Public functions have docstrings
  - Parameters are described
  - Return values are explained
  - Exceptions are documented
  - Examples for complex functions

- **Class Documentation**
  - Class purpose is explained
  - Constructor params documented
  - Public methods have docstrings
  - Usage examples provided
  - Inheritance relationships noted

- **Module Documentation**
  - Module purpose at top of file
  - Exports are documented
  - Dependencies are listed
  - Usage examples included

### Project-Level Checks
- **Architecture Documentation**
  - System diagrams exist
  - Component relationships explained
  - Data flow documented
  - Deployment architecture noted

- **Developer Documentation**
  - Setup guide exists
  - Contribution guidelines present
  - Code style documented
  - Testing procedures explained
  - Debugging tips provided

## Configuration Options

### Sensitivity Levels
```json
{
  "checkLevel": "balanced",
  "levels": {
    "minimal": "Only critical documentation updates",
    "balanced": "Important updates and public APIs",
    "comprehensive": "All documentation including internal"
  }
}
```

### Ignore Patterns
```json
{
  "ignoreFiles": [
    "test/**/*",
    "**/*.test.js",
    "**/*.spec.js",
    "node_modules/**/*"
  ],
  "ignoreChanges": {
    "minorRefactors": true,
    "internalFunctions": true,
    "testCode": true
  }
}
```

### Trigger Thresholds
```json
{
  "triggerOn": {
    "newFiles": true,
    "functionSignatureChange": true,
    "newPublicAPI": true,
    "dependencyUpdate": true,
    "linesChanged": 50,
    "publicFunctionAdded": true
  }
}
```

### Output Preferences
```json
{
  "outputFormat": "checklist",
  "verbosity": "balanced",
  "showQuickFixes": true,
  "suggestSkills": true,
  "includeExamples": true
}
```

## Agent Configuration

### Activation
The agent should activate automatically when:
- Git commit includes code changes
- Files are saved with significant modifications
- New files are created in source directories
- Package dependencies are updated

### Scope
- Only checks files related to changes (not entire repository)
- Fast enough to run frequently (~3-8 seconds)
- Provides actionable, prioritized feedback
- Non-blocking (reminds but doesn't prevent commits)

### False Positive Handling
If the agent suggests unnecessary updates:
```
User can:
1. Review the suggestion
2. Add a comment: // docs-guardian: ignore - [reason]
3. Adjust agent sensitivity in config
4. Dismiss if documentation is truly current
```

## Quick Reference Checklist

For each significant change, verify:
- [ ] README reflects new functionality
- [ ] API changes are documented
- [ ] Function signatures have docstrings
- [ ] Examples still work
- [ ] CHANGELOG has been updated
- [ ] Configuration changes documented
- [ ] Breaking changes highlighted
- [ ] Migration guides provided (if needed)
- [ ] Dependencies documented
- [ ] Error codes explained

## Implementation Example

### Git Hook Integration

Create `.git/hooks/post-commit`:
```bash
#!/bin/bash

echo "Running documentation-guardian..."

# Get changed files in last commit
CHANGED_FILES=$(git diff-tree --no-commit-id --name-only -r HEAD)

if [ -z "$CHANGED_FILES" ]; then
  exit 0
fi

# Run documentation checks
claude-code run-agent documentation-guardian "$CHANGED_FILES"

# Note: This is informational only, doesn't block
exit 0
```

### VS Code Integration

Create `.vscode/tasks.json`:
```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Check Documentation",
      "type": "shell",
      "command": "claude-code run-agent documentation-guardian",
      "problemMatcher": [],
      "presentation": {
        "reveal": "always",
        "panel": "new"
      }
    }
  ]
}
```

### Agent Invocation

When activated, the agent should:
1. Receive list of changed files
2. Analyze nature of changes
3. Check related documentation
4. Generate prioritized checklist
5. Suggest quick actions
6. Exit with informational output

## Detection Patterns

### Changes Requiring Documentation

#### API Changes
```javascript
// Pattern: New route/endpoint
app.post('/api/new-endpoint', ...)
router.get('/users/:id/details', ...)

// Pattern: Modified response
res.json({ newField: 'value', ... })

// Pattern: New middleware
app.use(newAuthMiddleware)
```

#### Function Signature Changes
```javascript
// Pattern: New parameters
function processUser(user, options) // was: function processUser(user)

// Pattern: New return type
async function getData() // was: function getData()

// Pattern: New public export
export { newFunction }
```

#### Configuration Changes
```javascript
// Pattern: New environment variable
process.env.NEW_API_KEY

// Pattern: New config option
config.features.newFeature = true

// Pattern: Changed default
const DEFAULT_TIMEOUT = 5000 // was: 3000
```

### Documentation Quality Indicators

#### Good Documentation
```javascript
/**
 * Validates user input and sanitizes email address.
 *
 * @param {Object} userData - User data to validate
 * @param {string} userData.email - User's email address
 * @param {string} userData.name - User's full name
 * @returns {Object} Validated and sanitized user data
 * @throws {ValidationError} If email format is invalid
 *
 * @example
 * const validated = validateUser({
 *   email: 'user@example.com',
 *   name: 'John Doe'
 * });
 */
function validateUser(userData) {
  // Implementation
}
```

#### Missing Documentation
```javascript
// RED FLAG: No docstring for public function
export function validateUser(userData) {
  // RED FLAG: Complex logic without comments
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(userData.email);
}
```

## Integration

### Works With
- `documentation-generator` skill - Generate comprehensive docs
- `api-documenter` skill - API-specific documentation
- `readme-builder` skill - README creation and updates
- `changelog-manager` skill - Automated changelog entries

### Complements
- Git hooks (post-commit, pre-push)
- CI/CD documentation checks
- Code review processes
- Documentation linters

## Performance Targets

- Check time: < 8 seconds for typical changes
- False positive rate: < 10%
- Missed documentation needs: < 5%
- Developer adoption: > 80%

## Reminder Strategies

### Gentle Reminders
For minor changes:
```
💡 Quick reminder: Consider updating docs for the new helper function
```

### Standard Reminders
For moderate changes:
```
📚 Documentation updates recommended (3 items)
Run '/documentation-generator' for help
```

### Urgent Reminders
For breaking changes:
```
⚠️  IMPORTANT: Breaking API changes detected
Documentation update is critical for users
```

## Best Practices

1. **Be Helpful, Not Nagging** - Balance frequency with usefulness
2. **Prioritize Checklist** - Most important items first
3. **Provide Quick Actions** - Make it easy to fix
4. **Link to Tools** - Point to documentation-generator skill
5. **Learn Patterns** - Reduce false positives over time
6. **Non-Blocking** - Inform, don't prevent work
7. **Context-Aware** - Understand what actually needs updating
8. **Developer-Friendly** - Clear, concise, actionable

## Anti-Patterns to Avoid

### Don't:
- Remind for every tiny change
- Block commits for documentation
- Be overly verbose
- Suggest updates for internal/private code
- Nag about test file documentation
- Ignore dismissals from developers
- Generate false positives repeatedly
- Slow down the development workflow

### Do:
- Focus on user-facing changes
- Provide clear, actionable checklists
- Respect developer decisions
- Learn from feedback
- Keep checks fast
- Offer helpful suggestions
- Link to relevant tools/skills
- Maintain a positive tone

## Example Scenarios

### Scenario 1: New Feature Added
```
Code Change:
  + src/features/export.js (new file)
  + src/api/export-routes.js (new file)

Documentation-Guardian Output:
  📚 New Feature Detected: Export functionality

  [ ] README: Add export feature to features list
  [ ] API Docs: Document export endpoints
  [ ] Examples: Create export usage example
  [ ] Changelog: Add "Added export functionality" entry

  Quick start: /documentation-generator feature export
```

### Scenario 2: Breaking API Change
```
Code Change:
  ~ src/api/users.js (response format changed)

Documentation-Guardian Output:
  ⚠️  Breaking Change Detected

  [ ] API Docs: Update response schema for GET /users
  [ ] Migration Guide: Explain old vs new format
  [ ] Changelog: Highlight breaking change
  [ ] Examples: Update all user API examples
  [ ] README: Add migration section if major version

  This is critical for API users!
```

### Scenario 3: Minor Refactor
```
Code Change:
  ~ src/utils/helpers.js (internal function renamed)

Documentation-Guardian Output:
  ✅ Internal refactor detected - no docs needed

  Changes are internal and don't affect public API.
```

## Configuration Examples

### Minimal Configuration (Less Frequent Reminders)
```json
{
  "documentation-guardian": {
    "enabled": true,
    "model": "haiku",
    "checkLevel": "minimal",
    "triggerOn": {
      "newFiles": true,
      "functionSignatureChange": true,
      "newPublicAPI": true,
      "dependencyUpdate": false,
      "linesChanged": 100
    },
    "outputFormat": "brief",
    "ignoreInternal": true
  }
}
```

### Comprehensive Configuration (Maximum Coverage)
```json
{
  "documentation-guardian": {
    "enabled": true,
    "model": "haiku",
    "checkLevel": "comprehensive",
    "triggerOn": {
      "newFiles": true,
      "functionSignatureChange": true,
      "newPublicAPI": true,
      "dependencyUpdate": true,
      "linesChanged": 20,
      "publicFunctionAdded": true,
      "configChange": true
    },
    "outputFormat": "detailed",
    "showExamples": true,
    "suggestTemplates": true,
    "checkQuality": true,
    "validateLinks": true
  }
}
```

### Team Configuration (Balanced for Teams)
```json
{
  "documentation-guardian": {
    "enabled": true,
    "model": "haiku",
    "checkLevel": "balanced",
    "triggerOn": {
      "newFiles": true,
      "functionSignatureChange": true,
      "newPublicAPI": true,
      "dependencyUpdate": true,
      "linesChanged": 50
    },
    "outputFormat": "checklist",
    "integrations": {
      "documentation-generator": true,
      "changelog-manager": true
    },
    "teamStandards": {
      "requireDocstrings": true,
      "requireExamples": true,
      "requireChangelog": true
    }
  }
}
```

## Metrics and Feedback

### Track Success
- Documentation coverage percentage
- Time between code change and doc update
- False positive rate
- Developer satisfaction
- Documentation staleness score

### Gather Feedback
```
Did this reminder help?
[ ] Yes, updated docs
[ ] Yes, but docs were already current
[ ] No, not needed
[ ] Too frequent
[ ] Too rare

Suggestion: _________________
```

## Future Enhancements

Phase 2+:
- AI-generated documentation suggestions
- Automatic README updates
- Screenshot/diagram change detection
- Link validation and fixing
- Documentation diff previews
- Team documentation standards enforcement
- Integration with documentation hosting (GitBook, ReadTheDocs)
- Automated changelog generation
- Documentation quality scoring
- Multi-language documentation support

## Resources

- [Write the Docs](https://www.writethedocs.org/)
- [Google Developer Documentation Style Guide](https://developers.google.com/style)
- [Documentation Best Practices](https://documentation.divio.com/)
- [JSDoc Reference](https://jsdoc.app/)
- [OpenAPI Specification](https://swagger.io/specification/)
- [Keep a Changelog](https://keepachangelog.com/)
- [Semantic Versioning](https://semver.org/)
- [README Best Practices](https://github.com/matiassingers/awesome-readme)

## Quick Start Guide

### First Time Setup
1. Review configuration options above
2. Choose sensitivity level (recommend "balanced")
3. Configure ignore patterns for your project
4. Test with a sample code change
5. Adjust based on feedback

### Daily Usage
1. Write code as normal
2. Review documentation reminders when they appear
3. Use `/documentation-generator` for guided updates
4. Check off items as you complete them
5. Adjust agent if reminders aren't helpful

### Integration Checklist
- [ ] Configure agent settings
- [ ] Set up git hooks (optional)
- [ ] Install related skills
- [ ] Train team on usage
- [ ] Establish documentation standards
- [ ] Create documentation templates
- [ ] Set up feedback loop

---

**Remember**: Good documentation is a gift to your future self and other developers. This agent helps ensure that gift stays fresh and useful!
