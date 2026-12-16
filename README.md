<p align="center"><img src="assets/banner.png" alt="Ultimate Hermes Agent Setup. My whole Hermes setup. One command. Steal it." width="100%"></p>

# Ultimate Hermes Agent Setup

**My whole Hermes setup. One command. Steal it.**

[![Hermes 1.0.4+](https://img.shields.io/badge/Hermes-1.0.4%2B-C90302?style=flat-square&labelColor=050404)](https://github.com/NousResearch/hermes-agent)
[![MIT licence](https://img.shields.io/badge/licence-MIT-C90302?style=flat-square&labelColor=050404)](LICENSE)
[![One-command install](https://img.shields.io/badge/install-one%20command-C90302?style=flat-square&labelColor=050404)](#install)

A clean starter profile for the video. Requires Hermes 1.0.4 or newer and Git. MIT licence. Author: sharbelxyz.

## Install

**One command.** Paste it into your terminal:

```bash
hermes profile install github.com/sharbelxyz/hermes-ultimate-setup --alias
```

## Contents

- [Install](#install)
- [Start here](#start-here)
- The 9 layers: [1 The Brain](#1-the-brain) · [2 The Personality](#2-the-personality) · [3 A Lean Toolset](#3-a-lean-toolset) · [4 Safety](#4-safety) · [5 Skills](#5-skills) · [6 Memory](#6-memory) · [7 The Bot Team](#7-the-bot-team) · [8 Routines](#8-routines) · [9 Your Phone](#9-your-phone)
- [A few safety notes](#a-few-safety-notes)
- [Updating](#updating)

## Start here

Choose your AI provider and main model:

```bash
hermes -p hermes-ultimate-setup model
```

Follow Hermes' sign-in steps for your chosen provider.
If it asks for an API key, enter your own in Hermes' setup, not in chat. No keys come with this profile.

Start a chat:

```bash
hermes -p hermes-ultimate-setup chat
```

<p align="center"><img src="assets/layers.png" alt="The 9 layers, stacked: The Brain, The Personality, A Lean Toolset, Safety, Skills, Memory, The Bot Team, Routines, Your Phone" width="100%"></p>

## 1 The Brain

You choose the main model. The six background model tasks follow it by default: compression, vision, approval, title generation, curator and background review.
These tasks shorten chats, read images, check actions, name chats and review saved knowledge or recent work. They are not automatically free or cheaper.

Paste this prompt:

```text
Keep my main chat on my current model. Then look at all my auxiliary tasks, like compression, vision, approval, title generation and background review, and suggest a cheaper model for each one. Show me the config changes before you save them.
```

Include curator when checking all six tasks. Pick a model that can read images for vision. Check prices before changing models.

## 2 The Personality

Includes a short SOUL.md, the file that guides how your agent behaves. It puts the answer first, skips filler and asks before risky actions.
USER.md starts with blank fields.

Tell your agent about yourself, or paste the prompt below, and approve the memory it saves.

Paste this prompt:

```text
Ask me 5 questions about how I work and how I want you to talk to me. Then rewrite my SOUL.md with the answers, keep it under 30 lines, and show me before you save it.
```

## 3 A Lean Toolset

Includes automatic Tool Search. Hermes can find tool instructions when needed instead of loading every tool's full instructions into each message.
This changes how tools are found, not what they are allowed to do.

Paste this prompt:

```text
Audit what you load into every message. List each part with its size, show me what I haven't used in 30 days, and suggest what to cut or hide behind Tool Search. Change nothing until I say yes.
```

## 4 Safety

Includes smart approvals, two blocked command patterns and checkpoints, which are saved file snapshots you can restore.
The approval model follows your main model until you choose a cheaper one. No MCP servers, which connect agents to outside tools, are included.

Paste this prompt:

```text
Open my config.yaml. Make sure approvals.mode is smart, and set auxiliary.approval to a cheap model that's different from my main model. Add approvals.deny with "rm -rf *" and "git push --force*" (keep the quotes). Set trust: untrusted on every MCP server I didn't build myself, and set checkpoints.enabled to true. Show me the changes before you save them.
```

For any MCP server you did not build, use `trust: untrusted` and check which tools it can use.

## 5 Skills

No third-party skills are included or installed for you. Skills are saved instructions for repeat tasks.
Use the notes below to add the ones you want. The commands target only this profile.

After finishing a useful task, paste:

```text
/learn what we just did and save it as a skill called client-report.
```

### Agent Reach

Source: https://github.com/Panniantong/Agent-Reach

Find it in the Hermes Market. No Hermes-specific install command was confirmed from the installed copy's details.

### Planning With Files

Keeps a plan and progress notes in files. The official Hermes guide lists these commands:

```bash
hermes -p hermes-ultimate-setup skills install OthmanAdi/planning-with-files/.hermes/skills/planning-with-files --yes
hermes -p hermes-ultimate-setup plugins install OthmanAdi/planning-with-files/.hermes/plugins/planning-with-files
hermes -p hermes-ultimate-setup plugins enable planning-with-files
```

Source: https://github.com/OthmanAdi/planning-with-files/blob/master/docs/hermes.md

### Ponytail

Helps keep coding work small and focused. The installed official INSTALL.md lists:

```bash
hermes -p hermes-ultimate-setup plugins install DietrichGebert/ponytail --enable
```

Source: https://github.com/DietrichGebert/ponytail

This adds a plugin, including skills and automatic behaviour. Read its instructions before enabling it. If installation fails, stop and check its current instructions. Do not bypass a safety check.

### I Have ADHD

Find it in the Hermes Market. The installed skill confirms the name `i-have-adhd` and MIT licensing, but its local listing does not confirm an official install command.

These install commands were checked against the source instructions, not run as part of this package. Start a new chat after installing. If this profile's gateway is already running, restart it to load new plugins. A gateway is the background service that keeps the agent available.

## 6 Memory

Includes approval before Hermes saves built-in memory. No memories or personal details come with the profile.
This setting does not control every outside memory service you might add later.

Paste this prompt:

```text
Show me everything in my USER.md and MEMORY.md. Keep only short rules, move any long processes into skills, and show me the changes before you save them.
```

## 7 The Bot Team

No extra agents or team tasks are included. Automatic dispatch from Kanban's Review column is off, so review does not start another agent on its own.
Use the prompt below to add Research. Kanban is the task board that routes work between agents.

Paste this prompt:

```text
Create a new agent called Research by cloning my main one. Its only job is research. Rewrite its SOUL.md so it always cites its sources and never acts without asking me first. Then write a one-line description of its job, so the Kanban board knows what to send it.
```

Cloning copies parts of your current setup and may copy personal memory or credentials. Review what will be copied before approving it. Never publish a clone without checking it.

## 8 Routines

Includes one weekday 8am example brief. It arrives paused, uses only priorities you provide or sources you connect, and saves its output locally.
It does not come connected to your calendar, inbox or Telegram. Use the prompt below to set those up yourself.

Paste this prompt:

```text
Every weekday at 8am, check my calendar and inbox and send me a short brief on Telegram. If there's nothing important, reply with [SILENT].
```

Tell the agent to adapt the included example rather than create a duplicate. Review account access, the delivery chat and model costs before turning it on.

### Turn on the included example

Read `cron/jobs.json` first. Set your timezone, like `Europe/Amsterdam`. Replace `YOUR_TIMEZONE` below with your own:

```bash
hermes -p hermes-ultimate-setup config set timezone YOUR_TIMEZONE
```

Provide your priorities in this profile, then review and resume the example:

```bash
hermes -p hermes-ultimate-setup cron list --all
hermes -p hermes-ultimate-setup cron resume weekday-morning-brief
hermes -p hermes-ultimate-setup gateway start
```

It runs Monday to Friday at 8am in your configured timezone. The gateway must stay running and your computer must be awake. Output stays on your computer unless you change the delivery setting. `[SILENT]` means there is nothing important to report.

Pause it again:

```bash
hermes -p hermes-ultimate-setup cron pause weekday-morning-brief
```

## 9 Your Phone

No web app or phone connection is enabled by this profile. Use the prompt below to add private phone access through Tailscale, a private network between your devices.
Tailscale Serve shares the local app inside that private network, not on the open internet.

Paste this prompt:

```text
Help me set up the Hermes web app so I can use you from my phone. Keep the web app only on this computer (127.0.0.1), share it with my phone only through Tailscale Serve, register its Tailscale address with hermes webapp register, and explain each step before you run it.
```

Never put the web app on the open internet, even with a password. Never use Tailscale Funnel.

## A few safety notes

Back up config.yaml before accepting changes. Keep passwords and API keys out of chat and public files.

Approvals and blocked commands do not make a separate, locked-down computer. Existing logins on your machine may still be available to the agent. Checkpoints can restore files, but cannot undo payments, messages or other outside actions.

This profile includes no MCP servers, account connections, bot tokens or personal data. You choose and approve anything you add.

## Updating

```bash
hermes profile update hermes-ultimate-setup
```

Updating this profile replaces SOUL.md and USER.md with the published versions, so back up your own edits first. Your config.yaml is kept on normal updates.

---

Made by [Sharbel](https://www.youtube.com/@sharbelxyz). More Hermes setups on [YouTube](https://www.youtube.com/@sharbelxyz).
