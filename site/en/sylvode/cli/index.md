# CLI Reference

Sylvode includes a command-line interface built into the `mcp-server` binary. In addition to running the MCP server, it provides commands for managing projects, work items, comments, labels, sprints, and more directly from the terminal.

## Installation

The CLI is available as part of the `mcp-server` crate. After building, the binary is named `mcp-server`.

```bash
cargo build --release -p mcp-server
```

## Global Flags

These flags apply to all commands:

| Flag | Description | Default |
|------|-------------|---------|
| `--api-url <URL>` | API server endpoint | `http://localhost:8080` |
| `--bot-token <TOKEN>` | Authentication token (prefix `opr_`) | -- |
| `--workspace-id <UUID>` | Workspace context for operations | -- |
| `--format json\|table` | Output format | `table` |

You can also set these via environment variables:

```bash
export OPENPR_API_URL=http://localhost:8080
export OPENPR_BOT_TOKEN=opr_your_token_here
export OPENPR_WORKSPACE_ID=your-workspace-uuid
```

## Commands

### serve -- Start MCP Server

Run the MCP server for AI tool integration.

```bash
# HTTP transport (default)
mcp-server serve --transport http --port 8090

# Stdio transport (for direct integration)
mcp-server serve --transport stdio
```

### projects -- Project Management

```bash
# List all projects in the workspace
mcp-server projects list --format table

# Get details of a specific project
mcp-server projects get <project_id>

# Create a new project
mcp-server projects create --name "My Project" --key "MP"
```

### work-items -- Work Item Management

```bash
# List work items with filters
mcp-server work-items list --project-id <id> --state todo
mcp-server work-items list --project-id <id> --state in_progress --assignee-id <user_id>

# Get a specific work item
mcp-server work-items get <id>

# Create a work item
mcp-server work-items create --project-id <id> --title "Fix bug" --state todo
mcp-server work-items create --project-id <id> --title "New feature" --state backlog --priority high

# Update a work item
mcp-server work-items update <id> --state in_progress --assignee-id <user_id>
mcp-server work-items update <id> --state done --priority low

# Search work items by text
mcp-server work-items search --query "authentication"
```

### comments -- Comment Management

```bash
# List comments on a work item
mcp-server comments list --work-item-id <id>

# Add a comment
mcp-server comments create --work-item-id <id> --content "Fixed in commit abc123"
```

### labels -- Label Management

```bash
# List workspace-level labels
mcp-server labels list --workspace

# List project-level labels
mcp-server labels list --project-id <id>
```

### sprints -- Sprint Management

```bash
# List sprints for a project
mcp-server sprints list --project-id <id>
```

### search -- Global Search

```bash
# Search across all entities
mcp-server search --query "bug"
```

### files -- File Attachments

```bash
# Upload a file to a work item
mcp-server files upload --work-item-id <id> --path ./screenshot.png
```

## Usage Examples

### Typical Workflow

```bash
# Set up credentials
export OPENPR_API_URL=https://sylvode.example.com
export OPENPR_BOT_TOKEN=opr_abc123
export OPENPR_WORKSPACE_ID=550e8400-e29b-41d4-a716-446655440000

# List projects
mcp-server projects list

# View todo items for a project
mcp-server work-items list --project-id <id> --state todo --format table

# Pick up a work item
mcp-server work-items update <item_id> --state in_progress --assignee-id <your_user_id>

# Add a comment when done
mcp-server comments create --work-item-id <item_id> --content "Completed. See PR #42."

# Mark as done
mcp-server work-items update <item_id> --state done
```

### JSON Output for Scripting

Use `--format json` to get machine-readable output suitable for piping to `jq` or other tools:

```bash
# Get all in-progress items as JSON
mcp-server work-items list --project-id <id> --state in_progress --format json

# Count items by state
mcp-server work-items list --project-id <id> --format json | jq '.[] | .state' | sort | uniq -c
```

## See Also

- [MCP Server](../mcp-server/) -- MCP tool integration for AI agents
- [API Reference](../api/) -- Full REST API documentation
- [Workflow States](../issues/workflow) -- Issue state management and custom workflows
