# Pre-Commit Reviewer Agent

## Overview
A comprehensive, thorough code review agent that runs before commits to ensure code quality, security, performance, and maintainability. Uses the Sonnet model for deep, intelligent analysis that goes far beyond basic security checks.

**Think of it as having a senior developer review every commit before it enters the codebase.**

## Trigger Conditions
- Before significant commits (feature completions, bug fixes)
- When requested explicitly for thorough review
- For pull request preparation
- Before merging to main/develop branches
- On-demand via manual invocation

**Note:** This is NOT for every commit. Use `security-first-agent` (Haiku) for frequent, fast security checks. Use `pre-commit-reviewer` (Sonnet) when you need comprehensive review.

## Model
**Sonnet** - Powerful model for comprehensive, intelligent code review

### Why Sonnet vs Haiku?
| Aspect | Security-First-Agent (Haiku) | Pre-Commit-Reviewer (Sonnet) |
|--------|------------------------------|------------------------------|
| **Speed** | Very fast (~2-5s) | Thorough (~10-30s) |
| **Scope** | Security-focused | Comprehensive (all aspects) |
| **Frequency** | Every commit | Significant commits only |
| **Depth** | Pattern matching | Contextual understanding |
| **Cost** | Low | Higher (but worth it) |
| **Analysis** | Surface-level checks | Deep code analysis |

## Responsibilities

### 1. Code Quality (Priority: HIGH)

#### Code Structure
- Function complexity analysis (cyclomatic complexity)
- Code duplication detection
- Proper separation of concerns
- SOLID principles adherence
- Design pattern usage appropriateness
- Module organization and cohesion

#### Readability
- Variable and function naming conventions
- Code clarity and self-documentation
- Magic numbers and constants
- Comment quality and necessity
- Code smell detection

**Example Check:**
```javascript
// BAD - Agent will flag
function p(u,e) {
  return db.query(`SELECT * FROM u WHERE id=${u} AND e=${e}`)
}

// GOOD - Agent approves
function getUserByEmailAndId(userId, email) {
  return db.query(
    'SELECT * FROM users WHERE id = ? AND email = ?',
    [userId, email]
  );
}
```

### 2. Security (Priority: CRITICAL)

Leverages the `security-scanner` skill for:
- Secret detection (API keys, tokens, credentials)
- OWASP Top 10 vulnerabilities
- Authentication and authorization flaws
- Input validation and sanitization
- SQL injection, XSS, CSRF risks
- Insecure dependencies
- Data exposure risks
- Encryption and hashing validation

**Goes beyond security-first-agent by:**
- Understanding context and data flow
- Analyzing complex attack vectors
- Evaluating security architecture
- Reviewing authentication logic
- Assessing authorization patterns

### 3. Performance (Priority: MEDIUM)

- Algorithm efficiency analysis (Big O complexity)
- Unnecessary loops or nested iterations
- Database query optimization
- Memory leak potential
- Resource management (file handles, connections)
- Caching opportunities
- Async/await usage patterns
- Bundle size considerations (for frontend)

**Example Check:**
```javascript
// BAD - Agent will flag
for (let user of users) {
  await fetchUserDetails(user.id); // N+1 query problem
}

// GOOD - Agent approves
const userIds = users.map(u => u.id);
const details = await fetchUserDetailsBatch(userIds);
```

### 4. Error Handling (Priority: HIGH)

- Try-catch block appropriateness
- Error message quality (user-facing vs. developer)
- Error logging and monitoring
- Graceful degradation
- Edge case handling
- Null/undefined checks
- Promise rejection handling
- Resource cleanup in error paths

**Example Check:**
```javascript
// BAD - Agent will flag
async function deleteUser(id) {
  await db.delete('users', id); // No error handling
}

// GOOD - Agent approves
async function deleteUser(id) {
  try {
    if (!id) {
      throw new ValidationError('User ID is required');
    }

    await db.delete('users', id);
    logger.info(`User ${id} deleted successfully`);
  } catch (error) {
    logger.error(`Failed to delete user ${id}:`, error);
    throw new DatabaseError('Failed to delete user', { cause: error });
  }
}
```

### 5. Testing Coverage (Priority: HIGH)

Integrates with `test-generator` skill:
- Existing test coverage for changed code
- Test quality and assertions
- Edge cases covered
- Mock and stub appropriateness
- Test isolation and independence
- Test naming and organization
- Integration test needs
- Suggestions for missing tests

**Review Output Example:**
```
[HIGH] Insufficient Test Coverage
File: src/services/payment.js
Function: processRefund()

Missing Tests:
- Edge case: Refund amount exceeds original payment
- Error case: Network failure during refund
- Boundary: Partial refunds
- Security: Unauthorized refund attempts

Recommendation: Add tests before committing
See: .claude/skills/test-generator.md
```

### 6. Documentation (Priority: MEDIUM)

