# Model Context Protocol (MCP) Integration with iblai-js

This guide shows you how to connect your AI development tools to your `iblai-js` project using the Model Context Protocol (MCP). MCP enables AI assistants to understand your codebase context, making development faster and more accurate.

## What is Model Context Protocol?

[Model Context Protocol](https://modelcontextprotocol.io) is an open protocol that connects AI assistants (like Claude Desktop, Cursor, or VS Code Copilot) to external data sources and tools. When working with `iblai-js`, MCP allows AI assistants to:

- Access your project structure and files
- Understand the SDK's API documentation
- Provide context-aware code suggestions
- Help debug issues with full project context
- Generate code that follows project conventions

## Prerequisites

- Node.js >= 18.0.0
- pnpm >= 9.0.0
- One of the following AI development tools:
  - [Claude Desktop](https://claude.ai/download)
  - [Cursor IDE](https://cursor.sh/)
  - [VS Code](https://code.visualstudio.com/) with Copilot

---

## Setup Guide

### Option 1: Using Claude Desktop (Recommended for Beginners)

Claude Desktop has native MCP support and is the easiest way to get started.

#### 1. Install Claude Desktop

Download and install from [claude.ai/download](https://claude.ai/download).

#### 2. Configure MCP for Your Project

Open your Claude Desktop configuration file:

**macOS/Linux:**
```bash
code ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

**Windows:**
```bash
code %APPDATA%\Claude\claude_desktop_config.json
```

#### 3. Add Filesystem Access to Your Project

Add the following configuration to enable Claude to access your `iblai-js` project:

```json
{
  "mcpServers": {
    "iblai-js-filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\Don\\Desktop\\Intern\\iblai-js"
      ]
    }
  }
}
```

> **Important:** Replace the path with your actual project path. Use forward slashes `/` on macOS/Linux and double backslashes `\\` on Windows.

#### 4. Restart Claude Desktop

Close and reopen Claude Desktop for the changes to take effect.

#### 5. Verify Connection

In Claude Desktop, start a new conversation and ask:
```
Can you list the main folders in my iblai-js project?
```

If successful, Claude will show your project structure.

---

### Option 2: Using Cursor IDE

Cursor has built-in MCP support and provides a seamless coding experience.

#### 1. Install Cursor

Download from [cursor.sh](https://cursor.sh/) and install.

#### 2. Open Your Project

```bash
cd C:\Users\Don\Desktop\Intern\iblai-js
cursor .
```

#### 3. Enable MCP in Cursor

Cursor automatically indexes your project, but you can enhance it with MCP servers.

Open Cursor Settings (`Ctrl/Cmd + ,`) → Search for "MCP" → Enable Model Context Protocol.

#### 4. Configure MCP Servers

Create or edit `.cursor/mcp.json` in your project root:

```json
{
  "mcpServers": {
    "iblai-js-docs": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\Don\\Desktop\\Intern\\iblai-js\\docs"
      ]
    },
    "iblai-js-packages": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\Don\\Desktop\\Intern\\iblai-js\\packages"
      ]
    }
  }
}
```

#### 5. Verify in Cursor

Ask Cursor AI:
```
What providers are available in the iblai-js SDK?
```

---

### Option 3: Using VS Code with GitHub Copilot

VS Code supports MCP through configuration files.

#### 1. Install Required Extensions

- [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)
- [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat)

#### 2. Configure MCP

**Method 1: User Configuration (Global)**

Press `Ctrl + Shift + P`, type `MCP: Open User Configuration`, and add:

```json
{
  "servers": {
    "iblai-js": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\Don\\Desktop\\Intern\\iblai-js"
      ]
    }
  }
}
```

**Method 2: Workspace Configuration (Project-Specific)**

Create `.vscode/mcp.json` in your workspace:

```json
{
  "mcp": {
    "servers": {
      "iblai-js": {
        "command": "npx",
        "args": [
          "-y",
          "@modelcontextprotocol/server-filesystem",
          "${workspaceFolder}"
        ]
      }
    }
  }
}
```

> **Tip:** Using `${workspaceFolder}` makes the configuration portable for team members.

#### 3. Reload VS Code

Press `Ctrl + Shift + P` → `Developer: Reload Window`

---

## Useful MCP Servers for iblai-js Development

### 1. Filesystem Server (Essential)

Provides file read/write access to your project.

```json
{
  "command": "npx",
  "args": [
    "-y",
    "@modelcontextprotocol/server-filesystem",
    "/path/to/iblai-js"
  ]
}
```

**Use Cases:**
- Reading source code files
- Analyzing project structure
- Searching through documentation
- Understanding file dependencies

### 2. Git Server (Recommended)

Enables AI to understand git history and changes.

```json
{
  "command": "npx",
  "args": [
    "-y",
    "@modelcontextprotocol/server-git",
    "--repository",
    "/path/to/iblai-js"
  ]
}
```

**Use Cases:**
- Checking recent changes
- Understanding commit history
- Generating commit messages
- Reviewing PRs

### 3. GitHub Server (Optional)

Connect to GitHub for issue tracking and PRs.

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token_here"
  }
}
```

