# Linear MCP Setup Guide

This guide walks you through connecting Claude Code to Linear.app using the Model Context Protocol (MCP).

## Prerequisites

- A Linear.app account with access to your team's workspace
- Claude Code installed and configured
- Node.js 18+ installed (for the MCP server)

## Step 1: Create a Linear API Key

1. Go to [Linear Settings](https://linear.app/settings/api)
2. Click **"Create new API key"**
3. Name it something descriptive: `claude-code-mcp`
4. Copy the generated key immediately (it won't be shown again)
5. Store it securely (you'll need it in Step 3)

### API Key Permissions

The API key inherits your user permissions. For full workflow support, ensure you have:
- Read access to issues, projects, and initiatives
- Write access if you want Claude to update issue status

## Step 2: Install the Linear MCP Server

There are two options for the Linear MCP server:

### Option A: Official Linear MCP (Recommended)

```bash
# Install globally
npm install -g @anthropic/mcp-server-linear

# Or use npx (no installation needed)
npx @anthropic/mcp-server-linear
```

### Option B: Community Linear MCP

If the official one isn't available:

```bash
npm install -g @modelcontextprotocol/server-linear
```

## Step 3: Configure Claude Code

Add the Linear MCP server to your Claude Code configuration.

### Location of Config File

- **macOS**: `~/.config/claude-code/config.json`
- **Linux**: `~/.config/claude-code/config.json`
- **Windows**: `%APPDATA%\claude-code\config.json`

### Configuration

Add or update the `mcpServers` section:

```json
{
  "mcpServers": {
    "linear": {
      "command": "npx",
      "args": ["@anthropic/mcp-server-linear"],
      "env": {
        "LINEAR_API_KEY": "lin_api_xxxxxxxxxxxxx"
      }
    }
  }
}
```

**Security Note**: Instead of putting the API key directly in the config, you can use environment variables:

```json
{
  "mcpServers": {
    "linear": {
      "command": "npx",
      "args": ["@anthropic/mcp-server-linear"],
      "env": {
        "LINEAR_API_KEY": "${LINEAR_API_KEY}"
      }
    }
  }
}
```

Then set the environment variable in your shell profile:

```bash
# Add to ~/.zshrc or ~/.bashrc
export LINEAR_API_KEY="lin_api_xxxxxxxxxxxxx"
```

## Step 4: Verify the Connection

Restart Claude Code and verify the Linear MCP is connected:

```
/mcp
```

You should see `linear` listed as an available MCP server.

### Test the Connection

Ask Claude to fetch a Linear issue:

```
Can you get the details of issue LIN-123?
```

If configured correctly, Claude will use the Linear MCP to fetch the issue.

## Available Linear MCP Tools

Once connected, Claude Code has access to these Linear tools:

| Tool | Description |
|------|-------------|
| `linear_get_issue` | Get details of a specific issue by ID |
| `linear_search_issues` | Search issues with filters |
| `linear_get_project` | Get project details and issues |
| `linear_get_initiative` | Get initiative/roadmap details |
| `linear_list_teams` | List all teams in workspace |
| `linear_get_user` | Get user information |
| `linear_update_issue` | Update issue status/assignee |
| `linear_create_comment` | Add comments to issues |

## Troubleshooting

### "MCP server not found"

1. Ensure the npm package is installed:
   ```bash
   npm list -g @anthropic/mcp-server-linear
   ```

2. Check the command path is correct in config

3. Try using the full path to npx:
   ```json
   "command": "/usr/local/bin/npx"
   ```

### "Authentication failed"

1. Verify your API key is correct
2. Check the key hasn't expired
3. Ensure the environment variable is set:
   ```bash
   echo $LINEAR_API_KEY
   ```

### "Permission denied"

Your Linear API key may not have access to the requested resource. Check:
- You have access to the team/project
- The issue exists and isn't archived

### Connection Timeout

Linear's API may be slow. Try:
1. Increase timeout in config (if supported)
2. Check Linear's status page
3. Retry the request

## Alternative: Direct API Access

If MCP setup is problematic, Claude Code can use Linear's GraphQL API directly via curl:

```bash
curl -X POST https://api.linear.app/graphql \
  -H "Authorization: $LINEAR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "{ issue(id: \"LIN-123\") { title description state { name } } }"}'
```

This is less elegant but works without MCP configuration.

## Next Steps

Once Linear is connected:

1. Read the [Context Gathering](../workflows/01-context-gathering.md) workflow
2. Try fetching a real task from your Linear board
3. Follow the complete workflow for your first task
