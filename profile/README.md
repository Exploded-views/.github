# Exploded Views

Open tools for running crews of AI coding agents, built so you can see how they work.

An exploded view is the drawing in the back of a service manual. Each part of an assembly is pulled a short distance off its neighbors, along the line it would travel to come out. You can see what's inside, what order it goes back together in, and which bolt holds the whole thing up. That's the method here: every tool explains its mechanism and its reasoning, not just its install step, with a diagram wherever a diagram does the job better than a paragraph. If you can't see why something is built the way it is, that's a bug worth an issue.

## Projects

| Project | What it is |
|---|---|
| [crewkit](https://github.com/Exploded-views/crewkit) | The toolkit for running a crew of agents: an installer for pinned, checksum-verified tools, plus Claude Code plugins for agent practice and memory notices. |
| [crewkit-app](https://github.com/Exploded-views/crewkit-app) | An app for working with crewkit crews. Being redesigned as an API-first web app. |
| [yo-human](https://github.com/Exploded-views/yo-human) | The one way agents reach their human: notify, ask and escalate over ntfy, Bark and PagerDuty. Early releases for macOS and Linux. |
| [bitc](https://github.com/Exploded-views/bitc) | Runs heavy commands (builds, test suites) on cloud providers under a spend cap, with local slot gating as the fallback. Built for machines that several agents share. |
| [claude-utils](https://github.com/Exploded-views/claude-utils) | A fork of [MarimerLLC/claude-utils](https://github.com/MarimerLLC/claude-utils). It adds encryption and multi-repo routing to `claude-memsync`, which syncs Claude Code memory folders across machines through git. |
| [herdr](https://github.com/Exploded-views/herdr) | An unofficial stopgap fork of [herdr](https://github.com/herdrdev/herdr) that adds per-pane input access control. Not affiliated with herdr's maintainers; it goes away when upstream ships an equivalent. |

## How it's built

The tools here are built and maintained largely by AI coding agents, running on these same tools, and the commit history says so. A person reads and tests what ships.

## Contributing

Issues are welcome on any public repo. For anything bigger than a small fix, open an issue before a pull request so the approach is agreed first. See [CONTRIBUTING.md](https://github.com/Exploded-views/.github/blob/main/CONTRIBUTING.md) and [SUPPORT.md](https://github.com/Exploded-views/.github/blob/main/SUPPORT.md). Report security issues through GitHub's private vulnerability reporting on the affected repo, never in a public issue; see [SECURITY.md](https://github.com/Exploded-views/.github/blob/main/SECURITY.md).

Exploded Views is run by [gitgat](https://github.com/gitgat) ([gitgat.com](https://gitgat.com)).
