# Phase 2 MCP Server Setup

This guide covers installing and configuring the Phase 2 MCP servers for enhanced development capabilities.

## Phase 2 MCP Servers

### 1. @modelcontextprotocol/server-postgres
**Purpose:** Secure database interactions with parameterized queries

### 2. @modelcontextprotocol/server-memory
**Purpose:** Maintain context about your project decisions and patterns

### 3. mcp-server-git
**Purpose:** Advanced git operations with safety guardrails

---

## Prerequisites

- Phase 1 MCPs installed and working
- PostgreSQL database (optional, for postgres MCP)
- Node.js and npm installed

---

## Configuration

### Update .env.example

Add these to your `.env.example`:

```bash
# Phase 2 MCP Servers

# PostgreSQL MCP (if using database)
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Memory MCP (uses local storage by default)
# No additional env vars needed

# Git MCP (uses current repository)
# No additional env vars needed
```

### Update claude_desktop_config.example.json

Add Phase 2 MCPs to your configuration:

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
    }
  }
}
```

---

## Detailed Setup

### 1. PostgreSQL MCP Server

**Installation:**
```bash
npx -y @modelcontextprotocol/server-postgres
```

**Configuration:**

1. Add to your `.env`:
```bash
DATABASE_URL=postgresql://username:password@host:port/database
```

2. Update your actual `claude_desktop_config.json` (NOT the example):
```json
"postgres": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://user:password@localhost:5432/mydb"]
}
```

**Features:**
- Execute SQL queries safely
- Parameterized queries prevent SQL injection
- Read-only mode available
- Connection pooling
- Transaction support

**Usage Examples:**

```sql
-- Safe parameterized query
SELECT * FROM users WHERE id = $1

-- Transaction support
BEGIN;
INSERT INTO orders (user_id, total) VALUES ($1, $2);
UPDATE inventory SET quantity = quantity - $3 WHERE product_id = $4;
COMMIT;
```

**Security Notes:**
- Always use parameterized queries
- Never concatenate user input into SQL
- Use read-only user for development
- Limit database permissions
- Never commit DATABASE_URL with real credentials

---

### 2. Memory MCP Server

**Installation:**
```bash
npx -y @modelcontextprotocol/server-memory
```

**Configuration:**

No environment variables needed. Add to `claude_desktop_config.json`:

```json
"memory": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-memory"]
}
```

**Features:**
- Persistent context across sessions
- Remember project decisions
- Store coding patterns and preferences
- Maintain conversation history
- Project-specific knowledge base

**Usage Examples:**

```
Store project decision:
"Remember: We're using PostgreSQL for the main database and Redis for caching"

Recall decision:
"What database are we using?"
→ "PostgreSQL for main database, Redis for caching"

Store coding preference:
"Remember: In this project, we use Zod for validation, not Joi"

Store architecture decision:
"Remember: We decided to use microservices architecture with API Gateway pattern"
```

**What to Store:**
- Architecture decisions
- Technology choices
- Coding conventions
- API design patterns
- Database schema decisions
- Deployment configurations
- Third-party service credentials (names, not actual keys)
- Team preferences

**Benefits:**
- Claude remembers your project context
- Consistent recommendations across sessions
- No need to repeat information
- Maintains project knowledge base

---

### 3. Git MCP Server

**Installation:**
```bash
npm install -g mcp-server-git
# or
npx mcp-server-git
```

**Configuration:**

1. Add to your `.env`:
```bash
GIT_REPOSITORY_PATH=/path/to/your/repository
```

2. Update `claude_desktop_config.json`:
```json
"git": {
  "command": "npx",
  "args": ["-y", "mcp-server-git", "--repository", "/path/to/your/repo"]
}
```

**Features:**
- Advanced git operations
- Branch management
- Commit history analysis
- Diff viewing
- Merge conflict resolution
- Safety guardrails (no force push to main)
- Stash management

**Usage Examples:**

```bash
# Analyze commit history
"Show me commits that modified authentication code"

# Safe branch operations
"Create a feature branch for user-profiles"

# View detailed diffs
"Show me what changed in the last 5 commits"

# Merge conflict help
"Help me resolve these merge conflicts"

