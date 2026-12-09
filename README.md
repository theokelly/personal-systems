# Personal systems

These are write-ups of select systems I run at home, presented in the order they were built starting with the server that all other systems live on.

```mermaid
flowchart TD
    People["Household members — read and direct"]
    Agent["Personal agent — runs the day-to-day work"]
    Brain["Shared Brain — knowledge base in plain Markdown files"]
    Infra["Home infrastructure — server, virtual machines, storage, backups, and other services"]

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
| [Personal agent operations](personal-agent-operations/) | How I run a personal AI agent: a self-built agent replaced by a commercial service; an always-on virtual machine of my own to reach services that block data center addresses; monitoring scripts that watch the home network from inside without AI token spend; memory in files I can read and correct; human approval for anything that sends, pays, or deletes; and a tested backup of the agent itself, so the setup can be rebuilt if the service disappears. |

Related code: [job-search-pipeline](https://github.com/theokelly/job-search-pipeline), a pipeline for job discovery, fit scoring, and application-material generation, with human review before anything is submitted.