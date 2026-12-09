# Personal agent operations

This page covers how I run a personal AI agent day to day, and the rules it runs under. The problems it deals with are the ones that show up when a company rolls out AI tools, at a smaller scale: who is allowed to do what, what the system may touch without asking, how its knowledge stays correct, and how cost is controlled. I run into all of them at home, with my own data at stake. No live configuration, addresses, credentials, or private memory are published here. The page describes the design and the decisions, and the system itself stays private.

## The problem

A capable agent is easy to start and hard to run well. Left unmanaged, it forgets context between sessions, spends paid model calls on mechanical checks, acts on old information, collects more access than any single task needs, and interrupts me for things it could have checked itself.

I wanted an agent that remembers what matters, checks the current state of things before it speaks, costs nothing while idle, and stops before any step that sends, pays, or changes something outside the task it was given.

## Where this started

The first version was my own build. I ran a personal agent on [OpenClaw](https://github.com/openclaw/openclaw), an open-source agent framework, in several configurations. I changed how it stored memory, which tools it could reach, and how much it was allowed to do on its own. Each version taught me something, and each one cost me time to maintain. I was spending a real share of the time the agent saved me on keeping the agent itself running.

When Meta released [Muse](https://muse.ai), I retired the OpenClaw build and switched. Muse covered more of what I needed out of the box, and Meta maintained it.

The work did not stop at the switch. Everything the agent knows about me could not live only inside a service I do not control. So the system described below sits around the service: my own [hardware](../home-infrastructure/) underneath it, my own files as its [knowledge base](../shared-brain/), and my own rules on top. If the service changed or disappeared, the files, the knowledge base, and the infrastructure would still be mine, and only the agent layer would need replacing.

## The setup

### An always-on home for the agent, to reach services that block data centers and work inside my network

A dedicated [Ubuntu](https://ubuntu.com) virtual machine on my [home server](../home-infrastructure/), with a persistent browser, [Docker](https://www.docker.com) for running services in containers, autostart, and a snapshot I can roll back to. I choose the host for each job on purpose, because the two fail in different ways and have different levels of access to my home.

| Where | What runs there |
| --- | --- |
| My virtual machine | Work that needs a stable machine, a login session that stays logged in, or a connection from my home network |
| The service's cloud | Work that needs none of those |

### Monitoring by script, not by agent, so checks cost nothing while idle

Most of these checks are things an agent could do from the cloud, at the cost of paid model calls on every run, whether or not anything had changed. Running them as scripts on the local machine instead costs nothing. The agent is only called in when a check finds something that needs action.

The checks run on [systemd](https://systemd.io) timers. Systemd is the Linux service manager, and its timers work like a calendar for scripts.

| Check | How often |
| --- | --- |
| The virtual machine's own health | Every hour |
| Server reachability, certificate expiry, and media pipeline health | Every six hours |
| Slow cycles, for example a photo sync login that expires every 90 days and needs a person to renew it | Daily |

Each script writes a short status file, and that is all it does. Before I trusted any of this, I forced a warning on purpose and watched it arrive.

### Separate threads for separate topics, so one topic cannot leak into another

Muse has a feature called Side Chats: separate conversations alongside the main one. Recurring areas of work live in their own Side Chat, one for server work, one for the virtual machine, one for networking questions, and one for developing the agent setup itself. The reason is context bloat. A single conversation that accumulates everything fills up with unrelated material, and the agent starts drifting toward things that do not belong to the task at hand. Corrections made for one topic also end up recorded in a thread about another. Separate chats keep each topic's context, and its corrections, where they belong.

### Borrowing from the best, to keep the setup cutting edge

This field is moving quickly, and a setup built once would fall behind within months. So the setup includes a standing scan for new ideas. Once a week, a script checks a Reddit community where people share what they have built on top of their own agents, and it wakes my agent only when a post clears a basic quality bar. The agent reads the discussion, including the comments, where much of the practical detail lives, and surfaces only the ideas that would be genuinely useful here. Nothing is adopted automatically: each suggestion arrives as a proposal, and I decide whether it is worth trying.

### Working from the Shared Brain instead of the agent's own notes, so nothing rests on stale information

By default, an agent works from notes: its memory, earlier conversations, and the results of earlier checks. All of that ages, and acting on it without checking first produces two recurring mistakes: a reminder about something I already handled somewhere the agent cannot see, or a fact that was true when it was written down, repeated with the same confidence after it has stopped being true.

To combat this, my agent works from the [Shared Brain](../shared-brain/) wherever the vault covers the topic, rather than from its own notes. The Shared Brain in turn points to the source systems that hold the current truth, the calendar for dates, the household task list for tasks, shared documents for plans, instead of copying their contents. Together, this means messages and actions rest on the current state of the underlying calendar, mailbox, or service, not on a note written weeks earlier.

### Backing up the agent itself, so the setup can be rebuilt if the service disappears

The sections above put my own hardware, files, and rules around the service. That only pays off if the setup can actually be rebuilt from those files, so the agent has a backup of its own, in two layers split by how sensitive the contents are.

The first layer is function: the identity and instruction files, the customized skills and connectors, the monitoring scripts, and the definitions of the scheduled jobs. It lives in a private version control repository. Version control keeps every earlier version of a file, so a bad edit can be rolled back, and the files stay readable in any text editor. An allowlist decides what goes in: a written list of the exact files the backup may copy, so nothing else can slip in. Each copied file is recorded with a checksum, a short fingerprint computed from its contents, so a restored file can be checked against the original. Before anything is uploaded, the copies are scanned for credentials, and a hit stops the upload.

The second layer is memory: the agent's memory files and my working documents. These carry personal detail, so they stay off code hosting services. They sync to my home server and from there into the same [off-site backup](../home-infrastructure/#backups) as the server's own files.

Credentials are in neither layer. Passwords and login tokens are never backed up. The restore runbook lists each one to sign in to again, because a backup holding credentials is a liability rather than a recovery tool.

The restore procedure is written down as a runbook and has been tested with a drill: a rebuild into a scratch directory from the backup alone, following the runbook step by step, with every checksum verified at the end. The backup refreshes nightly, and a check on the home server flags it if the newest copy is more than two days old.

## Controls

- Access is staged. New access starts read-only and narrow, and widens only for a named purpose.
- Sending, paying, buying, and deleting are never implied by a research or drafting task. Each one needs its own approval, with the exact item, price, and terms stated first. In almost all cases I handle these myself rather than approving the agent to do them; independent action by the agent is rare.
- When the agent cannot verify something, it says so. It does not present an old snapshot as current information.
- Credentials live in secure storage, not in chat, memory, or any file I would publish. A few are deliberately kept on one machine only.