# Stash management
"Stash my current work and switch to hotfix branch"
```

**Safety Features:**
- Prevents force push to protected branches
- Confirms destructive operations
- Validates branch names
- Checks for uncommitted changes
- Warns about detached HEAD state

---

## Verification

After configuring all Phase 2 MCPs, restart Claude Desktop and verify:

### Check MCP Connections

In Claude Code, you should see:
- ✅ postgres - Database access
- ✅ memory - Context storage
- ✅ git - Advanced git operations

### Test Each MCP

**Test PostgreSQL:**
```
"Connect to the database and show me the tables"
```

**Test Memory:**
```
"Remember: This project uses React with TypeScript and Vite"
Then later:
"What frontend stack are we using?"
```

**Test Git:**
```
"Show me the last 3 commits"
```

---

## Troubleshooting

### PostgreSQL MCP

**Issue:** Connection failed
- Verify DATABASE_URL is correct
- Check PostgreSQL server is running
- Test connection with psql client
- Verify user has proper permissions

**Issue:** Permission denied
- Check database user permissions
- Use read-only user for safety
- Verify connection from host machine

### Memory MCP

**Issue:** Not remembering context
- Restart Claude Desktop
- Check MCP is connected
- Try explicit "Remember:" commands
- Clear and rebuild memory if needed

### Git MCP

**Issue:** Repository not found
- Verify GIT_REPOSITORY_PATH is correct
- Use absolute paths
- Ensure repository is initialized
- Check file permissions

---

## Best Practices

### PostgreSQL MCP
1. **Use Read-Only User for Development**
   ```sql
   CREATE USER readonly_user WITH PASSWORD 'secure_password';
   GRANT CONNECT ON DATABASE mydb TO readonly_user;
   GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;
   ```

2. **Always Use Parameterized Queries**
   ```sql
   -- Good
   SELECT * FROM users WHERE email = $1

   -- Bad (SQL injection risk)
   SELECT * FROM users WHERE email = 'user_input'
   ```

3. **Limit Exposed Data**
   - Don't query sensitive fields in development
   - Use views to restrict data access
   - Hash or mask PII data

### Memory MCP
1. **Be Explicit**
   - Use "Remember:" prefix for important info
   - Confirm what was stored
   - Review stored memories periodically

2. **Organize Information**
   - Categorize decisions
   - Update when things change
   - Delete outdated information

3. **Don't Store Secrets**
   - Never store actual API keys
   - Store names of services, not credentials
   - Use for architecture, not secrets

### Git MCP
1. **Review Before Executing**
   - Check what git command will run
   - Verify branch names
   - Confirm destructive operations

2. **Keep Commits Clean**
   - Use for viewing history
   - Analyze changes before committing
   - Understand what's being changed

3. **Stay on Branches**
   - Avoid detached HEAD
   - Create feature branches
   - Keep main branch clean

---

## Integration with Phase 2 Skills

### code-reviewer + postgres
- Review database queries for SQL injection
- Check for N+1 query problems
- Verify proper transaction usage

### documentation-generator + memory
- Use stored decisions for documentation
- Reference architecture choices
- Maintain consistent terminology

### test-generator + postgres
- Generate database integration tests
- Mock database calls appropriately
- Test parameterized queries

---

## Security Considerations

### PostgreSQL
- ❌ Never commit DATABASE_URL with real credentials
- ✅ Use environment variables
- ✅ Use read-only users when possible
- ✅ Limit database permissions
- ✅ Use SSL for database connections

### Memory
- ❌ Don't store actual secrets or credentials
- ✅ Store architecture decisions
- ✅ Remember coding preferences
- ✅ Keep memory up to date

### Git
- ❌ Don't bypass safety guardrails
- ✅ Review diffs before committing
- ✅ Use branches for features
- ✅ Follow git-workflow-helper guidance

---

## Resources

### MCP Documentation
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [PostgreSQL MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres)
- [Memory MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)

### Related Guides
- Phase 1: `SETUP.md`
- Database Security: `OWASP Database Security Cheat Sheet`
- Git Best Practices: `.claude/skills/git-workflow-helper.md`

---

## Next Steps

Once Phase 2 MCPs are installed:
1. Create Phase 2 agents (pre-commit-reviewer, documentation-guardian)
2. Test integration with Phase 2 skills
3. Update DEVELOPMENT_PLAN.md
4. Proceed to Phase 3

---

**Phase 2 MCP Setup: Complete when all servers are connected and verified ✅**
