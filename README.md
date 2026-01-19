# Task Master + Z.AI GLM 4.7 Integration

This repository documents the configuration and setup for integrating **Task Master MCP** with **Z.AI's GLM 4.7 model** using the Z.AI Coding Plan.

## What Is This?

This is a Task Master project configured to use **GLM 4.7** (from Z.AI/Zhipu AI) instead of OpenAI models. Task Master is an AI-powered task management MCP (Model Context Protocol) server that helps break down projects into tasks and subtasks.

## Problem Solved

The default Task Master setup uses OpenAI models. This configuration enables:
- ✅ Using **GLM 4.7** (Z.AI's flagship coding model) for all AI operations
- ✅ Compatible with the **Z.AI Coding Plan** (different API endpoint from regular Z.AI)
- ✅ Works with Gemini CLI via MCP server integration

## Configuration

### Z.AI Coding Plan Endpoint
```
https://api.z.ai/api/coding/paas/v4/
```

> **Note:** This is different from the regular Z.AI API (`/paas/v4/`). The Coding Plan uses the `/coding/paas/v4/` endpoint.

### Task Master Config (`.taskmaster/config.json`)
```json
{
  "models": {
    "main": {
      "provider": "zai",
      "modelId": "glm-4.7",
      "baseURL": "https://api.z.ai/api/coding/paas/v4/"
    }
  }
}
```

### MCP Config (`~/.gemini/antigravity/mcp_config.json`)
```json
{
  "mcpServers": {
    "task-master-ai": {
      "env": {
        "ZAI_API_KEY": "your-api-key",
        "ZAI_BASE_URL": "https://api.z.ai/api/coding/paas/v4/",
        "TASK_MASTER_PROVIDER": "zai",
        "TASK_MASTER_MODEL": "glm-4.7"
      }
    }
  }
}
```

## Verified Working Tools

All AI-dependent Task Master tools have been tested and work correctly:

| Tool | Description |
|------|-------------|
| `add_task` | AI-generated task creation |
| `expand_task` | Break tasks into subtasks |
| `update_subtask` | AI-enhanced subtask updates |
| `parse_prd` | Generate tasks from PRD documents |
| `analyze_project_complexity` | AI complexity analysis |

## Files in This Repository

| File | Purpose |
|------|---------|
| `.taskmaster/config.json` | Task Master project configuration |
| `.taskmaster/tasks/tasks.json` | Current task database |
| `.env.example` | Example environment variables |
| `.gitignore` | Git ignore rules |

## What's Excluded (via .gitignore)

- `z_ai_open_ai/` - Cloudflare Worker proxy (alternative approach, contains secrets)
- `taskmaster-source/` - Task Master source code (for reference only)
- `node_modules/` - Dependencies

## Quick Start

1. Clone this repository
2. Set your `ZAI_API_KEY` in `~/.gemini/antigravity/mcp_config.json`
3. Start Gemini CLI
4. Use Task Master MCP tools (e.g., `add_task`, `get_tasks`)

## Related Resources

- [Z.AI Open Platform](https://docs.z.ai/)
- [Task Master MCP](https://github.com/task-master-ai/task-master-ai)
- [GLM 4.7 Documentation](https://bigmodel.cn/dev/howuse/glm-4.7)

---

*Last updated: 2026-01-19*