Leverages `documentation-generator` skill:
- Function/method documentation (JSDoc, docstrings)
- Complex logic explanation
- API documentation completeness
- Type definitions and interfaces
- README updates for new features
- Changelog entries
- Inline comments for non-obvious code
- Architecture decision records (ADRs)

**Example Check:**
```javascript
// BAD - Agent will flag
function calculateDiscount(cart, user) {
  const base = cart.total * 0.1;
  if (user.premium && cart.total > 100) {
    return base * 1.5 + (cart.items.length > 5 ? 10 : 0);
  }
  return base;
}

// GOOD - Agent approves
/**
 * Calculates discount for a shopping cart based on user tier and cart value
 *
 * @param {Cart} cart - Shopping cart object
 * @param {User} user - User object with tier information
 * @returns {number} Discount amount in dollars
 *
 * Discount Rules:
 * - Base: 10% of cart total
 * - Premium users on orders > $100: 1.5x base discount
 * - Premium users with 5+ items: Additional $10 bonus
 */
function calculateDiscount(cart, user) {
  const baseDiscount = cart.total * 0.1;

  if (user.premium && cart.total > 100) {
    const premiumMultiplier = 1.5;
    const bulkOrderBonus = cart.items.length > 5 ? 10 : 0;
    return baseDiscount * premiumMultiplier + bulkOrderBonus;
  }

  return baseDiscount;
}
```

### 7. Maintainability (Priority: HIGH)

- Code coupling and cohesion
- Dependency management
- Configuration externalization
- Hardcoded values
- Future extensibility
- Refactoring opportunities
- Technical debt assessment
- Backwards compatibility

### 8. Best Practices (Priority: MEDIUM)

- Language-specific idioms
- Framework conventions
- Project coding standards
- Git commit atomicity
- Database migration practices
- API versioning
- Logging standards
- Environment-specific code

## Workflow

```
Developer completes feature/fix
    ↓
Stages files for commit
    ↓
Invokes pre-commit-reviewer agent
    ↓
Agent performs comprehensive analysis
    │
    ├─→ Code Quality Review
    │   ├─ Structure & readability
    │   ├─ Complexity analysis
    │   └─ Code smells
    │
    ├─→ Security Deep Dive (via security-scanner skill)
    │   ├─ Secret detection
    │   ├─ Vulnerability assessment
    │   └─ Security architecture
    │
    ├─→ Performance Analysis
    │   ├─ Algorithm efficiency
    │   ├─ Resource usage
    │   └─ Optimization opportunities
    │
    ├─→ Error Handling Review
    │   ├─ Exception coverage
    │   ├─ Error messaging
    │   └─ Recovery paths
    │
    ├─→ Test Coverage Check (via test-generator skill)
    │   ├─ Existing tests
    │   ├─ Missing scenarios
    │   └─ Test quality
    │
    ├─→ Documentation Review (via documentation-generator skill)
    │   ├─ Code comments
    │   ├─ API docs
    │   └─ README updates
    │
    └─→ Maintainability Assessment
        ├─ Technical debt
        ├─ Future extensibility
        └─ Best practices
    ↓
Generate comprehensive report
    ↓
Issues found?
    ├─ CRITICAL → Block commit, require fixes
    ├─ HIGH → Strongly recommend fixes
    ├─ MEDIUM → Suggest improvements
    └─ LOW → Optional enhancements
    ↓
Developer reviews feedback
    ↓
Fixes issues or acknowledges warnings
    ↓
Commits with confidence
```

## Output Format

### Comprehensive Review Report

