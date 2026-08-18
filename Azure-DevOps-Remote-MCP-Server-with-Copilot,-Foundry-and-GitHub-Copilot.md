Welcome to the ado-mcp-pipeline-demo wiki!

Frontier DevOps: Build in GitHub, Govern in Foundry, Work in Microsoft 365, Execute in Azure DevOps. A Frontier DevOps pattern where GitHub is the build surface, Foundry is the agent runtime and governance layer, Microsoft 365 is the user experience, and Azure DevOps is the execution system of record.

<img width="950" height="600" alt="image" src="https://github.com/user-attachments/assets/e423cb8a-2554-438f-af0e-6dee55ee6336" />

This architecture shows how the Microsoft Frontier ecosystem brings the full agent lifecycle together: developers build where they already work with GitHub and GitHub Copilot, agents run and are evaluated in Microsoft Foundry, users access the experience through Microsoft 365 Copilot and Copilot Studio, and Azure DevOps remains the governed engineering system of record for repos, pipelines, logs, artifacts, and delivery execution. This aligns with the Microsoft Agent Platform framing of 

## “Build in GitHub. Run and optimize in Foundry. Reach users in M365, Teams, and everywhere work gets done.”

# 1. Operating Azure DevOps with the Remote MCP Server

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
```

Diagram 1. How the pieces connect: your editor, Entra, the hosted endpoint, and your project.
<img width="900" height="506" alt="image" src="https://github.com/user-attachments/assets/2a775927-e905-42ee-87ec-a5aa583129e7" />


Diagram 2. What the pipeline actually does, and why the deploy stage is gated.
<img width="900" height="506" alt="image" src="https://github.com/user-attachments/assets/512f21be-b0c3-4aee-902b-dad4100c9fd6" />


Diagram 3. The before and after of triaging a failed run. This is the one that argues the value.
<img width="900" height="506" alt="image" src="https://github.com/user-attachments/assets/1245f29c-b862-402e-927d-a3b5dba7e946" />



## Microsoft Foundry + ADO MCP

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

<img width="1000" height="700" alt="333" src="https://github.com/user-attachments/assets/720dd95d-c342-44cb-acee-222822e98e0a" />

## Copilot M365

Copilot Studio business-facing agent builder and M365 entry path

Copilot Studio is the low-code agent builder and Microsoft 365-facing agent layer.

Use Copilot Studio when the agent should be available to broader teams, not just developers. For example:

* engineering managers
* product managers
* release managers
* support teams
* platform teams
* customer-facing SE teams

Copilot Studio can connect an agent to an MCP server using the MCP onboarding wizard, and the agent can then use tools and resources exposed by that MCP server. Connect your agent to an existing Model Context Protocol (MCP) server - Microsoft Copilot Studio | Microsoft Learn says Copilot Studio supports connecting an existing MCP server through the MCP onboarding wizard and supports Streamable transport

<img width="900" height="500" alt="444" src="https://github.com/user-attachments/assets/49f4c77f-bc8f-4f95-b431-ac6697ef51da" />



## GitHub Copilot

GitHub Copilot: developer inner-loop operator

GitHub Copilot is the developer workstation experience.

Use it when the developer is already in:

* VS Code
* Visual Studio
* GitHub Copilot CLI
* repo context
* code edit/debug loop

<img width="1000" height="600" alt="22" src="https://github.com/user-attachments/assets/5779d2f2-f0d8-4b75-aaff-3fe3126dc3ac" />


___Developer in VS Code / Visual Studio___
        ___↓___
___GitHub Copilot agent mode___
        ___↓___
___Azure DevOps Remote MCP Server___
        ___↓___
___Azure DevOps repo + pipeline + logs___


In this architecture, GitHub Copilot connects to the Azure DevOps Remote MCP Server and can operate against Azure DevOps without leaving the developer environment. The Azure DevOps Remote MCP doc lists supported environments including Visual Studio with GitHub Copilot, Visual Studio, GitHub Copilot CLI, the GitHub Copilot app, Microsoft Foundry, and Microsoft Copilot Studio.

# 2. Video Tutorials:
* https://github.com/fshahnewaz10/ado-mcp-pipeline-demo/tree/main/docs

# 3. Code Repository:
* https://github.com/[fshahnewaz10/ado-mcp-pipeline-demo](https://github.com/fshahnewaz10/ado-mcp-pipeline-demo)


