# Developer handbook for Claude Code, Codex and Antigravity

By Abhinav Mishra.

Search and read real engineering problems and how they were solved, and send in your own.

**You need an access key.** Anyone can use this package, but its tools work only with a personal key from the handbook owner. Ask the owner for one.

## Set up

### Claude Code

```
/plugin marketplace add AbhadiMishra/developer-handbook
/plugin install handbook@developer-handbook
/plugin configure handbook@developer-handbook
```

Enter your access key in the last step.

### Codex

1. Save your key as an environment variable called `HANDBOOK_KEY`.

   Windows (PowerShell):

   ```powershell
   [Environment]::SetEnvironmentVariable('HANDBOOK_KEY', 'YOUR_KEY', 'User')
   ```

   macOS or Linux: add this line to `~/.zshrc` or `~/.bashrc`.

   ```bash
   export HANDBOOK_KEY='YOUR_KEY'
   ```

2. Open a new terminal and run:

   ```
   codex mcp add handbook --url https://handbook-submission-inbox.dontknoww007.workers.dev/mcp --bearer-token-env-var HANDBOOK_KEY
   ```

3. Restart Codex, including your editor if you use Codex there.

### Antigravity

1. In the editor, open the agent panel's **...** menu, then **MCP Servers > Manage MCP Servers > View raw config**. In the Antigravity app, use **Plugins > Installed > MCP Servers** to find the config file.
2. Add the `handbook` part of [antigravity/mcp_config.json](antigravity/mcp_config.json) inside `mcpServers`. Keep any servers already there.
3. Replace `YOUR_KEY` with your access key, save, and restart Antigravity.

Your key is stored in that file as plain text, so do not share the file or add it to a Git repository.

## What you can do

| Tool | What it does |
| --- | --- |
| `search_public_entries` | Search the published entries |
| `read_public_entry` | Read one entry in full |
| `submit_entry` | Send a problem and its solution |
| `suggest_change` | Suggest new text for a section |
| `comment_on_entry` | Send a comment about an entry |
| `suggest_quiz_question` | Suggest a quiz question |

Just ask, for example: "Search the handbook for file imports."

## Good to know

- Nothing you send appears until the owner has reviewed it.
- What you send is stored with the name of your key, so the owner knows who sent it.
- Leave out passwords, keys, emails, names, client details and file paths.
- Keep your key private. The owner can turn it off at any time.
- This package contains only connection settings and instructions. It runs no code of its own on your computer.
