Welcome to the ado-mcp-pipeline-demo wiki!

# Operating Azure DevOps with the Remote MCP Server

The Azure DevOps Remote MCP Server changes the DevOps assistant experience from “answering questions about DevOps” to “working directly with DevOps systems.”

Instead of running a local MCP server, installing Node.js packages, or managing a local process, the remote Azure DevOps MCP Server lets an AI assistant connect to an Azure DevOps hosted endpoint over streamable HTTP. Authentication is handled through Microsoft Entra ID, and the assistant acts within the permissions of the signed-in user.

In this repo, I’m using a small .NET web app, an Azure Pipelines YAML pipeline, and the Azure DevOps Remote MCP Server to show how an assistant can:

- list Azure DevOps projects
- list repositories
- inspect CI builds
- review pipeline runs
- read build logs
- inspect artifacts
- queue CI/CD pipeline runs

## Why this matters?

Most AI assistant demos stop at “show me my work items.” That is useful, but the bigger value is operational.

When a build fails, I do not want to open five browser tabs, chase logs, copy error snippets, and manually correlate pipeline, commit, and work item context.

I want to ask:

> What failed in the latest build and why?

Then I want the assistant to use the same DevOps system my team already uses, read the pipeline context, inspect the logs, and summarize what needs to happen next.

That is the practical value of Azure DevOps Remote MCP Server.

## What this repo includes

| Path | Purpose |
|---|---|
| `src/NetWebApp/` | Minimal ASP.NET Core web app |
| `azure-pipelines.yml` | CI/CD pipeline with build, artifact publish, and optional App Service deploy |
| `.vscode/mcp.json` | GitHub Copilot / VS Code MCP configuration |
| `docs/` | Screenshots, setup notes, and tutorial content |

## Supported assistant surfaces covered

This walkthrough covers:

- GitHub Copilot in VS Code
- Microsoft Foundry Agent Service
- Microsoft Copilot Studio

## Core MCP endpoint pattern

```json
{
  "servers": {
    "ado-remote-mcp": {
      "url": "https://mcp.dev.azure.com/<organization>",
      "type": "http"
    }
  },
  "inputs": []
}


Diagram 1. How the pieces connect: your editor, Entra, the hosted endpoint, and your project.
<img width="900" height="506" alt="image" src="https://github.com/user-attachments/assets/2a775927-e905-42ee-87ec-a5aa583129e7" />

Core architecture: Azure DevOps as the execution system, agents as the operating layer:

User experience plane
GitHub Copilot | Microsoft 365 Copilot | Copilot Studio agent surfaces

        ↓

Agent orchestration plane
Microsoft Foundry | Copilot Studio | GitHub Copilot agent mode

        ↓

Tool/action plane
Azure DevOps Remote MCP Server

        ↓

Engineering system of record
Azure DevOps Projects | Repos | Pipelines | Boards | Artifacts | Wiki


Diagram 2. What the pipeline actually does, and why the deploy stage is gated.
<img width="900" height="506" alt="image" src="https://github.com/user-attachments/assets/512f21be-b0c3-4aee-902b-dad4100c9fd6" />


Diagram 3. The before and after of triaging a failed run. This is the one that argues the value.
<img width="900" height="506" alt="image" src="https://github.com/user-attachments/assets/1245f29c-b862-402e-927d-a3b5dba7e946" />

Microsoft Foundry: enterprise agent runtime and orchestration layer

Microsoft Foundry is the agent build/run/observe/control plane.

Use Foundry when the goal is not just a local developer assistant, but a managed enterprise agent that can be:

* built
* tested
* versioned
* traced
* evaluated
* governed
* published
* monitored

Foundry supports remote MCP servers from the Add Tools catalog, and the Azure DevOps MCP Server can be added by connecting an Azure DevOps organization and choosing which Azure DevOps tools to expose to the agent. Connect agents to MCP server endpoints - Microsoft Foundry | Microsoft Learn states that Azure DevOps MCP Server is available through the Foundry Add Tools catalog, where users enter the Azure DevOps organization name, connect, and choose which tools to expose.

