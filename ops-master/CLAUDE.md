# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Claude Code skill - **ops-master**: Advanced automation SRE (Site Reliability Engineering) expert skill. It converts unstructured log output and conversation into structured incident reports following a standard template.

## Directory Structure

```
ops-master/
├── SKILL.md              # Skill definition and role instructions
├── config.json           # Claude Code skill configuration (commands, triggers)
├── CLAUDE.md             # This file
└── templates/
    └── incident-report-template.md  # Markdown template for incident reports
```

## Architecture

- **Skill Entrypoint**: `SKILL.md` contains the role definition, skills, workflow, and constraints
- **Command Configuration**: `config.json` defines two commands with trigger phrases that Claude Code listens for:
  - `generate-report`: Triggered by "生成报告", "生成运维报告", "故障复盘", "write incident report", "填模板"
  - `analyze-log`: Triggered by "分析日志", "排查这个报错", "why it failed"
- **Template System**: Uses a Markdown template with `{{placeholders}}` that get filled with extracted information from the conversation

## Commonly Used Workflows

### Generating an Incident Report
1. When user triggers with matching phrase, first check if logs/component info are present in context
2. If missing, ask user: "请提供具体的报错日志或受影响的服务名称"
3. Read `templates/incident-report-template.md`
4. Replace placeholders with information from the conversation:
   - `{{datetime}}`: Current system time
   - `{{component_name}}`: Affected service/component
   - `{{raw_logs}}`: Original error logs (with sensitive data masked)
   - Other placeholders: filled with analysis from context
5. Output the complete Markdown report
6. Ask user: "是否需要将此报告保存为本地文件？" (default path: `./reports/incident-YYYYMMDD.md`)

### Key Requirements
- **Always mask sensitive data**: IP addresses, tokens, passwords, API keys must be redacted
- **Fix scripts**: Must include comments and follow idempotency principles
- **Risk assessment**: Must explicitly state if the fix will cause service restart/outage
- **Uncertain information**: Mark as `[待进一步核实]` if unsure - never fabricate information

## Development Notes

- When adding new commands, update `config.json` with the command name, description, and trigger phrases
- When modifying the template, preserve the `{{placeholder}}` naming convention
- Output reports are saved to the configured `output_dir` (default: `./reports`)