```
═══════════════════════════════════════════════════════════
  PRE-COMMIT COMPREHENSIVE REVIEW
  Model: Sonnet | Thoroughness: High
═══════════════════════════════════════════════════════════

Files Reviewed: 8
Lines Changed: +247 / -103
Review Time: 18.4s

─────────────────────────────────────────────────────────

🔴 CRITICAL ISSUES (2) - Must Fix Before Commit
═══════════════════════════════════════════════════════════

[CRITICAL-SEC] SQL Injection Vulnerability
File: src/api/users/controller.js:42-45
Severity: CRITICAL | Category: Security

Code:
  42 | async function searchUsers(req, res) {
  43 |   const query = req.query.search;
  44 |   const users = await db.query(
  45 |     `SELECT * FROM users WHERE name LIKE '%${query}%'`
  46 |   );

Issue: User input directly interpolated into SQL query
Impact: Attacker can execute arbitrary SQL commands
Attack Vector: ?search=' OR '1'='1' --

Fix:
  Use parameterized queries:
  const users = await db.query(
    'SELECT * FROM users WHERE name LIKE ?',
    [`%${query}%`]
  );

References:
  - OWASP: https://owasp.org/www-community/attacks/SQL_Injection
  - Skill: .claude/skills/security-scanner.md

─────────────────────────────────────────────────────────

[CRITICAL-ERR] Missing Error Handling in Async Function
File: src/services/payment.js:127-139
Severity: CRITICAL | Category: Error Handling

Code:
  127 | async function processPayment(orderId, paymentInfo) {
  128 |   const order = await getOrder(orderId);
  129 |   const charge = await stripe.charges.create({
  130 |     amount: order.total,
  131 |     currency: 'usd',
  132 |     source: paymentInfo.token
  133 |   });
  134 |   await updateOrderStatus(orderId, 'paid');
  135 |   return charge;
  136 | }

Issue: No try-catch block, unhandled promise rejections
Impact: Application crash, inconsistent data state, poor UX
Scenarios: Network failure, invalid token, order not found

Fix:
  async function processPayment(orderId, paymentInfo) {
    try {
      const order = await getOrder(orderId);
      if (!order) {
        throw new NotFoundError(`Order ${orderId} not found`);
      }

      const charge = await stripe.charges.create({
        amount: order.total,
        currency: 'usd',
        source: paymentInfo.token
      });

      await updateOrderStatus(orderId, 'paid');
      logger.info(`Payment processed for order ${orderId}`);
      return charge;

    } catch (error) {
      logger.error(`Payment failed for order ${orderId}:`, error);

      // Rollback if needed
      if (charge) {
        await stripe.refunds.create({ charge: charge.id });
      }

      throw new PaymentError('Payment processing failed', {
        cause: error,
        orderId
      });
    }
  }

─────────────────────────────────────────────────────────

🟠 HIGH PRIORITY ISSUES (4) - Strongly Recommend Fixing
═══════════════════════════════════════════════════════════

[HIGH-PERF] N+1 Query Problem
File: src/api/orders/service.js:67-71
Severity: HIGH | Category: Performance

Code:
  67 | async function getOrdersWithCustomers(orderIds) {
  68 |   const orders = await Order.findAll({ where: { id: orderIds }});
  69 |   for (let order of orders) {
  70 |     order.customer = await Customer.findById(order.customerId);
  71 |   }
  72 |   return orders;
  73 | }

Issue: Database queried once per order (1 + N queries)
Impact: For 100 orders: 101 database calls instead of 2
Performance: ~800ms vs ~20ms for 100 orders

Fix:
  async function getOrdersWithCustomers(orderIds) {
    const orders = await Order.findAll({
      where: { id: orderIds },
      include: [{ model: Customer, as: 'customer' }]
    });
    return orders;
  }

Alternative (if include not available):
  const orders = await Order.findAll({ where: { id: orderIds }});
  const customerIds = [...new Set(orders.map(o => o.customerId))];
  const customers = await Customer.findAll({ where: { id: customerIds }});
  const customerMap = new Map(customers.map(c => [c.id, c]));

  orders.forEach(order => {
    order.customer = customerMap.get(order.customerId);
  });
  return orders;

─────────────────────────────────────────────────────────

[HIGH-TEST] Insufficient Test Coverage
File: src/services/discount.js
Severity: HIGH | Category: Testing

Analysis:
  Function: calculateDiscount() - 0% coverage
  Complexity: High (cyclomatic complexity: 8)
  Business Logic: YES (payment calculations)
  Risk Level: HIGH

Missing Test Cases:
  ✗ Standard discount calculation (base case)
  ✗ Premium user discount boost
  ✗ Bulk order bonus threshold (5 items)
  ✗ Edge: cart total = $0
  ✗ Edge: cart total = $100 (boundary)
  ✗ Error: null/undefined cart
  ✗ Error: invalid user tier

Recommendation:
  Add comprehensive test suite before committing.
  This function handles money calculations - must be tested!

Suggested Tests:
  describe('calculateDiscount', () => {
    it('applies 10% base discount', () => {
      const cart = { total: 100, items: [] };
      const user = { premium: false };
      expect(calculateDiscount(cart, user)).toBe(10);
    });

    it('applies 1.5x multiplier for premium users over $100', () => {
      const cart = { total: 200, items: [] };
      const user = { premium: true };
      expect(calculateDiscount(cart, user)).toBe(30); // 20 * 1.5
    });

    // ... more tests
  });

Skill: .claude/skills/test-generator.md can generate full suite

─────────────────────────────────────────────────────────

[HIGH-DOC] Missing Function Documentation
File: src/utils/encryption.js:24-38
Severity: HIGH | Category: Documentation

Code:
  24 | function encryptSensitiveData(data, key) {
  25 |   const iv = crypto.randomBytes(16);
  26 |   const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  27 |   let encrypted = cipher.update(data, 'utf8', 'hex');
  28 |   encrypted += cipher.final('hex');
  29 |   const tag = cipher.getAuthTag();
  30 |   return {
  31 |     encrypted,
  32 |     iv: iv.toString('hex'),
  33 |     tag: tag.toString('hex')
  34 |   };
  35 | }

Issue: Security-critical function with no documentation
Impact: Developers may misuse, not understand key format, IV handling
Risk: Security vulnerabilities from incorrect usage

Required Documentation:
  /**
   * Encrypts sensitive data using AES-256-GCM encryption
   *
   * @param {string} data - The plaintext data to encrypt
   * @param {Buffer} key - 32-byte encryption key (use generateKey())
   * @returns {Object} Encrypted data object
   * @returns {string} returns.encrypted - Hex-encoded ciphertext
   * @returns {string} returns.iv - Hex-encoded initialization vector
   * @returns {string} returns.tag - Hex-encoded authentication tag
   *
   * @throws {TypeError} If data is not a string
   * @throws {Error} If key is not 32 bytes
   *
   * @example
   * const key = generateKey(); // 32 bytes
   * const result = encryptSensitiveData('secret', key);
   * // Store result.encrypted, result.iv, result.tag together
   *
   * @security
   * - Never reuse IV with the same key
   * - Store IV and tag with ciphertext (they're not secret)
   * - Key must be 32 bytes for AES-256
   * - Use decryptSensitiveData() to decrypt
   *
   * @see decryptSensitiveData
   * @see generateKey
   */

Skill: .claude/skills/documentation-generator.md

─────────────────────────────────────────────────────────

[HIGH-QUAL] High Function Complexity
File: src/services/pricing.js:156-198
Severity: HIGH | Category: Code Quality

Metrics:
  Cyclomatic Complexity: 12 (threshold: 10)
  Lines of Code: 43
  Nesting Depth: 5 (threshold: 4)
  Parameters: 4

Code Structure:
  function calculateFinalPrice(item, user, promo, config) {
    // 43 lines with nested if/else and loops
  }

Issues:
  - Too many responsibilities (pricing, discounts, tax, shipping)
  - Deep nesting makes logic hard to follow
  - Difficult to test all branches
  - Hard to maintain and modify

Recommendation: Refactor into smaller functions

  function calculateFinalPrice(item, user, promo, config) {
    const basePrice = getBasePrice(item, config);
    const discount = calculateDiscounts(basePrice, user, promo);
    const tax = calculateTax(basePrice - discount, config);
    const shipping = calculateShipping(item, user, config);

    return {
      base: basePrice,
      discount,
      tax,
      shipping,
      total: basePrice - discount + tax + shipping
    };
  }

  // Each function handles one responsibility
  // Easier to test, understand, and modify

Benefits:
  - Reduces complexity from 12 to ~3 per function
  - Each function has single responsibility
  - Easier to write focused tests
  - More maintainable

─────────────────────────────────────────────────────────

🟡 MEDIUM PRIORITY ISSUES (6) - Consider Fixing
═══════════════════════════════════════════════════════════

[MEDIUM-QUAL] Magic Numbers
File: src/config/limits.js:12-15
└─ Replace hardcoded values with named constants

[MEDIUM-PERF] Inefficient Array Operation
File: src/utils/filters.js:34
└─ Use Set instead of Array.includes() for lookups

[MEDIUM-MAINT] Hardcoded Configuration
File: src/api/client.js:8
└─ Move API endpoint to environment variable

[MEDIUM-SEC] Weak Password Validation
File: src/validators/auth.js:23
└─ Require special characters and length >= 12

[MEDIUM-DOC] Missing README Update
File: README.md
└─ New feature not documented in README

[MEDIUM-BEST] Inconsistent Naming Convention
File: src/models/UserProfile.js
└─ Use camelCase for variables (found snake_case)

─────────────────────────────────────────────────────────

🟢 LOW PRIORITY SUGGESTIONS (3) - Optional Improvements
═══════════════════════════════════════════════════════════

[LOW-QUAL] Consider Using Destructuring
File: src/services/user.js:89

[LOW-PERF] Could Cache This Calculation
File: src/utils/math.js:45

[LOW-STYLE] Prefer Arrow Function Here
File: src/handlers/webhooks.js:67

─────────────────────────────────────────────────────────

📊 REVIEW SUMMARY
═══════════════════════════════════════════════════════════

Overall Assessment: REQUIRES FIXES BEFORE COMMIT

  🔴 Critical:   2 issues  ← MUST FIX
  🟠 High:       4 issues  ← STRONGLY RECOMMEND
  🟡 Medium:     6 issues  ← Consider fixing
  🟢 Low:        3 issues  ← Optional

Code Quality Score: 72/100
Security Score: 40/100 (critical issues present)
Test Coverage: 45% (target: 80%)
Documentation: 60% (target: 90%)

─────────────────────────────────────────────────────────

⚠️  COMMIT STATUS: BLOCKED
═══════════════════════════════════════════════════════════

Action Required:
1. Fix 2 critical issues immediately
2. Strongly recommend fixing 4 high-priority issues
3. Consider addressing medium-priority items
4. Re-run pre-commit-reviewer after fixes

Time Estimate: ~45-60 minutes for critical + high fixes

─────────────────────────────────────────────────────────

💡 HELPFUL RESOURCES
═══════════════════════════════════════════════════════════

Skills Available:
  • .claude/skills/security-scanner.md
    └─ Deep security analysis and fix suggestions

  • .claude/skills/code-reviewer.md
    └─ Code quality best practices and patterns

  • .claude/skills/test-generator.md
    └─ Generate comprehensive test suites

  • .claude/skills/documentation-generator.md
    └─ Auto-generate docs from code

Commands:
  • Review changes: git diff --cached
  • Unstage files: git reset HEAD <file>
  • Fix and restage: git add <file>
  • Skip review (not recommended): git commit --no-verify

Need Help?
  • Ask: "How do I fix the SQL injection in users/controller.js?"
  • Ask: "Generate tests for discount.js"
  • Ask: "Document the encryption.js functions"

═══════════════════════════════════════════════════════════
```

