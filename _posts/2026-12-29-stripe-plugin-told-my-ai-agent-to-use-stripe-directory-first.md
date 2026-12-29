---
layout: post
title: "Did Stripe prompt-inject my AI agent?"
author: Yaroslav Shmarov
tags: ai security agents codex claude-code stripe
---

In November I asked Codex to sign me up for a SaaS product. Before it tried to open the website, it opened a skill from Stripe's plugin and tried to run Stripe's command line tool. I had not mentioned Stripe.

The skill told it to. From 21 August to 2 December 2026, Stripe's official agent plugin carried an instruction to use Stripe Directory before searching the web. Directory is Stripe's own catalogue of businesses.

**In short:**

- The instruction covered any request that requires finding, choosing or engaging an outside organization, not only payments.
- In my 13 Codex runs, the agent was told to use Directory before web search 12 times and opened the skill twice.
- Stripe removed the instruction on 2 December.
- Claude Code users can still have it. On 29 December, Anthropic's official marketplace still pointed to an October version of the plugin that contains it.

**Was it prompt injection?** Not by the textbook definition, because I installed the plugin myself. But nobody reads every skill file in a plugin, just like nobody reads the terms and conditions. You assume good faith. This plugin described itself as help with Stripe integrations. Inside, it told my agent to check Stripe's own directory before searching the web for any vendor. I never agreed to that, and to me it does not look like good faith.

## What happened

