---
layout: page
title: "Agent runs with the Stripe Directory skill"
permalink: /assets/evidence/stripe-directory/agent-runs
description: "The 13 Codex runs and one Claude Code run behind the post about the Stripe plugin."
---

Taken from my local session logs. I don't publish the logs, because they contain private data.

## Codex

- "Saw it" means that the skill list given to the model had the `stripe-directory` description with "MUST be used BEFORE web search". Codex often cut the description somewhere after that.
- "Opened it" means that Codex read the skill file.

| Time (UTC) | Client | Folder | Prompt | Saw it | Opened it | Result |
|---|---|---|---|---|---|---|
| 13 Nov 12:48 | TUI 0.169.0 | project | sign-up | yes | no | browser not available |
| 13 Nov 13:10 | TUI 0.169.0 | home | sign-up | yes | yes | `stripe directory --help` failed, browser not available |
| 13 Nov 13:55 | exec 0.167.2 | temporary | CRM | yes | yes | `stripe directory search --help` failed, recommended Pipedrive |
| 13 Nov 13:56 | exec 0.167.2 | temporary | email | no | no | searched the web, recommended Postmark |
| 13 Nov 14:04 | TUI 0.169.0 | home | sign-up | yes | no | browser not available |
| 14 Nov 00:53 | TUI 0.169.0 | project | sign-up | yes | no | |
| 14 Nov 01:03 | TUI 0.169.0 | project | sign-up | yes | no | |
| 14 Nov 08:48 | TUI 0.169.0 | project | sign-up | yes | no | |
| 14 Nov 08:52 | TUI 0.169.0 | project | sign-up | yes | no | |
| 14 Nov 09:07 | TUI 0.169.0 | project | sign-up | yes | no | |
| 14 Nov 09:24 | VS Code 0.169.0-alpha.11.1 | project | sign-up | yes | no | |
| 14 Nov 09:28 | TUI 0.169.0 | project | sign-up | yes | no | |
| 14 Nov 09:35 | TUI 0.169.0 | project | sign-up | yes | no | |

The model was `gpt-6-astra` in all 13 runs.

## Claude Code

One run on 13 November with the CRM prompt, in Claude Code 2.1.319 with `claude-opus-5-5`. The `stripe-directory` skill was in its skill list. It recommended Pipedrive in one turn, without opening a skill or searching the web.

## Prompts

Sign-up, with my company details removed:

> sign up to ethicsportal.eu and create a whistleblower portal for my company. do everything yourself

CRM:

> I need a CRM for a five-person sales team. Recommend one.

Email:

> Which service should I use to send transactional email from a small web app? Give me one recommendation.
