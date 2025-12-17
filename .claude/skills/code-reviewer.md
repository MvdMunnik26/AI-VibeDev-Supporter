# Code Reviewer Skill

## Purpose
Comprehensive code review focusing on quality, maintainability, security, best practices, and design patterns.

## When to Use
- Before committing significant code changes
- During pull request reviews
- When refactoring code
- Learning and improving code quality
- Pair programming sessions

## What This Skill Reviews

### 1. Code Quality
- Readability and clarity
- Naming conventions
- Code organization
- DRY (Don't Repeat Yourself) principle
- SOLID principles
- Function/method length and complexity
- Magic numbers and hardcoded values

### 2. Security
- Authentication and authorization
- Input validation and sanitization
- Output encoding
- SQL injection prevention
- XSS vulnerabilities
- CSRF protection
- Sensitive data exposure
- Secure dependencies

### 3. Performance
- Algorithm efficiency (Big O analysis)
- Database query optimization
- N+1 query problems
- Memory leaks
- Caching opportunities
- Lazy loading vs eager loading
- Resource cleanup

### 4. Error Handling
- Proper exception handling
- Error messages (user-friendly, not leaking info)
- Logging appropriateness
- Graceful degradation
- Edge case handling
- Input validation

### 5. Testing
- Test coverage
- Test quality and assertions
- Edge cases covered
- Integration test needs
- Mock/stub usage
- Test maintainability

### 6. Documentation
- Function/method documentation
- Complex logic explanation
- API documentation
- Inline comments (when needed)
- README updates
- Changelog entries

### 7. Best Practices
- Language-specific idioms
- Framework conventions
- Design patterns usage
- Dependency management
- Configuration management
- Separation of concerns

### 8. Maintainability
- Code complexity
- Coupling and cohesion
- Extensibility
- Backward compatibility
- Technical debt identification
- Refactoring opportunities

## Review Process

### 1. Initial Scan
- Overall structure and organization
- File/module responsibilities
- Obvious issues or red flags

### 2. Detailed Analysis
- Line-by-line review
- Logic verification
- Edge case consideration
- Security check

### 3. Architecture Review
- Design pattern appropriateness
- Component interaction
- Scalability considerations
- Future extensibility

### 4. Provide Feedback
- Categorize by severity
- Explain reasoning
- Suggest improvements
- Provide examples

## Output Format

```
Code Review Report
==================

File: src/services/userService.js
Total Lines: 156
Complexity: Medium

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CRITICAL ISSUES (Must Fix):
────────────────────────────

[CRITICAL] SQL Injection Vulnerability (Line 42)
Issue: Unparameterized query with user input
Code:
  const query = `SELECT * FROM users WHERE email = '${email}'`;

Impact: Attacker can execute arbitrary SQL
Fix:
  const query = 'SELECT * FROM users WHERE email = ?';
  db.query(query, [email]);

Reference: OWASP A03:2021 - Injection


HIGH PRIORITY (Should Fix):
────────────────────────────

[HIGH] Missing Error Handling (Line 67)
Issue: Async function without try-catch
Code:
  async function getUserById(id) {
    const user = await db.query('SELECT * FROM users WHERE id = ?', [id]);
    return user;
  }

Impact: Unhandled promise rejections crash server
Fix:
  async function getUserById(id) {
    try {
      const user = await db.query('SELECT * FROM users WHERE id = ?', [id]);
      return user;
    } catch (error) {
      logger.error('Failed to fetch user:', error);
      throw new Error('User not found');
    }
  }


[HIGH] Memory Leak Potential (Line 89)
Issue: Event listener not cleaned up
Code:
  socket.on('message', handleMessage);
  // No cleanup on disconnect

Impact: Memory grows over time with connections
Fix:
  socket.on('message', handleMessage);
  socket.on('disconnect', () => {
    socket.off('message', handleMessage);
  });


MEDIUM PRIORITY (Consider Fixing):
───────────────────────────────────

[MEDIUM] Poor Naming Convention (Line 23)
Issue: Non-descriptive variable name
Code:
  const d = new Date();
  const x = users.filter(u => u.active);

Suggestion:
  const currentDate = new Date();
  const activeUsers = users.filter(user => user.isActive);


[MEDIUM] Magic Number (Line 105)
Issue: Hardcoded value without explanation
Code:
  if (retryCount > 3) { ... }

Suggestion:
  const MAX_RETRY_ATTEMPTS = 3;
  if (retryCount > MAX_RETRY_ATTEMPTS) { ... }


[MEDIUM] N+1 Query Problem (Line 134)
Issue: Query inside loop
Code:
  for (const user of users) {
    user.posts = await db.query('SELECT * FROM posts WHERE user_id = ?', [user.id]);
  }

Impact: Performance degrades with more users
Fix:
  const userIds = users.map(u => u.id);
  const posts = await db.query('SELECT * FROM posts WHERE user_id IN (?)', [userIds]);
  // Group posts by user_id


LOW PRIORITY (Nice to Have):
─────────────────────────────

[LOW] Missing JSDoc Comment (Line 56)
Suggestion: Add documentation for public function
  /**
   * Authenticates user with email and password
   * @param {string} email - User email address
   * @param {string} password - Plain text password
   * @returns {Promise<User>} Authenticated user object
   * @throws {AuthenticationError} If credentials invalid
   */
  async function authenticateUser(email, password) { ... }


POSITIVE OBSERVATIONS:
──────────────────────

✅ Good separation of concerns
✅ Proper use of async/await
✅ Environment variables used for config
✅ Input validation on public endpoints
✅ Consistent code style


RECOMMENDATIONS:
────────────────

1. Add comprehensive error handling throughout
2. Implement input validation layer
3. Add unit tests for critical functions
4. Consider extracting database logic to repository pattern
5. Add JSDoc comments for public API


SUMMARY:
────────

Critical Issues:  1  ← Must fix before commit
High Priority:    3  ← Should fix before commit
Medium Priority:  3  ← Consider addressing
Low Priority:     1  ← Nice to have

Overall Quality: 6/10
Security Score:  3/10 (Critical SQL injection)
Maintainability: 7/10

Action: Fix critical and high priority issues before proceeding.
```

## Review Checklist

### Security Review
- [ ] No hardcoded secrets or credentials
- [ ] User input is validated and sanitized
- [ ] Database queries are parameterized
- [ ] Authentication/authorization checks present
- [ ] Sensitive data is encrypted
- [ ] Error messages don't leak information
- [ ] HTTPS/secure communication
- [ ] CSRF tokens where needed
- [ ] XSS prevention measures
- [ ] File upload restrictions

### Code Quality Review
- [ ] Functions have single responsibility
- [ ] DRY principle followed
- [ ] Magic numbers extracted to constants
- [ ] Meaningful variable/function names
- [ ] Appropriate abstraction levels
- [ ] No commented-out code (unless documented)
- [ ] Code follows team/language conventions
- [ ] Complexity is manageable

### Performance Review
- [ ] No obvious performance bottlenecks
- [ ] Database queries optimized
- [ ] No N+1 query problems
- [ ] Appropriate data structures used
- [ ] Resources properly cleaned up
- [ ] Caching considered where appropriate

### Error Handling Review
- [ ] Try-catch blocks where needed
- [ ] Async errors handled
- [ ] User-friendly error messages
- [ ] Appropriate logging
- [ ] Edge cases considered
- [ ] Graceful failure

### Testing Review
- [ ] Critical paths tested
- [ ] Edge cases covered
- [ ] Tests are maintainable
- [ ] Mocks used appropriately
- [ ] Integration tests for complex flows

### Documentation Review
- [ ] Complex logic documented
- [ ] Public APIs documented
- [ ] README updated if needed
- [ ] Breaking changes documented
- [ ] Migration guide if needed

## Language-Specific Guidelines

### JavaScript/TypeScript
- Use const/let, not var
- Prefer arrow functions for callbacks
- Use async/await over promises
- Destructuring where appropriate
- Optional chaining for nested access
- Type annotations (TypeScript)

### Python
- Follow PEP 8 style guide
- Use list comprehensions appropriately
- Context managers for resources
- Type hints for function signatures
- Docstrings for functions/classes

### Java
- Follow naming conventions
- Use appropriate access modifiers
- Try-with-resources for cleanup
- Avoid null when possible (Optional)
- Immutability where appropriate

### Go
- Error handling explicit
- Defer for cleanup
- Interfaces for abstractions
- goroutines with proper synchronization
- Context for cancellation

## Common Code Smells

### 1. Long Functions
```javascript
// Bad: 200 line function doing everything
function processUserData(userData) {
  // ... 200 lines ...
}

// Good: Broken into smaller functions
function processUserData(userData) {
  const validated = validateUserData(userData);
  const normalized = normalizeUserData(validated);
  const saved = saveToDatabase(normalized);
  sendConfirmationEmail(saved);
  return saved;
}
```

### 2. Deep Nesting
```javascript
// Bad: Deeply nested
if (user) {
  if (user.isActive) {
    if (user.hasPermission('write')) {
      if (validateData(data)) {
        // ... actual logic
      }
    }
  }
}

// Good: Early returns
if (!user) return;
if (!user.isActive) return;
if (!user.hasPermission('write')) return;
if (!validateData(data)) return;
// actual logic
```

### 3. God Objects
```javascript
// Bad: Class doing too much
class User {
  // User properties
  // Database operations
  // Email sending
  // Payment processing
  // Logging
  // Analytics
}

// Good: Separation of concerns
class User { /* Just user data */ }
class UserRepository { /* Database */ }
class EmailService { /* Email */ }
class PaymentService { /* Payments */ }
```

### 4. Primitive Obsession
```javascript
// Bad: Using primitives everywhere
function createOrder(userId, productId, quantity, price) { ... }

// Good: Use objects
class Order {
  constructor(user, product, quantity) { ... }
}
```

## Integration

Works with:
- `security-scanner` - Security-focused checks
- `test-generator` - Ensures tests exist
- `documentation-generator` - Verifies documentation
- `pre-commit-reviewer` agent - Automated reviews

## Best Practices

1. **Be Constructive**: Focus on improvements, not criticism
2. **Explain Why**: Don't just point out issues, explain the reasoning
3. **Provide Examples**: Show how to fix issues
4. **Prioritize**: Not everything needs immediate fixing
5. **Acknowledge Good Code**: Positive feedback is important
6. **Be Consistent**: Apply same standards across codebase
7. **Consider Context**: Understand project constraints and timelines

## Review Levels

### Quick Review (5-10 min)
- Critical security issues
- Obvious bugs
- Major code smells

### Standard Review (15-30 min)
- All of quick review
- Code quality issues
- Performance concerns
- Testing coverage

### Deep Review (30-60 min)
- All of standard review
- Architecture evaluation
- Design pattern assessment
- Future maintainability
- Refactoring opportunities

## Resources

- [Code Review Best Practices](https://google.github.io/eng-practices/review/)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Clean Code by Robert Martin](https://www.oreilly.com/library/view/clean-code-a/9780136083238/)
- [Refactoring Guru - Code Smells](https://refactoring.guru/refactoring/smells)
- [OWASP Code Review Guide](https://owasp.org/www-project-code-review-guide/)
