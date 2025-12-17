# AI-Dev-Setup Installation Status

**Installation Date:** 2025-11-08
**Status:** In Progress

---

## ✅ Completed Steps

### 1. Configuration Files Created
- ✅ `.env` file created with credentials
- ✅ Claude Desktop config updated with all MCPs
- ✅ Backup created: `claude_desktop_config_BACKUP.json`

### 2. MCP Servers Configured

**Your Existing MCPs (Preserved):**
- ✅ sophos-utm
- ✅ revit-mcp
- ✅ n8n
- ✅ proxmox
- ✅ hubitat

**Phase 1 MCPs (Foundation):**
- ✅ github - GitHub API integration
- ✅ filesystem - File access (z:\mcpservers, z:\claudeenabled)
- ✅ brave-search - Documentation search

**Phase 2 MCPs (Quality):**
- ✅ postgres - Database access (needs connection string update)
- ✅ memory - Project context storage
- ✅ git - Advanced git operations

**Phase 3 MCPs (Deployment):**
- ⚠️ docker - Needs proper MCP package
- ⚠️ linter - Needs proper MCP package

---

## ⚠️ Action Required

### 1. Restart Claude Desktop
**IMPORTANT:** You must restart Claude Desktop for the MCP changes to take effect.

**Steps:**
1. Completely quit Claude Desktop (File → Exit or Alt+F4)
2. Reopen Claude Desktop
3. MCPs will automatically connect

### 2. Update PostgreSQL Connection
The postgres MCP currently has a placeholder connection string.

**To update:**
Edit: `C:\Users\mvdmu\AppData\Roaming\Claude\claude_desktop_config.json`

Find the postgres section and update with your actual credentials:
```json
"postgres": {
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://USERNAME:PASSWORD@192.168.1.7:5432/DATABASE_NAME"]
}
```

### 3. Docker & Linter MCPs
These MCPs may not exist as standard packages. Options:

**Option A:** Remove them if not needed
**Option B:** Find community implementations
**Option C:** Build custom MCPs following MCP documentation

To remove, edit the config file and delete the docker and linter sections.

### 4. Test GitHub Token
The GitHub token in the config may be expired. To create a new one:

1. Go to: https://github.com/settings/tokens/new
2. Name: "Claude Code - AI Dev Setup"
3. Scopes: `repo`, `read:org`, `read:user`
4. Copy new token
5. Update in both:
   - `claude_desktop_config.json`
   - `.env` file

---

## 📋 Skills & Agents Already Available

All skills and agents are now in your project directory!

**Location:** `z:\claudeprojects\AI-Dev-Setup\.claude\`

**Skills (10):**
- security-scanner
- env-validator
- git-workflow-helper
- code-reviewer
- documentation-generator
- test-generator
- ci-cd-setup
- dependency-auditor
- license-checker
- accessibility-checker

**Agents (5):**
- security-first-agent (Haiku)
- pre-commit-reviewer (Sonnet)
- documentation-guardian (Haiku)
- dependency-safety-agent (Haiku)
- github-pr-assistant (Sonnet)

**How to use:** Simply reference them in your conversations:
- "Use the security-scanner skill to check this code"
- "Run the pre-commit-reviewer agent on my changes"
- "Use documentation-generator to create a README"

---

## 🧪 Testing the Setup

After restarting Claude Desktop, test each MCP:

### Test Phase 1 MCPs
```
Test 1: "List files in z:\claudeprojects" (filesystem MCP)
Test 2: "Search GitHub for my repositories" (github MCP)
Test 3: "Search Brave for React documentation" (brave-search MCP)
```

### Test Phase 2 MCPs
```
Test 4: "Show database tables" (postgres MCP - after connection string update)
Test 5: "Remember: This project uses React with TypeScript" (memory MCP)
Test 6: "Show recent git commits in this repository" (git MCP)
```

### Check MCP Status
In Claude Desktop, you should see MCP indicators showing connected servers.

---

## 📚 Using the Framework

### Quick Start
1. Read: `STARTING_NEW_PROJECTS.md` for new project checklist
2. Read: `PROJECT_COMPLETE.md` for complete overview
3. Use skills by name in conversations

### Example Workflows

**Security Check:**
```
"Use security-scanner on myfile.js"
```

**Code Review:**
```
"Use pre-commit-reviewer agent to review my staged changes"
```

**Generate Tests:**
```
"Use test-generator to create tests for UserService"
```

**Create Documentation:**
```
"Use documentation-generator to create API docs for /users endpoint"
```

**Setup CI/CD:**
```
"Use ci-cd-setup to create a GitHub Actions pipeline"
```

---

## 🔧 Troubleshooting

### MCPs Not Connecting
1. Check Claude Desktop logs: `%APPDATA%\Claude\logs\`
2. Verify JSON syntax in config file
3. Ensure npx/node are in PATH
4. Try running MCP manually: `npx -y @modelcontextprotocol/server-github`

### Skills Not Found
Skills are markdown files in `.claude/skills/` and `.claude/agents/`.
Claude Code automatically reads them from your project directory.

### Permission Errors
Ensure Claude has access to the directories specified in filesystem MCP.

---

## 📝 Next Steps

1. **Restart Claude Desktop** ← DO THIS NOW!
2. Test MCP connections
3. Try using a skill: "Use security-scanner to check this code"
4. Update PostgreSQL connection if needed
5. Remove or fix docker/linter MCPs
6. Start using the framework in your development!

---

## 🎉 You're Almost Ready!

Once Claude Desktop is restarted and MCPs are connected, you'll have:
- ✅ 10 powerful development skills
- ✅ 5 intelligent agents (2 Haiku, 3 Sonnet)
- ✅ 8+ MCP servers (your existing + new framework ones)
- ✅ Complete AI-assisted development framework

**Just restart Claude Desktop and you're good to go!**

---

## Support

- **Framework Documentation:** All `.md` files in this directory
- **MCP Documentation:** https://modelcontextprotocol.io/
- **Claude Code Docs:** https://docs.claude.com/en/docs/claude-code
- **Issues:** Check logs in `%APPDATA%\Claude\logs\`