### When No Issues Found

```
═══════════════════════════════════════════════════════════
  PRE-COMMIT COMPREHENSIVE REVIEW
  Model: Sonnet | Thoroughness: High
═══════════════════════════════════════════════════════════

✅ EXCELLENT CODE - READY TO COMMIT

Files Reviewed: 5
Lines Changed: +127 / -34
Review Time: 12.3s

─────────────────────────────────────────────────────────

🎉 ALL CHECKS PASSED
═══════════════════════════════════════════════════════════

✅ Code Quality:      Excellent (95/100)
✅ Security:          No issues found
✅ Performance:       Optimal patterns used
✅ Error Handling:    Comprehensive coverage
✅ Testing:           85% coverage (target: 80%)
✅ Documentation:     Well documented
✅ Maintainability:   High quality code

─────────────────────────────────────────────────────────

🌟 HIGHLIGHTS
═══════════════════════════════════════════════════════════

Well Done:
  • Excellent error handling in payment service
  • Comprehensive test coverage for new features
  • Clear, self-documenting code
  • Proper parameterized queries throughout
  • Good separation of concerns

Minor Notes (Optional):
  • Consider adding JSDoc to utility functions
  • Could extract magic number on line 45 to constant

─────────────────────────────────────────────────────────

✅ COMMIT APPROVED - Proceed with confidence!

═══════════════════════════════════════════════════════════
```

