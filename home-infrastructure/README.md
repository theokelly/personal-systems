# Home infrastructure

One server at home handles our files, photos, media, and household tasks, and hosts the virtual machines [the other case studies](../) run on. I include it because it is a live system with real users and real stakes. The users (both in my household and my family around the world) use it regularly and notice when it breaks; some of its data exists nowhere else; and there is no one to escalate to, so the habits it takes to run it are the ones I bring to larger systems: tested backups, careful changes, and decisions written down. This page covers what it does and how I run it.

## The setup

Physically, the server is a computer tucked away in a cabinet in my living room. The computer runs an operating system called [Unraid](https://unraid.net) that combines file storage, apps, and virtual machines in one platform. Storage is two 12 TB data disks with a third disk of the same size as parity, which protects the data in case of drive failures. In total, this provides about 24 TB of usable space.

The apps run in [Docker](https://www.docker.com), a standard way of packaging a program so it runs in its own compartment, separate from the rest of the system. Outside access is controlled through a single entry point, a reverse proxy that routes each request to the right service and handles its security certificates. No addresses, hostnames, or access details appear on this page.

## Why I run it the way I do

The server is a hobby, but our photos, files, and household systems live on it, so I run it with the standards I use at work. The [Shared Brain case study](../shared-brain/) covers where the decisions and notes are written down.

## What it does

### Our own cloud storage

The array is our household's file storage: documents, projects, and anything else we want to keep, on disks we own instead of space rented from a cloud provider by the month.

### Photos

A program on the server keeps a local copy of my phone photo library, downloaded from iCloud. The photos end up on our own disks, in ordinary folders we control, rather than only in a rented cloud account. The library is then ours to keep, move, and back up, without depending on a subscription. This allows us to avoid recurring online storage costs for storing photos, e.g., with iCloud or Google Photos.

### Media

[Plex](https://www.plex.tv) is a media server, and it serves the library to the TVs and devices in the house and to family elsewhere: family photos and home videos, personal video projects, and a film and TV library.

### Household tasks

[Vikunja](https://github.com/go-vikunja/vikunja) is an open-source task manager, and I run our own copy for household work. My wife and I and our AI agents work from the same boards, each under their own account. Agents act under a bot identity, so it is clear which tasks were added by an agent. This allows our household to manage our day-to-day tasks much like a team might in a workplace.

### Re-encoding video

Video files vary a lot in how much space they take for the same picture quality. [Tdarr](https://github.com/HaveAGitGat/Tdarr) is a tool that re-encodes video automatically against a set of rules. I ran it across the library to convert older files to a newer, smaller format, and it has let me reclaim terabytes of storage without replacing any disks.

### Other apps

Smaller services have come and gone around the main ones. A VPN endpoint lets me reach the home network from away if I ever need to work on the server remotely. A speed monitor tests the internet connection on a schedule and keeps the results, which helps show when an internet issue is on the provider's side. [Home Assistant](https://www.home-assistant.io) handles smart home automation, e.g., light and thermostat routines. Two services support the rest: [DuckDNS](https://www.duckdns.org) keeps a public name pointed at our home connection even when its address changes, and [SWAG](https://github.com/linuxserver/docker-swag) is the reverse proxy package that routes outside requests to the right service and keeps its security certificates renewed.

### Backups

The important files are copied to two places: a cloud storage service, and an on-site external hard drive kept as cold storage. The backups have been used in real incidents: a drive that filled the system log with errors until I found the source, a security certificate that needed renewing, and an internet outage that took the house's local services down with it. After each incident I wrote a short note on what failed and what I changed, which aids in troubleshooting (with the help of my agent) when something similar happens again.

## How I run it

- Work from logs and live state, not from the first theory that fits.
- Monitor with scripts that cost nothing while idle. The [agent case study](../personal-agent-operations/) describes the watcher setup.
- Give agents read-only access first, and wider access only for a named purpose.
- Prefer changes I can undo, and take a snapshot before a risky one.
- Write decisions and traps down in the [Shared Brain](../shared-brain/). Keep status in the tools that own it.