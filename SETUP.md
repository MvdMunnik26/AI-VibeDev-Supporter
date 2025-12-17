# Setup Guide

This guide will help you set up your AI-assisted development environment securely.

## Prerequisites

- Node.js (v18 or higher)
- Git
- Claude Code (Claude Desktop with code capabilities)

## Step 1: Clone the Repository

```bash
git clone <your-repo-url>
cd AI-Dev-Setup
```

## Step 2: Configure Environment Variables

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` and fill in your values:
   - `GITHUB_PERSONAL_ACCESS_TOKEN`: Create at https://github.com/settings/tokens
     - Required scopes: `repo`, `read:org`, `read:user`
   - `BRAVE_API_KEY` (optional): Get from https://brave.com/search/api/
   - `FILESYSTEM_ALLOWED_PATHS`: Comma-separated paths you want Claude to access
     - Example: `/home/user/projects,/home/user/documents`
     - Windows: `C:\\Users\\YourName\\projects,D:\\workspace`

## Step 3: Configure Claude Desktop

1. Locate your Claude Desktop config file:
   - **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
   - **Linux**: `~/.config/Claude/claude_desktop_config.json`

2. Copy the example configuration:
   ```bash
   cp claude_desktop_config.example.json claude_desktop_config.json
   ```

3. Replace the placeholders in `claude_desktop_config.json` with actual values from your `.env` file

4. Copy the completed configuration to your Claude Desktop config location

**Important:**
- The `claude_desktop_config.json` file in your Claude config directory should contain actual values, NOT environment variable placeholders
- Never commit your actual `claude_desktop_config.json` with real tokens to version control
- Keep your `.env` file secure and never commit it

## Step 4: Restart Claude Desktop

After updating the configuration:
1. Completely quit Claude Desktop
2. Restart the application
3. The MCP servers will automatically connect

## Step 5: Verify Installation

In Claude Code, you should see these MCP servers connected:
- `github` - GitHub repository access
- `filesystem` - Local file system access (limited to allowed paths)
- `brave-search` - Web search for documentation (if API key provided)

## Security Best Practices

### Never Commit These Files:
- `.env` - Contains your actual secrets
- Any file with real API keys, tokens, or passwords
- Your actual Claude Desktop config with real values

### Always Commit These Files:
- `.env.example` - Template with placeholder values
- `claude_desktop_config.example.json` - Template configuration
- `.gitignore` - Ensures secrets aren't accidentally committed

### Creating GitHub Personal Access Token

1. Go to https://github.com/settings/tokens
2. Click "Generate new token" → "Generate new token (classic)"
3. Give it a descriptive name: "Claude Code - AI Dev Setup"
4. Select scopes:
   - `repo` (Full control of private repositories)
   - `read:org` (Read org and team membership)
   - `read:user` (Read user profile data)
5. Click "Generate token"
6. Copy the token immediately (you won't see it again)
7. Add it to your `.env` file

### Optional: Brave Search API Key

The Brave Search API is useful for finding documentation and solutions:
1. Go to https://brave.com/search/api/
2. Sign up for a free account
3. Get your API key
4. Add it to your `.env` file

Note: Brave Search is optional. Claude Code will work without it.

## Troubleshooting

### MCP Servers Not Connecting

1. Check Claude Desktop logs:
   - **macOS**: `~/Library/Logs/Claude/`
   - **Windows**: `%APPDATA%\Claude\logs\`
   - **Linux**: `~/.config/Claude/logs/`

2. Verify your config file has valid JSON (use a JSON validator)

3. Ensure Node.js is installed and in your PATH:
   ```bash
   node --version
   ```

4. Try running the MCP server manually to test:
   ```bash
   npx -y @modelcontextprotocol/server-github
   ```

### Permission Errors

If you get filesystem permission errors:
1. Check the paths in `FILESYSTEM_ALLOWED_PATHS` exist
2. Ensure you have read/write permissions to those directories
3. On Windows, use double backslashes: `C:\\Users\\YourName\\projects`

## Next Steps

Once setup is complete:
1. Review the `DEVELOPMENT_PLAN.md` for the full roadmap
2. Start with Phase 1: Creating security scanning skills
3. Follow the guided approach to build your AI development environment

## Getting Help

- Claude Code Documentation: https://docs.claude.com/en/docs/claude-code
- MCP Documentation: https://modelcontextprotocol.io/
- Report issues: Create an issue in this repository
