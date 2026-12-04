# Personal systems

These are write-ups of select systems I run at home, presented in the order they were built starting with the server that all other systems live on.

```mermaid
%%{init: {'themeVariables': {'fontSize': '14px'}}}%%
flowchart TD
    People["Household members<br/>read the knowledge base, direct the agent"]
    Agent["Personal agent<br/>runs the day-to-day work"]
    Brain["Shared Brain<br/>knowledge base in plain Markdown files"]
    Infra["Home infrastructure<br/>server, virtual machines, storage, backups, and the household's other services"]

    People -->|talk to and direct| Agent
    People -->|read and correct| Brain
    Agent -->|reads and maintains| Brain
    Agent -->|runs on a virtual machine hosted by| Infra
    Brain -->|stored on and synced by| Infra
```

| Case study | What it covers |
| --- | --- |
| [Home infrastructure](home-infrastructure/) | A self-hosted home server: hosting a shared task system that people and agents both use, keeping the household's files and photos on our own disks, managing a media library, offering at-home system monitoring that costs nothing while idle, and relying on backups tested by real incidents. Everything above it in the stack runs here, alongside services this stack does not use. |
| [Shared Brain](shared-brain/) | A knowledge base in plain Markdown files that people and AI agents share: one place for documentation about the home systems that is written down nowhere else, synced locally across devices, with a backup outside the sync system. |
| [Personal agent operations](personal-agent-operations/) | How I run a personal AI agent: a self-built agent replaced by a commercial service; an always-on virtual machine of my own to reach services that block data center addresses; monitoring scripts that watch the home network from inside without AI token spend; memory in files I can read and correct; and human approval for anything that sends, pays, or deletes. |

Related code: [job-search-pipeline](https://github.com/theokelly/job-search-pipeline), a pipeline for job discovery, fit scoring, and application-material generation, with human review before anything is submitted.