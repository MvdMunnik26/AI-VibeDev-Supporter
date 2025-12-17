# Documentation Generator Skill

## Purpose
Create comprehensive, clear, and maintainable documentation for code, APIs, and projects following industry best practices.

## When to Use
- Starting new projects
- Creating public APIs
- After significant feature additions
- Before releases
- When onboarding new developers
- Refactoring existing code

## What This Skill Generates

### 1. README Files
- Project overview and purpose
- Installation instructions
- Quick start guide
- Usage examples
- Configuration details
- Contributing guidelines
- License information

### 2. API Documentation
- Endpoint descriptions
- Request/response formats
- Authentication requirements
- Error codes and handling
- Rate limiting
- Examples and use cases

### 3. Code Comments
- Function/method documentation
- Complex algorithm explanations
- Parameter descriptions
- Return value documentation
- Error/exception documentation
- Usage examples

### 4. Architecture Documentation
- System overview
- Component relationships
- Data flow diagrams
- Design decisions (ADRs)
- Technology stack
- Deployment architecture

### 5. User Guides
- Feature documentation
- How-to guides
- Troubleshooting
- FAQ sections
- Best practices
- Common workflows

## Documentation Templates

### README Template

```markdown
# Project Name

Brief description of what this project does and who it's for.

## Features

- Feature 1
- Feature 2
- Feature 3

## Prerequisites

- Node.js 18+
- PostgreSQL 14+
- Other dependencies

## Installation

\`\`\`bash
# Clone repository
git clone <repo-url>
cd project-name

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env with your values

# Run database migrations
npm run migrate

# Start development server
npm run dev
\`\`\`

## Configuration

### Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| DATABASE_URL | PostgreSQL connection | Yes | - |
| API_KEY | External API key | Yes | - |
| PORT | Server port | No | 3000 |

See [.env.example](.env.example) for complete list.

## Usage

### Basic Example

\`\`\`javascript
const client = new Client({ apiKey: 'your-key' });

// Fetch data
const data = await client.getData();
console.log(data);
\`\`\`

### Advanced Example

\`\`\`javascript
// More complex usage
const result = await client.complexOperation({
  option1: true,
  option2: 'value'
});
\`\`\`

## API Reference

See [API.md](./docs/API.md) for complete API documentation.

## Development

### Running Tests

\`\`\`bash
# Unit tests
npm test

# Integration tests
npm run test:integration

# Coverage report
npm run test:coverage
\`\`\`

### Code Style

This project follows [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript).

\`\`\`bash
# Lint code
npm run lint

# Format code
npm run format
\`\`\`

### Building

\`\`\`bash
# Production build
npm run build

# Docker build
docker build -t project-name .
\`\`\`

## Deployment

### Production

\`\`\`bash
# Deploy to production
npm run deploy:prod
\`\`\`

See [DEPLOYMENT.md](./docs/DEPLOYMENT.md) for detailed deployment instructions.

## Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Troubleshooting

### Common Issues

**Issue: Connection timeout**
- Check database connection string
- Ensure database server is running
- Verify network connectivity

**Issue: Authentication fails**
- Verify API key is correct
- Check environment variables loaded
- Ensure key has required permissions

## License

This project is licensed under the MIT License - see [LICENSE](./LICENSE) file for details.

## Acknowledgments

- List contributors
- Credit third-party libraries
- Reference inspiration sources

## Support

- Documentation: https://docs.example.com
- Issues: https://github.com/user/repo/issues
- Email: support@example.com

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for release history.
```

### API Documentation Template

```markdown
# API Documentation

## Base URL

\`\`\`
Production: https://api.example.com/v1
Staging: https://staging-api.example.com/v1
\`\`\`

## Authentication

All API requests require authentication using Bearer tokens:

\`\`\`bash
curl -H "Authorization: Bearer YOUR_API_KEY" \\
  https://api.example.com/v1/users
\`\`\`

## Rate Limiting

- 100 requests per minute per API key
- Headers returned:
  - \`X-RateLimit-Limit\`: Total requests allowed
  - \`X-RateLimit-Remaining\`: Requests remaining
  - \`X-RateLimit-Reset\`: Timestamp when limit resets

## Error Handling

### Error Response Format

\`\`\`json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": {
      "field": "email",
      "value": "invalid-email"
    }
  }
}
\`\`\`

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| VALIDATION_ERROR | 400 | Request validation failed |
| UNAUTHORIZED | 401 | Invalid or missing authentication |
| FORBIDDEN | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource not found |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests |
| INTERNAL_ERROR | 500 | Server error |

## Endpoints

### Users

#### Get User

\`\`\`http
GET /users/:id
\`\`\`

Retrieves a user by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| id | string | Yes | User ID |

**Query Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| include | string | No | Comma-separated relations to include |

**Response:**

\`\`\`json
{
  "id": "user_123",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2024-01-01T00:00:00Z"
}
\`\`\`

**Example:**

\`\`\`bash
curl -H "Authorization: Bearer YOUR_API_KEY" \\
  https://api.example.com/v1/users/user_123
\`\`\`

#### Create User

\`\`\`http
POST /users
\`\`\`

Creates a new user.

**Request Body:**

\`\`\`json
{
  "email": "user@example.com",
  "name": "John Doe",
  "password": "secure_password"
}
\`\`\`

**Response:**

\`\`\`json
{
  "id": "user_123",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2024-01-01T00:00:00Z"
}
\`\`\`

**Example:**

\`\`\`bash
curl -X POST \\
  -H "Authorization: Bearer YOUR_API_KEY" \\
  -H "Content-Type: application/json" \\
  -d '{"email":"user@example.com","name":"John Doe","password":"secure"}' \\
  https://api.example.com/v1/users
\`\`\`

## Webhooks

Configure webhooks to receive real-time notifications:

\`\`\`json
{
  "url": "https://your-domain.com/webhook",
  "events": ["user.created", "user.updated"]
}
\`\`\`

## SDKs

Official SDKs available:
- JavaScript/Node.js: \`npm install @example/sdk\`
- Python: \`pip install example-sdk\`
- Ruby: \`gem install example-sdk\`

## Changelog

### v1.1.0 (2024-01-15)
- Added user profile endpoints
- Improved error messages

### v1.0.0 (2024-01-01)
- Initial release
```