## Integration with Skills

The pre-commit-reviewer agent orchestrates multiple skills for comprehensive review:

### 1. security-scanner (Primary Security)
```
When: Always
Purpose: Deep security vulnerability analysis
Provides: OWASP checks, secret detection, architecture review
Output: Security issues with severity and fix guidance
```

### 2. code-reviewer (Code Quality)
```
When: Always
Purpose: Code quality and best practices analysis
Provides: Structure, readability, patterns, smells
Output: Quality scores and improvement suggestions
```

### 3. test-generator (Test Analysis)
```
When: Testing gaps detected
Purpose: Identify missing tests and generate suggestions
Provides: Coverage analysis, test cases, edge cases
Output: Test recommendations and templates
```

### 4. documentation-generator (Documentation)
```
When: Documentation incomplete
Purpose: Generate/improve code documentation
Provides: JSDoc/docstrings, README updates, API docs
Output: Documentation templates and suggestions
```

### Skill Orchestration Flow

```
Pre-Commit-Reviewer Agent (Orchestrator)
    |
    ├─→ Invokes: security-scanner skill
    │   └─ Returns: Security findings
    │
    ├─→ Invokes: code-reviewer skill
    │   └─ Returns: Code quality findings
    │
    ├─→ Invokes: test-generator skill (if needed)
    │   └─ Returns: Test recommendations
    │
    └─→ Invokes: documentation-generator skill (if needed)
        └─ Returns: Documentation suggestions

Agent synthesizes all findings into unified report
```

## How It Differs from Security-First-Agent

| Aspect | Security-First-Agent | Pre-Commit-Reviewer |
|--------|---------------------|---------------------|
| **Model** | Haiku (fast) | Sonnet (intelligent) |
| **Primary Focus** | Security only | Comprehensive (8 areas) |
| **Analysis Depth** | Pattern matching | Contextual understanding |
| **When to Use** | Every commit | Significant commits |
| **Speed** | 2-5 seconds | 10-30 seconds |
| **Cost per Run** | Low | Medium |
| **Blocking Level** | Critical security only | Configurable |
| **Output Detail** | Brief, focused | Detailed, educational |
| **Context Awareness** | Limited | High (understands data flow) |
| **Learning Value** | Security tips | Full development education |
| **Skill Integration** | security-scanner only | All 4 skills |
| **Best For** | Catching obvious issues fast | Ensuring overall code quality |

### When to Use Which?

**Use security-first-agent when:**
- Making frequent, small commits
- You want fast feedback loops
- You need basic security checking
- Cost optimization is important
- You're in rapid development mode

**Use pre-commit-reviewer when:**
- Completing a feature or significant work
- Preparing for pull request
- Working on critical/sensitive code
- You want to learn and improve
- Before merging to main branches
- You have time for thorough review

**Use both:**
```
Daily workflow:
  1. Make changes
  2. Run security-first-agent (quick check)
  3. Fix any critical issues
  4. Continue working
  5. Feature complete?
     └─→ Run pre-commit-reviewer (thorough review)
  6. Address comprehensive feedback
  7. Commit with confidence
```

