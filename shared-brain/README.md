# Shared Brain

The Shared Brain is a knowledge base that my household and our AI agents share, stored in plain files I own. It exists because knowledge that off-the-shelf agents (e.g., Meta’s Muse, ChatGPT’s Dots) keep in their own memory cannot be read or corrected by anyone else. In the Shared Brain, the same knowledge sits in files I can open, check, and fix myself, and more than one agent can work from it.

The design follows a pattern Andrej Karpathy described in [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), published in April 2026. His idea is simple: instead of an agent searching through raw notes and documents from scratch every time it is asked something, the agent writes and maintains its own set of interlinked pages, so what it works out once stays worked out. I adapted the pattern for a household rather than one person's research, so that more than one person and more than one agent uses the same vault.

One design element I’ve incorporated is referencing live external systems (e.g., our shared Apple Calendar, or shared Google Sheets) wherever possible as the true “source of truth” for that information. In that way, the vault's pages hold explanation only, never copied status, because a copied snapshot goes out of date and then gets read as if it were still true. This approach matters because agents write to the vault every day: without it, the pages would fill up with ongoing status readouts within months, resulting in bloat, context drift, and ultimately more frequent hallucinations. A knowledge base nobody trusts is one nobody bothers to correct, and eventually falls out of use. **Where the current truth lives in another system, the page points to that system instead of copying it.**

The vault itself is private, so this page describes how it is set up and the rules it follows, not what is in it.

## The problem

Household and personal knowledge ends up scattered. Some of it sits in chat threads, some in notes apps, and some in an agent's private memory, where no person can read it or correct it. The knowledge itself is mundane but important: a general inventory of what the household owns and where it is kept (including appliance models and warranty dates), which was useful during our recent move abroad and would be the starting point for an insurance claim; how the home network and the server are set up, which is needed every time the server is maintained or something in the network changes; and how the home runs, written for someone looking after it while we are away: how the heating works, where the water shutoff and the fuse box are, and how the plants or a pet are cared for. The scope has since grown beyond the home itself: the vault now also holds a page for each person the household deals with, and it records decisions and the reasoning behind them, so it has become the first place to check for a fact about our household, ahead of any agent's own notes.

All of this information exists somewhere already, but when it comes time to access it, it is often challenging and tedious to locate. I’ve started building this Shared Brain in tandem with my agent to centralize it, and to provide easy access to my wife’s agent as well as future agents if I switch platforms.

## What I built

The Shared Brain is a folder of Markdown files. Markdown is plain text with simple formatting marks, so any text editor can open the files. I read them in [Obsidian](https://obsidian.md), a notes app that works directly on a folder of Markdown files instead of locking them into its own database. A tool called [Syncthing](https://github.com/syncthing/syncthing) keeps the folder in sync between my [home server](../home-infrastructure/), my own devices, and a copy on the [agent's virtual machine](../personal-agent-operations/), over my local network.

There is no special format, no database, and no subscription. The files do not depend on any of these tools to stay readable. The vault is also backed up separately from syncing, because a bad edit syncs to every copy just as fast as a good one, so the backup has to live outside the sync system.

The layout is plain on purpose:

```
shared-brain/
|-- AGENTS.md       the rules every agent follows when writing here
|-- index.md        one line per page: the map of the vault
|-- log.md          a dated record of what changed, and when
|-- home/           the home itself: how its systems work, and where the truth lives for each kind of information
|-- appliances/     one page per appliance: model, consumables, care
|-- belongings/     one page per significant possession
|-- people/         one page per person the household deals with
|-- runbooks/       step-by-step procedures for jobs that come up more than once
|-- templates/      page templates for the sections above
|-- inbox/          new material waiting to be filed
`-- attachments/    manuals, photos of rating plates, and other source files
```

Each stakeholder has a distinct role:

| Who | What they do | Why |
| --- | --- | --- |
| People | Read and direct. We decide what matters and check that pages are right. | People do not keep up with filing, and a knowledge base that is not maintained goes stale, so agents do the filing. |
| Agents | Maintain the vault: add new material, organize it, remove what has gone stale, and keep pages current. | They do this reliably; people do not. |
| More than one agent | Work from the same vault. My wife's agent uses it too. | One correction then applies to everyone, instead of two private memories drifting apart. |

How the three relate:

```mermaid
%%{init: {'themeVariables': {'fontSize': '14px'}}}%%
flowchart LR
    A["<b>The agent</b><br/>Internal memory: notes, earlier conversations,<br/>earlier check results. Private to the agent, and it ages"]
    B["<b>Shared Brain</b><br/>Explanation only: decisions and why they were<br/>made, traps, connections between systems.<br/>Shared, and people can read and correct it"]
    C["<b>Source systems</b><br/>The calendar for dates, the household task list<br/>for tasks, shared documents for plans.<br/>Where the live truth sits"]
    A -->|works from and maintains| B
    B -->|points to, never copies| C
    A -->|checks current state| C
```

One rule governs what gets a page: pages hold explanation only. Decisions and why they were made, traps that cost me time once and should not cost me time again, and connections between systems that no single tool shows. When a page collects stale detail over time, the detail comes out and the explanation stays.

Most of the hard part turned out to be editorial, not technical: deciding what deserves a page, who is allowed to write, and how a person stays able to check and correct what agents record about their own household. Plain files are what make those decisions changeable in practice. I have already changed the agents and tools working on this vault, and the files carried over each time. Knowledge kept inside an agent's own memory, or in a closed notes service, would have had to be exported, converted, or left behind at each change.
