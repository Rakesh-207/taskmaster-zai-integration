# Task Master + Z.AI GLM 4.7 Integration

This repository documents the configuration for using **Task Master MCP** with **Z.AI's GLM 4.7 model** (Coding Plan).

## Quick Setup on a New Device

### Step 1: Install Gemini CLI (if not installed)
```bash
npm install -g @anthropic/gemini-cli
# or follow Gemini CLI installation instructions
```

### Step 2: Configure MCP Server

Create/edit `~/.gemini/antigravity/mcp_config.json`:

```json
{
  "mcpServers": {
    "task-master-ai": {
      "command": "npx",
      "args": ["-y", "task-master-ai"],
      "env": {
        "ZAI_API_KEY": "YOUR_ZAI_API_KEY_HERE",
        "ZAI_BASE_URL": "https://api.z.ai/api/coding/paas/v4/",
        "TASK_MASTER_PROVIDER": "zai",
        "TASK_MASTER_MODEL": "glm-4.7",
        "TASK_MASTER_TOOLS": "standard",
        "MAIN_PROVIDER": "zai",
        "MAIN_MODEL": "glm-4.7",
        "MAIN_BASE_URL": "https://api.z.ai/api/coding/paas/v4/",
        "RESEARCH_PROVIDER": "zai",
        "RESEARCH_MODEL": "glm-4.7",
        "RESEARCH_BASE_URL": "https://api.z.ai/api/coding/paas/v4/",
        "FALLBACK_PROVIDER": "zai",
        "FALLBACK_MODEL": "glm-4.7",
        "FALLBACK_BASE_URL": "https://api.z.ai/api/coding/paas/v4/"
      }
    }
  }
}
```

> **⚠️ Replace `YOUR_ZAI_API_KEY_HERE` with your actual Z.AI API key from [z.ai](https://z.ai)**

### Step 3: Restart Gemini CLI

```bash
# Exit and restart Gemini CLI for changes to take effect
```

### Step 4: Test

In Gemini CLI, run:
```
Use add_task to add a task "Test hello world"
```

If it works, you'll see the task created with `providerName: "zai"`.

---

## Important Notes

### Coding Plan Endpoint
The Z.AI Coding Plan uses a **different endpoint** than regular Z.AI:
- ❌ Regular: `https://api.z.ai/api/paas/v4/`
- ✅ Coding Plan: `https://api.z.ai/api/coding/paas/v4/`

### Global vs Project Config
- **Global**: `~/.gemini/antigravity/mcp_config.json` applies to ALL directories
- **Project**: `.taskmaster/config.json` applies only to that project (can override global)

### Verified Working Tools
| Tool | Status |
|------|--------|
| `add_task` | ✅ Works |
| `expand_task` | ✅ Works |
| `update_subtask` | ✅ Works |
| `parse_prd` | ✅ Works |
| `analyze_project_complexity` | ✅ Works |

---

## Project-Specific Config (Optional)

If you want a project-specific config, create `.taskmaster/config.json`:

```json
{
  "models": {
    "main": {
      "provider": "zai",
      "modelId": "glm-4.7",
      "temperature": 0.2,
      "baseURL": "https://api.z.ai/api/coding/paas/v4/"
    },
    "research": {
      "provider": "zai",
      "modelId": "glm-4.7",
      "baseURL": "https://api.z.ai/api/coding/paas/v4/"
    },
    "fallback": {
      "provider": "zai",
      "modelId": "glm-4.7",
      "baseURL": "https://api.z.ai/api/coding/paas/v4/"
    }
  }
}
```

---

## Resources
- [Z.AI Open Platform](https://docs.z.ai/)
- [Task Master MCP](https://github.com/task-master-ai/task-master-ai)
- [GLM 4.7 Docs](https://bigmodel.cn/dev/howuse/glm-4.7)

---
*Last updated: 2026-01-19*