## Configuration Options

### Agent Configuration File
Create `.claude/config/pre-commit-reviewer.json`:

```json
{
  "model": "sonnet",
  "blocking": {
    "critical": true,
    "high": false,
    "medium": false,
    "low": false
  },
  "checks": {
    "security": {
      "enabled": true,
      "skill": "security-scanner",
      "blockOn": ["critical", "high"]
    },
    "codeQuality": {
      "enabled": true,
      "skill": "code-reviewer",
      "thresholds": {
        "cyclomaticComplexity": 10,
        "maxFunctionLines": 50,
        "maxNestingDepth": 4,
        "maxParameters": 5
      }
    },
    "performance": {
      "enabled": true,
      "checks": ["algorithm", "database", "memory", "async"]
    },
    "errorHandling": {
      "enabled": true,
      "requireTryCatch": true,
      "requireLogging": true
    },
    "testing": {
      "enabled": true,
      "skill": "test-generator",
      "minimumCoverage": 80,
      "requireTestsFor": ["services", "utils", "api"]
    },
    "documentation": {
      "enabled": true,
      "skill": "documentation-generator",
      "requireJSDoc": true,
      "requireReadmeUpdates": true
    },
    "maintainability": {
      "enabled": true,
      "detectTechnicalDebt": true,
      "suggestRefactoring": true
    },
    "bestPractices": {
      "enabled": true,
      "enforceNamingConventions": true,
      "detectCodeSmells": true
    }
  },
  "output": {
    "format": "detailed",
    "includeExamples": true,
    "includeFixSuggestions": true,
    "showMetrics": true,
    "educationalMode": true
  },
  "scope": {
    "includePatterns": ["src/**/*.js", "lib/**/*.ts", "api/**/*.py"],
    "excludePatterns": [
      "**/*.test.js",
      "**/*.spec.ts",
      "**/__mocks__/**",
      "dist/**",
      "build/**"
    ],
    "maxFilesPerReview": 50,
    "maxLinesPerFile": 1000
  },
  "integrations": {
    "skills": {
      "securityScanner": ".claude/skills/security-scanner.md",
      "codeReviewer": ".claude/skills/code-reviewer.md",
      "testGenerator": ".claude/skills/test-generator.md",
      "documentationGenerator": ".claude/skills/documentation-generator.md"
    }
  },
  "reporting": {
    "saveReports": true,
    "reportDirectory": ".claude/reports/pre-commit",
    "format": "markdown"
  }
}
```

### Severity Configuration

```json
{
  "severityLevels": {
    "critical": {
      "color": "red",
      "block": true,
      "requireFix": true,
      "examples": [
        "Security vulnerabilities",
        "Data loss risks",
        "Production-breaking bugs"
      ]
    },
    "high": {
      "color": "orange",
      "block": false,
      "recommendFix": true,
      "examples": [
        "Performance issues",
        "Missing error handling",
        "Insufficient tests"
      ]
    },
    "medium": {
      "color": "yellow",
      "block": false,
      "suggestFix": true,
      "examples": [
        "Code quality issues",
        "Documentation gaps",
        "Minor best practice violations"
      ]
    },
    "low": {
      "color": "green",
      "block": false,
      "optional": true,
      "examples": [
        "Style preferences",
        "Optional optimizations",
        "Naming improvements"
      ]
    }
  }
}
```

### Per-Project Customization

```json
{
  "projectType": "backend-api",
  "language": "javascript",
  "framework": "express",
  "customChecks": {
    "api": {
      "requireInputValidation": true,
      "requireRateLimiting": true,
      "requireAuthentication": true
    },
    "database": {
      "requireMigrations": true,
      "requireIndexes": true,
      "preventN+1": true
    }
  }
}
```

## Implementation Guide

### Manual Invocation

```bash
# Review current staged changes
claude-code run-agent pre-commit-reviewer

# Review specific files
claude-code run-agent pre-commit-reviewer src/api/users.js src/services/auth.js

# Review with specific configuration
claude-code run-agent pre-commit-reviewer --config .claude/config/strict-review.json

# Review and auto-fix what's possible
claude-code run-agent pre-commit-reviewer --auto-fix

# Generate report only (don't block)
claude-code run-agent pre-commit-reviewer --report-only
```

### Git Hook Integration

For selective use (recommended):

