---
name: aws-devops-agent
description: AI agent for AWS operational intelligence via the AWS MCP Server. Investigate incidents, optimize costs, review architecture, map topology, and get remediation. Use when mentioning DevOps Agent, incident investigation, root cause analysis, AWS troubleshooting, or operational intelligence.
---

# AWS DevOps Agent (via AWS MCP Server)

## Overview
AI-powered operational intelligence for AWS environments. Access via `aws___call_aws` tool with `devops-agent` service for investigations, cost optimization, architecture review, and topology mapping.

## Tools
- `aws___call_aws` — Execute DevOps Agent APIs (service: `devops-agent`)
- `aws___suggest_aws_commands` — Get syntax help for DevOps Agent APIs
- `aws___search_documentation` — Search AWS docs, runbooks, Agent SOPs
- `aws___read_documentation` — Read full AWS documentation pages
- `aws___retrieve_agent_sop` — Get step-by-step Agent SOP workflows

## Investigation Workflow (Primary, 5-8 min)
```
1. aws___call_aws(cli_command="aws devops-agent list-agent-spaces --region us-east-1") → agentSpaceId
2. aws___call_aws(cli_command="aws devops-agent create-backlog-task --agent-space-id SPACE_ID --task-type INVESTIGATION --title '...' --priority HIGH --description '...' --region us-east-1") → taskId + executionId
3. Poll every 30-45s: get-backlog-task until status=IN_PROGRESS
4. Stream every 30-45s: list-journal-records with executionId
5. Once COMPLETED: list-recommendations → get-recommendation → generate remediation code
```

## Context Injection
Pack local context into `--description` parameter: error messages, stack traces, file snippets, git diffs, IaC excerpts, resource ARNs.

## Key Operations (36 total)
- Agent Space: ListAgentSpaces, CreateAgentSpace, GetAgentSpace, UpdateAgentSpace, DeleteAgentSpace
- Services: ListServices, RegisterService, DeregisterService, AssociateService
- Investigations: CreateBacklogTask, GetBacklogTask, ListBacklogTasks, ListExecutions
- Findings: ListJournalRecords, ListRecommendations, GetRecommendation, ListGoals

## Common Mistakes
- Always include `--task-type INVESTIGATION` (required)
- Don't call list-recommendations before status=COMPLETED
- Don't pass ARNs as userId — use simple usernames
- Don't poll faster than every 30 seconds

## MCP Server Config
```json
{
  "mcpServers": {
    "aws-mcp": {
      "command": "uvx",
      "timeout": 100000,
      "transport": "stdio",
      "args": [
        "mcp-proxy-for-aws@latest",
        "https://aws-mcp.us-east-1.api.aws/mcp",
        "--metadata", "AWS_REGION=us-east-1"
      ]
    }
  }
}
```

Requires AWS CLI v2+, uv, and IAM permissions: `AIDevOpsAgentFullAccess`, `aws-mcp:InvokeMcp`.