### Function Documentation Template

```javascript
/**
 * Authenticates a user with email and password
 *
 * This function validates credentials against the database,
 * checks if the account is active, and returns a JWT token
 * for authenticated sessions.
 *
 * @param {string} email - User's email address (must be valid format)
 * @param {string} password - Plain text password (will be hashed)
 * @returns {Promise<AuthResult>} Authentication result with token
 * @returns {string} returns.token - JWT authentication token
 * @returns {User} returns.user - Authenticated user object
 *
 * @throws {ValidationError} If email format is invalid
 * @throws {AuthenticationError} If credentials are incorrect
 * @throws {AccountDisabledError} If user account is disabled
 *
 * @example
 * // Basic usage
 * const result = await authenticateUser('user@example.com', 'password123');
 * console.log(result.token); // 'eyJhbGc...'
 *
 * @example
 * // With error handling
 * try {
 *   const result = await authenticateUser(email, password);
 *   setAuthToken(result.token);
 * } catch (error) {
 *   if (error instanceof AuthenticationError) {
 *     showError('Invalid credentials');
 *   }
 * }
 *
 * @see {@link validateEmail} for email validation logic
 * @see {@link hashPassword} for password hashing
 */
async function authenticateUser(email, password) {
  // Implementation
}
```

## Documentation Principles

### 1. Clarity
- Use simple, clear language
- Avoid jargon when possible
- Define technical terms
- Use examples liberally

### 2. Completeness
- Cover all features and edge cases
- Include error scenarios
- Document limitations
- Provide migration guides

### 3. Accuracy
- Keep documentation in sync with code
- Test all examples
- Verify links work
- Update with each release

### 4. Organization
- Logical structure
- Easy navigation
- Table of contents
- Cross-references

### 5. Accessibility
- Clear headings
- Code examples with syntax highlighting
- Visual diagrams when helpful
- Multiple formats (MD, HTML, PDF)

## Documentation Checklist

### For README
- [ ] Clear project description
- [ ] Installation instructions tested
- [ ] Prerequisites listed
- [ ] Quick start example works
- [ ] Configuration documented
- [ ] Links to additional docs
- [ ] License included
- [ ] Contributing guidelines
- [ ] Contact/support info

### For API Documentation
- [ ] All endpoints documented
- [ ] Request/response formats shown
- [ ] Authentication explained
- [ ] Error codes defined
- [ ] Rate limits documented
- [ ] Examples provided and tested
- [ ] SDKs referenced
- [ ] Changelog maintained

### For Code Comments
- [ ] Public functions documented
- [ ] Complex logic explained
- [ ] Parameters described
- [ ] Return values documented
- [ ] Exceptions listed
- [ ] Examples provided
- [ ] Links to related functions

### For Architecture Docs
- [ ] System overview clear
- [ ] Components explained
- [ ] Data flow documented
- [ ] Design decisions recorded (ADRs)
- [ ] Deployment process described
- [ ] Diagrams included
- [ ] Security considerations noted

## Common Documentation Issues

### 1. Outdated Documentation
**Problem:** Docs don't match current code
**Solution:**
- Update docs with code changes
- Automate doc generation where possible
- Review docs in PR process

### 2. Missing Examples
**Problem:** Concepts explained but no practical examples
**Solution:**
- Add code examples for each feature
- Include common use cases
- Show error handling

### 3. Assumed Knowledge
**Problem:** Documentation assumes too much knowledge
**Solution:**
- Define technical terms
- Link to prerequisite docs
- Provide glossary

### 4. Poor Organization
**Problem:** Hard to find information
**Solution:**
- Clear table of contents
- Logical structure
- Search functionality
- Cross-references

## Tools and Automation

### Documentation Generators
- **JSDoc** - JavaScript documentation
- **Sphinx** - Python documentation
- **Javadoc** - Java documentation
- **godoc** - Go documentation
- **Swagger/OpenAPI** - API documentation

### Markdown Tools
- **MkDocs** - Static site from Markdown
- **Docusaurus** - Documentation websites
- **GitBook** - Knowledge base

### Diagram Tools
- **Mermaid** - Diagrams in Markdown
- **PlantUML** - UML diagrams
- **Draw.io** - Visual diagrams

## Integration

Works with:
- `code-reviewer` - Ensures documentation exists
- `documentation-guardian` agent - Monitors doc quality
- `git-workflow-helper` - Reminds to update docs

## Best Practices

1. **Write for Your Audience**: Know who will read the docs
2. **Test Your Examples**: Every code example should work
3. **Use Visual Aids**: Diagrams help explain complex concepts
4. **Keep It Updated**: Documentation rots quickly
5. **Make It Searchable**: Good organization and keywords
6. **Version Your Docs**: Match docs to code versions
7. **Get Feedback**: Ask users what's unclear

## Resources

- [Write the Docs](https://www.writethedocs.org/)
- [Google Developer Documentation Style Guide](https://developers.google.com/style)
- [Microsoft Writing Style Guide](https://docs.microsoft.com/en-us/style-guide/welcome/)
- [GitLab Documentation Style Guide](https://docs.gitlab.com/ee/development/documentation/styleguide/)
- [OpenAPI Specification](https://swagger.io/specification/)