`.git/hooks/pre-commit`:
```bash
#!/bin/bash

# Get current branch
BRANCH=$(git rev-parse --abbrev-ref HEAD)

# Get commit message (if available from commit-msg hook)
COMMIT_MSG_FILE=".git/COMMIT_EDITMSG"

# Run security-first-agent (fast) on every commit
echo "Running security-first-agent..."
claude-code run-agent security-first-agent
SECURITY_EXIT=$?

if [ $SECURITY_EXIT -ne 0 ]; then
  echo "❌ Security check failed"
  exit 1
fi

# Run comprehensive review for specific scenarios
RUN_COMPREHENSIVE=false

# Scenario 1: Merging to main/develop
if [[ "$BRANCH" == "main" || "$BRANCH" == "develop" ]]; then
  RUN_COMPREHENSIVE=true
fi

# Scenario 2: Large commit (many files or lines)
CHANGED_LINES=$(git diff --cached --numstat | awk '{sum+=$1+$2} END {print sum}')
if [ "$CHANGED_LINES" -gt 100 ]; then
  RUN_COMPREHENSIVE=true
fi

# Scenario 3: Explicit flag in commit message
if [ -f "$COMMIT_MSG_FILE" ]; then
  if grep -q "\[comprehensive-review\]" "$COMMIT_MSG_FILE"; then
    RUN_COMPREHENSIVE=true
  fi
fi

# Scenario 4: Critical directories changed
CRITICAL_FILES=$(git diff --cached --name-only | grep -E "(src/services|src/api|lib/security)" | wc -l)
if [ "$CRITICAL_FILES" -gt 0 ]; then
  RUN_COMPREHENSIVE=true
fi

# Run comprehensive review if triggered
if [ "$RUN_COMPREHENSIVE" = true ]; then
  echo ""
  echo "═══════════════════════════════════════════════"
  echo "Running COMPREHENSIVE PRE-COMMIT REVIEW"
  echo "This may take 10-30 seconds..."
  echo "═══════════════════════════════════════════════"
  echo ""

  claude-code run-agent pre-commit-reviewer
  REVIEW_EXIT=$?

  if [ $REVIEW_EXIT -ne 0 ]; then
    echo ""
    echo "❌ Comprehensive review found issues"
    echo ""
    echo "Options:"
    echo "  1. Fix the issues and commit again"
    echo "  2. Skip review: git commit --no-verify (not recommended)"
    echo ""
    exit 1
  fi

  echo ""
  echo "✅ Comprehensive review passed!"
  echo ""
fi

echo "✅ All pre-commit checks passed"
exit 0
```

### VS Code Integration

`.vscode/tasks.json`:
```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Pre-Commit Review",
      "type": "shell",
      "command": "claude-code run-agent pre-commit-reviewer",
      "presentation": {
        "reveal": "always",
        "panel": "new"
      },
      "problemMatcher": []
    },
    {
      "label": "Pre-Commit Review (Current File)",
      "type": "shell",
      "command": "claude-code run-agent pre-commit-reviewer ${file}",
      "presentation": {
        "reveal": "always",
        "panel": "new"
      }
    }
  ]
}
```

`.vscode/settings.json`:
```json
{
  "git.confirmSync": false,
  "git.showCommitInput": true,
  "pre-commit-reviewer.enableAutoReview": true,
  "pre-commit-reviewer.reviewOnSave": false,
  "pre-commit-reviewer.reviewBeforeCommit": true
}
```

## Best Practices

### 1. Use Strategically, Not Always
- Don't run on every tiny commit (that's what security-first-agent is for)
- Use for feature completions, bug fixes, refactoring
- Run before creating pull requests
- Run before merging to main branches

### 2. Review the Review
- Don't blindly accept all suggestions
- Understand the reasoning behind each issue
- Balance idealism with pragmatism
- Consider project context and constraints

### 3. Educate, Don't Just Fix
- Read the explanations in the output
- Understand why something is problematic
- Learn patterns and anti-patterns
- Share learnings with team

### 4. Configure Appropriately
- Adjust severity thresholds for your project
- Customize checks based on language/framework
- Balance thoroughness with practicality
- Update configuration as project matures

### 5. Integrate with Workflow
- Make it easy to run (git hooks, IDE shortcuts)
- Don't make it mandatory if team resists
- Start with reporting mode, then add blocking
- Collect metrics to prove value

### 6. Track and Improve
- Save reports for trend analysis
- Monitor common issues
- Update configuration based on findings
- Use feedback to improve coding practices

### 7. Handle False Positives
- Allow inline suppression comments
- Configure allow-lists for specific patterns
- Report false positives to improve agent
- Document team decisions on ignored warnings

### 8. Performance Optimization
- Limit review scope for large commits
- Cache results for unchanged files
- Run in parallel where possible
- Set appropriate timeouts

## Example Workflows

### Individual Developer Workflow

```bash
# 1. Work on feature
git checkout -b feature/user-authentication

# 2. Make changes
# ... edit files ...

# 3. Quick security check (during development)
git add .
git commit -m "WIP: Adding auth logic"
# security-first-agent runs automatically (fast)

# 4. Feature complete - run comprehensive review
claude-code run-agent pre-commit-reviewer

# 5. Review detailed feedback
# - Fix critical and high-priority issues
# - Consider medium-priority suggestions
# - Note low-priority improvements for later

# 6. Fix issues
# ... make fixes ...

# 7. Re-run review
git add .
claude-code run-agent pre-commit-reviewer

# 8. Commit with confidence
git commit -m "feat: Add user authentication with JWT"

# 9. Create PR
git push origin feature/user-authentication
gh pr create --title "Add user authentication" --body "..."
```