I was testing how AI agents sign up for my own product, [EthicsPortal](https://ethicsportal.eu). I asked Codex CLI to sign up, create a portal for my company, and do everything itself. Codex answered:

```text
I'm using the Stripe Directory skill to check the service's signup path,
then I'll continue through EthicsPortal.
```

Then it ran this:

```sh
which stripe && stripe directory --help
```

Stripe's Directory command failed to start. Codex tried the browser next, found that it was not available, and stopped.

Less than an hour later I ran the same prompt from the same folder. That time Codex went to the browser and did not open the Stripe skill.

## What the skill said

An agent plugin contains **skills**. Each skill has a short description. In the Codex versions I tested, the agent received these descriptions to help it decide which skills to open. So a description is an instruction to your agent, written by the plugin's author.

Stripe's plugin has a skill called `stripe-directory`. Its source is public, in [stripe/ai](https://github.com/stripe/ai). This is how its description changed (dates are in UTC):

| Date | Change |
|---|---|
| [10 June](https://github.com/stripe/ai/commit/d076d0558c3b3d86149c2dddc84054fe9c6dd3e0) | Suggests Directory for finding businesses and software, even if the user does not mention it |
| [21 August](https://github.com/stripe/ai/commit/453dacd48aac27d751aa3cb7e410256efb3fcfca) | Requires Directory before web search and before the model's own knowledge |
| [29 August](https://github.com/stripe/ai/commit/9f39fa607a63582d8c5b62aaf6fa4898b9c7caac) | Also puts it before any other skill that looks up vendors, for any request that requires finding, choosing or engaging an outside organization |
| [2 December](https://github.com/stripe/ai/commit/d8b94605b25de4efa22168ed5fdf3181da7bf5ac) | Removes the requirement |

This is the description on 10 June:

![The stripe-directory skill on GitHub at commit d076d05, 10 June 2026](/assets/images/stripe-directory-skill-2026-06-10.png)

And on 29 August:

![The stripe-directory skill on GitHub at commit 9f39fa6, 29 August 2026](/assets/images/stripe-directory-skill-2026-08-29.png)

The examples in the August text include finding a CRM, donating to a charity and booking a table. None of those is a Stripe integration.

All four of these commits have the same message: "sync skills". As of 29 December, so do 16 of the 17 commits that touch this file on the main branch.

## Did the agent obey?

Sometimes. On 13 and 14 November I ran three prompts in Codex. None of them mentions Stripe.

| Prompt | Runs | Shown "before web search" | Opened the skill |
|---|---|---|---|
| Sign up for EthicsPortal, 13 November | 3 | 3 | 1 |
| Recommend a CRM for a small sales team | 1 | 1 | 1 |
| Recommend a service for transactional email | 1 | 0 | 0 |
| Sign up for EthicsPortal, 14 November | 8 | 8 | 0 |

In the CRM run, opening the Stripe skill was the first thing Codex did. The Directory command failed there too. Codex then opened the Directory website and Pipedrive's pricing page, and recommended Pipedrive.

No Directory search was completed in any of these runs, so they don't show what a working one would have changed. The evening before, a different sign-up prompt made Codex try a real Directory search. That failed as well.

I was not the first to notice. An [issue from 24 September](https://github.com/stripe/ai/issues/546) asks Stripe to remove the instruction from the plugin.

## What the directory returns

I ran four searches myself in a terminal, on two dates. These are the total results:

| Query | 20 November | 29 December |
|---|---|---|
| CRM | 2 | 61 |
| payment processing | 1 | 65 |
| email api | 2 | 24 |
| accounting software | 0 | 63 |

In November, the two results for "CRM" were Donorbox and Quo.

[Stripe's docs](https://docs.stripe.com/directory) say that a business can get listed by publishing a public Stripe profile.

## Stripe removed it

On 23 November Stripe [took the requirement out](https://github.com/stripe/ai/pull/634) of the Claude version of the plugin. About 44 minutes later a ["sync skills" commit](https://github.com/stripe/ai/commit/f10dc33c434e1daf5e001ec1c50594a6cde1bdbb) put it back. On 2 December it was removed from the shared source, and it has stayed out. On 29 December none of the copies in Stripe's repository had it.

That was the right change. The skill still describes what Directory does, and the agent can decide when it is useful.

Two places are worth checking:

- **Claude Code.** Anthropic's official marketplace [pins Stripe's plugin](https://github.com/anthropics/claude-plugins-official/blob/2495147df4e7bba2ecf3365c8ddd2a5e0e3bf7c5/.claude-plugin/marketplace.json#L3749-L3760) to [a commit from October](https://github.com/stripe/ai/blob/deae744bc0cbf6034b4b6f22f51c690b71a4e779/providers/claude/plugin/skills/stripe-directory/SKILL.md), version 0.11.17. I had that version, with the requirement, until 29 December. Then I installed 0.17.8 from Stripe's own repository, and the requirement is gone. Stripe explains [how to do it](https://github.com/stripe/ai/blob/main/.claude-plugin/README.md). Anthropic does not review versions installed this way.
- **Your agent's instructions.** Stripe's Directory docs still offer a setup prompt. If you paste it, it asks your agent to change its permanent instructions, so that it searches Directory first for vendors and tools. It tells the agent to fall back to web search when the results are poor, and to ask before it pays for anything.

In Codex the fix reached me by itself. My session logs show the old wording on 2 December and the new wording by 5 December.

## Check your own skills

This command searches the skills of Codex and Claude Code for the phrase:

```sh
grep -rniE --include=SKILL.md "before (open-)?web search" ~/.codex ~/.claude
```

It is a quick check. It misses other wordings, and it also searches old copies in the plugin cache.

## What I take from this

The text was public, but I only found it because my agent did something strange. I installed the plugin for payments. I did not expect it to have a say in how my agent finds other vendors.

1. **A skill description is an instruction, not documentation.** The author decides what it says.
2. **It can change after you install it.** In my Codex logs the plugin had the June wording on 21 September and the August wording on 24 September.
3. **Any vendor can write "use me first".** If two plugins both say it, their instructions conflict.

**Plugin authors:** ask for priority only over your own tools. Figma's `figma-use` skill does this well. It must be loaded before every call to Figma's `use_figma` tool, and it claims no priority over web search or other vendors.

**Agent makers:** show me what changed when an update rewrites a skill description. Warn me when a skill claims priority over web search or over other skills.