**Use Cases:**
- Fetching GitHub issues (like Issue #7, #12)
- Creating pull requests
- Commenting on issues
- Checking CI/CD status

---

## Practical AI Prompts for iblai-js Development

Once MCP is configured, use these prompts to enhance your workflow:

### Understanding the SDK

```
Analyze the provider structure in packages/iblai-js/src/web-utils/. 
How do AuthProvider, TenantProvider, and MentorProvider work together?
```

### Finding Components

```
Search for all story files (*.stories.tsx) in the project. 
What UI components are documented in Storybook?
```

### Debugging Issues

```
Look at Issue #7 in the GitHub repo. Based on the quickstart documentation 
in docs/quickstart/README.md, what's the correct way to initialize the data layer?
```

### Adding Features

```
I need to add a new hook similar to useChatV2. 
Show me the pattern used in existing hooks in src/web-utils/.
```

### Understanding Dependencies

```
Read package.json and explain the peer dependencies. 
Why does this SDK require React 19?
```

---

## Troubleshooting

### MCP Server Not Connecting

**Problem:** AI assistant doesn't see your project files.

**Solution:**
1. Check that the path in your config uses the correct format (backslashes on Windows)
2. Ensure the path exists: `dir "C:\Users\Don\Desktop\Intern\iblai-js"` (Windows) or `ls /path/to/iblai-js` (Mac/Linux)
3. Restart your AI tool after changing configuration
4. Check AI tool logs for MCP errors

### Permission Errors

**Problem:** "Access denied" or "Permission denied" errors.

**Solution:**
1. On Windows, run your AI tool as administrator (right-click → Run as administrator)
2. On Mac/Linux, check folder permissions: `chmod -R 755 /path/to/iblai-js`
3. Ensure your user account has read access to the project folder

### Slow AI Responses

**Problem:** AI takes a long time to respond with MCP enabled.

**Solution:**
1. Limit MCP access to specific folders:
   ```json
   {
     "command": "npx",
     "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/iblai-js/packages"]
   }
   ```
2. Exclude large folders like `node_modules` and `dist`:
   - These are typically ignored by default, but check your configuration
3. Use multiple specific MCP servers instead of one broad server

### npx Commands Failing

**Problem:** `npx: command not found` or similar errors.

**Solution:**
1. Ensure Node.js is installed: `node --version`
2. Ensure npm is in your PATH: `npm --version`
3. Try using full path to npx:
   - Windows: `C:\Program Files\nodejs\npx.cmd`
   - Mac/Linux: `/usr/local/bin/npx`

---

## Advanced Configuration

### Combining Multiple MCP Servers

You can run multiple MCP servers simultaneously for enhanced functionality:

```json
{
  "mcpServers": {
    "iblai-js-filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/iblai-js"]
    },
    "iblai-js-git": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-git", "--repository", "/path/to/iblai-js"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

### Using Environment Variables

For sensitive data (like API tokens), use environment variables:

**Windows (.env file):**
```env
GITHUB_TOKEN=ghp_your_token_here
```

**Configuration:**
```json
{
  "env": {
    "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
  }
}
```

---

## Best Practices

### 1. **Start Simple**
Begin with just the filesystem MCP server. Add more servers as you need them.

### 2. **Use Workspace Configuration**
Store MCP configuration in `.vscode/mcp.json` or `.cursor/mcp.json` so team members can benefit.

### 3. **Security First**
- Never commit API tokens to git
- Use environment variables for secrets
- Limit MCP access to only necessary folders

### 4. **Optimize for Performance**
- Point MCP servers to specific folders (`docs/`, `packages/`) instead of the entire project
- Exclude build artifacts and dependencies
- Use `.gitignore` patterns when possible

### 5. **Document Your Setup**
Add a section to your project's README explaining the MCP setup for new contributors.

---

## Next Steps

Now that you have MCP configured:

1. **Explore the SDK**: Ask your AI assistant to explain different parts of the codebase
2. **Work on Issues**: Use AI to help with [Issue #7](https://github.com/iblai/iblai-js/issues/7) or [Issue #12](https://github.com/iblai/iblai-js/issues/12)
3. **Build Features**: Let AI assist with creating new components or hooks
4. **Improve Documentation**: Use AI to help enhance the existing documentation

---

## Resources

- [Model Context Protocol Documentation](https://modelcontextprotocol.io/docs)
- [MCP Servers Registry](https://github.com/modelcontextprotocol/servers)
- [iblai-js Repository](https://github.com/iblai/iblai-js)
- [iblai-js Quickstart Guide](../quickstart/README.md)
- [VS Code MCP Documentation](https://code.visualstudio.com/docs/copilot/customization/mcp-servers)

---

## Getting Help

If you encounter issues with MCP integration:

1. Check the [MCP GitHub Discussions](https://github.com/modelcontextprotocol/servers/discussions)
2. Review your AI tool's documentation (Claude, Cursor, VS Code)
3. Open an issue in the [iblai-js repository](https://github.com/iblai/iblai-js/issues) tagged with `documentation`

---

**Happy Coding with AI-Assisted Development! 🚀**
