---
title: مرجع أوامر CLI
description: "مرجع CLI لـ Sylvode المدمج في ثنائي mcp-server. إدارة المشاريع وعناصر العمل والتعليقات والوسوم والسبرينت مباشرةً من الطرفية."
---

# مرجع أوامر CLI

يتضمن Sylvode واجهة سطر أوامر مدمجة في ثنائي `mcp-server`. بالإضافة إلى تشغيل خادم MCP، توفر أوامر لإدارة المشاريع وعناصر العمل والتعليقات والوسوم والسبرينت والمزيد مباشرةً من الطرفية.

## التثبيت

واجهة CLI متاحة كجزء من حزمة `mcp-server`. بعد البناء، الثنائي يُسمى `mcp-server`.

```bash
cargo build --release -p mcp-server
```

## العلامات العامة

تنطبق هذه العلامات على جميع الأوامر:

| العلامة | الوصف | الافتراضي |
|--------|-------|----------|
| `--api-url <URL>` | نقطة نهاية خادم API | `http://localhost:8080` |
| `--bot-token <TOKEN>` | رمز المصادقة (بادئة `opr_`) | -- |
| `--workspace-id <UUID>` | سياق مساحة العمل للعمليات | -- |
| `--format json\|table` | تنسيق المخرجات | `table` |

يمكن أيضاً ضبط هذه عبر متغيرات البيئة:

```bash
export OPENPR_API_URL=http://localhost:8080
export OPENPR_BOT_TOKEN=opr_your_token_here
export OPENPR_WORKSPACE_ID=your-workspace-uuid
```

## الأوامر

### serve -- بدء خادم MCP

شغِّل خادم MCP لتكامل أدوات الذكاء الاصطناعي.

```bash
# HTTP transport (default)
mcp-server serve --transport http --port 8090

# Stdio transport (for direct integration)
mcp-server serve --transport stdio
```

### projects -- إدارة المشاريع

```bash
# List all projects in the workspace
mcp-server projects list --format table

# Get details of a specific project
mcp-server projects get <project_id>

# Create a new project
mcp-server projects create --name "My Project" --key "MP"
```

### work-items -- إدارة عناصر العمل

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

### comments -- إدارة التعليقات

```bash
# List comments on a work item
mcp-server comments list --work-item-id <id>

# Add a comment
mcp-server comments create --work-item-id <id> --content "Fixed in commit abc123"
```

### labels -- إدارة الوسوم

```bash
# List workspace-level labels
mcp-server labels list --workspace

# List project-level labels
mcp-server labels list --project-id <id>
```

### sprints -- إدارة السبرينت

```bash
# List sprints for a project
mcp-server sprints list --project-id <id>
```

### search -- بحث عام

```bash
# Search across all entities
mcp-server search --query "bug"
```

### files -- مرفقات الملفات

```bash
# Upload a file to a work item
mcp-server files upload --work-item-id <id> --path ./screenshot.png
```

## أمثلة الاستخدام

### سير عمل نموذجي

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

### مخرجات JSON للبرمجة النصية

استخدم `--format json` للحصول على مخرجات قابلة للقراءة الآلية مناسبة للتوجيه إلى `jq` أو أدوات أخرى:

```bash
# Get all in-progress items as JSON
mcp-server work-items list --project-id <id> --state in_progress --format json

# Count items by state
mcp-server work-items list --project-id <id> --format json | jq '.[] | .state' | sort | uniq -c
```

## راجع أيضاً

- [خادم MCP](../mcp-server/) -- تكامل أدوات MCP لوكلاء الذكاء الاصطناعي
- [مرجع API](../api/) -- توثيق REST API الكامل
- [حالات سير العمل](../issues/workflow) -- إدارة حالات المهام وسير العمل المخصص
