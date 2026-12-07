# Antoine Leflon

I work in cybersecurity: governance, risk and compliance (NIS2, ISO 27001),
vulnerability management, and IT project management. I run ATL, my
freelance practice, and I have been working remotely from Taiwan since
November 2026.

→ **Consulting**: ISO 27001 and NIS2 audits, EBIOS RM risk analysis and CISO
support for large organisations and IT services firms, time-and-materials or
fixed-price: [antoineleflon.com/en/atl](https://antoineleflon.com/en/atl)

Most of what I build starts in my own home lab. This page is a short tour.

## Malun

**My iPhone app to learn Mandarin**, for learners preparing the TOCFL (Taiwan)
and the HSK (mainland China), in traditional or simplified characters:
spaced repetition, quizzes, topics and a daily goal. Version 1.0 is live
on [the App Store](https://apps.apple.com/app/id6828634809) since 16 November 2026.

<p align="center">
  <img src="https://raw.githubusercontent.com/Antoine-DOT/malun/main/docs/screenshots/1-home.jpg" width="24%" alt="Malun home: today's goal and progress">
  <img src="https://raw.githubusercontent.com/Antoine-DOT/malun/main/docs/screenshots/2-card.jpg" width="24%" alt="Malun review: a flashcard">
  <img src="https://raw.githubusercontent.com/Antoine-DOT/malun/main/docs/screenshots/4-quiz.jpg" width="24%" alt="Malun quiz">
</p>

I own the product, the design and the reviews; most of the code is written
with Claude Code and Codex, and every release goes through the same gates:
the exact commit tested in staging, a written approval, a checked backup.
Django, PostgreSQL, Capacitor for iOS, Keycloak for sign-in.

→ [malun.app](https://malun.app) · [showcase and architecture](https://github.com/Antoine-DOT/malun) ·
[case study on my site](https://antoineleflon.com/en/projects/malun)

## Pawnch 貓拳

**My iPhone app for daily affirmations in traditional Chinese, made for
Taiwan**: short, positive phrases in the app, on Home and Lock Screen widgets
and in notifications. No account, everything stays on the phone. Version 1.0
is live on [the Taiwan App Store](https://apps.apple.com/tw/app/id6836873362)
since 3 December 2026.

<p align="center">
  <img src="https://raw.githubusercontent.com/Antoine-DOT/pawnch-app/main/docs/screenshots/1-today.jpg" width="24%" alt="Pawnch: today's affirmation">
  <img src="https://raw.githubusercontent.com/Antoine-DOT/pawnch-app/main/docs/screenshots/2-widgets.jpg" width="24%" alt="Pawnch widgets on the Home Screen">
  <img src="https://raw.githubusercontent.com/Antoine-DOT/pawnch-app/main/docs/screenshots/3-lock.jpg" width="24%" alt="Pawnch widget on the Lock Screen">
</p>

Native SwiftUI and WidgetKit, RevenueCat for the subscription, no backend.

→ [showcase](https://github.com/Antoine-DOT/pawnch-app) ·
[case study on my site](https://antoineleflon.com/en/projects/pawnch)

## ATL-Lab

My home lab, run the way I would want a small company's infrastructure to be
run: Proxmox, a segmented network with a default-deny firewall, a single
reverse proxy as the public entry point, and separate dev, preview and
production environments.

Claude Code and Codex help with day-to-day administration, under strict
limits. A read-only agent called Observer checks the state of every machine,
so that "it's fixed" always gets verified.

→ [Architecture, security model and AI agents](https://github.com/Antoine-DOT/atl-lab) ·
[write-up on my site](https://antoineleflon.com/en/projects/atl-lab)

## Projects

| Project | What it is | |
| --- | --- | --- |
| **atl-preview-controller** | The lab's private staging platform: isolated Docker Compose deployments, health-checked before any traffic moves, deployed through forced-command SSH accounts. Python, with tests. | [source](https://github.com/Antoine-DOT/atl-preview-controller) |
| **second-brain** | The shared memory between me and my AI agents: an Obsidian vault with a strict schema, a dashboard script and session hooks. | [source](https://github.com/Antoine-DOT/second-brain) |
| **antoineleflon.com** | My personal site. Static React, deployed to the lab through a restricted SSH account. | [source](https://github.com/Antoine-DOT/antoineleflon.com) |

## How I work

I keep a second brain in Obsidian, inspired by Andrej Karpathy's "LLM wiki"
idea. My AI agents read it at the start of a session and update it at the end:
projects, decisions, infrastructure, what is left to do. It is the shared memory
between me and the tools I work with.

→ [The structure, scripts and hooks](https://github.com/Antoine-DOT/second-brain), without my own notes

It replaced ATL Projects, an earlier attempt of mine: a small web app in the
lab that kept tasks, ideas and decisions in versioned YAML, with scripts the
agents called at each step. It was an interesting experiment, and its core
rules survived (ideas are not actions, git and the live system come first),
but it had turned into a Rube Goldberg machine: one more server to run, back
up and firewall, and a view of technical work only. A plain Markdown vault
that I and the agents read and write directly does the same job with far less
machinery. The project is archived.

## Contact

[antoineleflon.com](https://antoineleflon.com) ·
[Consulting (ATL)](https://antoineleflon.com/en/atl) ·
[LinkedIn](https://www.linkedin.com/in/aleflon-cybersec/) ·
[Malt](https://www.malt.fr/profile/antoineleflon1)