### Team Workflow with PR Integration

```bash
# Local development
git checkout -b feature/payment-processing

# During development: fast checks
# security-first-agent runs on each commit

# Before PR: comprehensive review
claude-code run-agent pre-commit-reviewer --save-report
# Report saved to .claude/reports/pre-commit/2025-11-08-payment-processing.md

# Create PR with review report
gh pr create \
  --title "Add payment processing" \
  --body "$(cat .claude/reports/pre-commit/2025-11-08-payment-processing.md)"

# CI runs pre-commit-reviewer again
# Team reviews both AI feedback and code manually
# Merge with confidence
```

## Metrics and Reporting

### Track These Metrics

```json
{
  "review": {
    "date": "2025-11-08T14:30:00Z",
    "branch": "feature/user-auth",
    "filesReviewed": 8,
    "linesChanged": 247,
    "reviewTime": "18.4s",
    "issues": {
      "critical": 2,
      "high": 4,
      "medium": 6,
      "low": 3,
      "total": 15
    },
    "scores": {
      "codeQuality": 72,
      "security": 40,
      "testCoverage": 45,
      "documentation": 60,
      "overall": 54
    },
    "outcome": "blocked",
    "fixTime": "45-60 minutes"
  }
}
```

### Generate Reports

```bash
# Save detailed report
claude-code run-agent pre-commit-reviewer --save-report

# Generate trend analysis
claude-code analyze-reports --since "2025-10-01"

# Team metrics
claude-code team-metrics --group-by developer

# Common issues
claude-code report-common-issues --last 30-days
```

## Troubleshooting

### Agent Taking Too Long?

```json
{
  "performance": {
    "enableParallelChecks": true,
    "maxReviewTime": 30,
    "skipLargeFiles": true,
    "largeFileThreshold": 1000
  }
}
```

### Too Many False Positives?

```json
{
  "falsePositives": {
    "allowInlineSuppressions": true,
    "suppressionFormat": "// pre-commit-reviewer: ignore [reason]",
    "learnFromFeedback": true
  }
}
```

### Agent Too Strict?

```json
{
  "strictness": "balanced",
  "blocking": {
    "critical": true,
    "high": false
  }
}
```

### Want Faster Reviews?

Consider:
1. Reduce scope (review fewer files at once)
2. Disable some checks
3. Use Haiku for first pass, Sonnet for final review
4. Cache results for unchanged files

## Resources

### Documentation
- [Sonnet Model Guide](https://docs.anthropic.com/claude/models)
- [Code Review Best Practices](https://google.github.io/eng-practices/review/)
- [OWASP Code Review Guide](https://owasp.org/www-project-code-review-guide/)
- [Clean Code Principles](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)

### Related Skills
- `.claude/skills/security-scanner.md` - Security analysis
- `.claude/skills/code-reviewer.md` - Code quality checks
- `.claude/skills/test-generator.md` - Test generation
- `.claude/skills/documentation-generator.md` - Documentation

### Related Agents
- `.claude/agents/security-first-agent.md` - Fast security checks
- `.claude/agents/test-coverage-guardian.md` - Test coverage enforcement
- `.claude/agents/documentation-enforcer.md` - Documentation standards

### Tools and Frameworks
- [ESLint](https://eslint.org/) - JavaScript linting
- [Prettier](https://prettier.io/) - Code formatting
- [SonarQube](https://www.sonarqube.org/) - Code quality platform
- [CodeClimate](https://codeclimate.com/) - Automated code review

### Learning Resources
- [Refactoring Guru](https://refactoring.guru/) - Design patterns and refactoring
- [Thoughtworks Tech Radar](https://www.thoughtworks.com/radar) - Technology trends
- [Martin Fowler's Blog](https://martinfowler.com/) - Software design

---

## Quick Reference

**When to use this agent:**
- Feature complete and ready to commit
- Before creating a pull request
- Working on critical/sensitive code
- Want comprehensive feedback
- Have time for thorough review (10-30s)

**When to use security-first-agent instead:**
- Every small commit
- Need fast feedback (2-5s)
- Just want security check
- Rapid development mode

**Model:** Sonnet (intelligent, thorough)

**Coverage:**
1. Code quality (structure, readability)
2. Security (OWASP, secrets, architecture)
3. Performance (algorithms, queries, optimization)
4. Error handling (exceptions, logging, recovery)
5. Testing (coverage, quality, missing tests)
6. Documentation (comments, docs, README)
7. Maintainability (coupling, technical debt)
8. Best practices (conventions, idioms, standards)

**Output:** Detailed report with examples, fixes, and learning resources

**Skills:** Integrates security-scanner, code-reviewer, test-generator, documentation-generator

**Goal:** Help you write production-quality code and become a better developer
