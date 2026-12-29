---
title: "Umber Finch in Claude Desktop: What the Sources Show"
date: 2026-12-29
lastmod: 2026-12-29
draft: false
description: "What was Umber Finch in Claude Desktop? What Anthropic says it collected, what researchers found, who was affected, and which versions remove it."
keywords: ["umber finch", "claude desktop umber finch", "umber-finch.bin", "claude desktop device check", "claude desktop privacy", "anthropic fraud prevention test", "umber finch gdpr", "remove umber finch"]
author: "Pranoti Kshirsagar"
reading_time: "7 min"
tags: ["Claude", "Claude Desktop", "Anthropic", "privacy", "GDPR", "AI vendor risk"]
category: "perspectives"
pillar: "AI Adoption"
featured_image: "/images/ai-guides_perspectives/claude-desktop-umber-finch.webp"
faq:
  - question: "What is Umber Finch in Claude Desktop?"
    answer: "Umber Finch is code inside Claude Desktop that checked users' computers. It was stored in an encrypted file called umber-finch.bin. Anthropic describes it as a fraud prevention test. It has been turned off and the code is being removed."
  - question: "Does finding umber-finch on my computer mean my data was collected?"
    answer: "No. Anthropic says having the file does not mean that the check ran or that any data was collected."
  - question: "Did Umber Finch read my Claude chats?"
    answer: "Anthropic says the test did not read chats, documents or anything you typed. LiteLoaderCC saw no chat-reading call among the 153 queries it ran, but says it cannot rule out every code path."
  - question: "Which Claude Desktop version removes Umber Finch?"
    answer: "Anthropic lists version 20.3155.2 on the stable channel, 20.9373.0 or higher on latest, and 19.39161.8 or higher on staggered."
  - question: "Were Claude Team and Enterprise accounts affected?"
    answer: "Anthropic says the test never ran on Team, Enterprise or API accounts, or on Claude Code in the terminal. A personal account used on a work device may have been included."
sidebar_links:
  - title: "Claude Account Banned? Why It Happens and How to Appeal"
    url: "/perspectives/claude-account-banned/"
  - title: "MCP Security in Claude Code: What Full Machine Access Really Involves"
    url: "/perspectives/claude-code-mcp-credential-security/"
  - title: "Claude Team Plan for Scientists"
    url: "/perspectives/claude-team-plan-for-scientists/"
---

**Umber Finch was hidden code inside Claude Desktop that checked users' computers.** [Anthropic says](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) it ran from 15 to 27 December 2026 on fewer than 10% of Free, Pro, Max and Ultra accounts using the app. It is now turned off. To remove the leftover code, Anthropic says to update Claude Desktop to version **20.3155.2** or the equivalent for your release channel.

Two things are easy to mix up: what the code *could* check and what Anthropic says it *actually collected*. This post keeps them apart.

## What was Umber Finch?

Anthropic calls it a [fraud prevention test](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude). The stated reason is a spike in account abuse, including fake accounts created in bulk and resold to people who were banned or who live in unsupported regions.

The technical detail comes from WJZ_P, the developer of LiteLoaderCC, an unofficial plugin framework for Claude Desktop. Their [report](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md) describes how it worked on Windows:

1. The app shipped with an encrypted file, `umber-finch.bin`.
2. About 30 seconds after login, an eligible client contacted Anthropic's server.
3. The server sent back a key and a list of checks to run.
4. The key unlocked a small program that queried the computer and built an encrypted report.

## Timeline: December 2026

| Date | What happened | Source |
|---|---|---|
| 15 December | Test starts | [Anthropic](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) |
| 27 December, about 02:00 (UTC+8) | WJZ_P publishes the breakdown on the Linux Do forum | [LiteLoaderCC](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/README.en.md) |
| 27 December, 19:55 (UTC) | Addy Osmani of Anthropic [says on X](https://x.com/addyosmani/status/2137276318526148657) that the test is off | [X](https://x.com/addyosmani/status/2137276318526148657) |
| 28 December, 11:03 (UTC+8) | Version 20.3155.2 is uploaded without the module | [LiteLoaderCC](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/evidence/umber-finch/20.3155.2/verification.json) |
| 28 December | Kingy AI publishes its check of a Mac | [Kingy AI](https://kingy.ai/blog/claude-desktop-umber-finch-mac/) |
| 29 December, 00:52 (UTC) | Anthropic's Help Center article was last updated | [Anthropic](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) |

UTC+8 is eight hours ahead of UTC, so about 26 hours passed between the breakdown and Osmani's post.

[Osmani wrote](https://x.com/addyosmani/status/2137276318526148657): "This was a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude, which is against our policy. It didn't read your chats and we've turned off the test."

## What data did Umber Finch collect?

[Anthropic says](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) the details varied by device, but included:

- **Device identifiers:** machine IDs, hardware serial numbers and public keys from the security chip (TPM)
- **Hardware:** processor, memory, graphics card and disk model
- **System and security:** operating system version, disk encryption and antivirus status
- **Network:** connection type, including whether a VPN or proxy was in use
- **Region:** time zone, language and country
- **Device setup:** whether the computer was accessed remotely, or managed by an employer or school
- **Specific tools:** whether certain tools were present, such as ones that disguise a device

Anthropic says the device identifiers were hashed on the computer before sending. The one exception is a public key created by the app, which was hashed before storage. It also says the test did not read chats, documents or anything you typed.

## Why "136 fields" is not what Claude sent about you

All four numbers below come from LiteLoaderCC's work on Windows version 20.3155.1: its [English report](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md) and its [technical analysis](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md) (in Chinese).

| Number | What it means |
|---|---|
| **153** | System queries made in an offline test run on Windows |
| **136** | Fields in the report that this offline run produced |
| **26** | Checks Anthropic's server requested in one captured live session |
| **20** | Readable fields sent in that session, alongside a hardware-key proof and an encrypted block |

The offline run used a test process and some placeholder inputs. [LiteLoaderCC says](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md) it shows what the component "can ask", not what Claude "reported". Its [technical analysis](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md) also says the encrypted block can only be opened with the server's private key. None of the sources linked here independently confirms what a full, real report contained.

The capability was still broad, according to LiteLoaderCC. The offline queries covered user names, listening network ports, loaded modules and security software. A separate part of the code could count keyboard and mouse events over five seconds. It counted events, not which keys were pressed.

[Anthropic's list](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) does not mention that counter, user names or open ports. Anthropic says the details varied by device.

## Was Umber Finch on Mac too?

Yes, the file was. [Kingy AI](https://kingy.ai/blog/claude-desktop-umber-finch-mac/) found two copies on one Mac: one inside the running app (19.56994.1) and one inside a downloaded update (20.3155.1). The second has exactly the same SHA-256 fingerprint as the [Windows file LiteLoaderCC published](https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/evidence/umber-finch/SHA256SUMS).

That proves the file shipped on both systems. It does not prove the check ran on that Mac, and Kingy AI says so. It also did not repeat the Windows experiments.

**Phones:** [Anthropic says](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) its iOS and Android apps included code related to a similar test. That is also turned off, and app updates will remove the code.

## How to remove Umber Finch from Claude Desktop

[Anthropic lists these versions](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) as free of the test code. If yours is older, update:

| Release channel | Version without the test code |
|---|---|
| Stable (default) | 20.3155.2 |
| Latest | 20.9373.0 or higher |
| Staggered | 19.39161.8 or higher |

Anthropic says Claude Desktop updates itself, unless you use Linux or your organisation manages updates. You can also download it from [claude.ai/download](https://claude.ai/download). On your phone, install the next Claude update when it appears.

**Finding the file is not proof that you were in the test.** [Anthropic says](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) it does not mean the check ran or that data was collected.

[Anthropic says](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) you do not need to do anything to have the data deleted. It is deleting the data "except in limited circumstances where we're legally required to keep it". If you are in the EU and want to know what it holds about you, you have a right to ask under [Article 15 of the GDPR](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679#art_15). I also cover this in my post on [Claude account bans](/perspectives/claude-account-banned/).

## My perspective

This is a huge breach of trust and transparency, two crucial elements of responsible AI. Also, I think the only reason Anthropic admitted to this is because they were caught.

I think this "stunt" likely broke a bunch of articles under the [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj), if users in the EU were part of it. Anthropic has not said which countries were included.

### Which GDPR articles are relevant?

| Article | What it requires | What the sources show |
|---|---|---|
| **[Article 5(1)(a)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679#art_5)** | Personal data must be processed "lawfully, fairly and in a transparent manner" | [Anthropic says](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) the code "led to confusion about what data we were collecting, and why". Its article does not say that users were told beforehand |
| **[Article 13](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679#art_13)** | People must be told the purposes, the legal basis and the storage period when their data is collected | [Anthropic's article](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) about this test came after the test had ended |
| **[Article 6](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679#art_6)** | Processing needs a legal basis, such as consent or legitimate interests | [Anthropic's article](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) does not name the legal basis for this test |

**The likely counterargument:** Anthropic's [Privacy Policy](https://www.anthropic.com/legal/privacy) (effective 10 December 2026) says it collects device identifiers and connection information. It names fraud prevention as a purpose and legitimate interests as one of the legal bases. But it does not mention hardware serial numbers, antivirus status, disk encryption or VPN use.

If you think your data was involved, [Article 77 of the GDPR](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679#art_77) gives you the right to complain to a data protection authority.

## How far can you trust these sources?

- **[Anthropic](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)** is the only party that knows what it received. It is also describing its own conduct.
- **LiteLoaderCC** [published its evidence](https://github.com/LiteLoaderCC/claude-risk-control-report/tree/main/evidence/umber-finch), but it is not neutral. The developer [says](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/README.en.md) their account was banned, and the project page is openly hostile to Claude. I link to the project as evidence. I do not recommend installing it.
- **[Kingy AI](https://kingy.ai/blog/claude-desktop-umber-finch-mac/)** examined one Mac and states its limits clearly.

## Umber Finch FAQ

### What is Umber Finch in Claude Desktop?

Code that checked users' computers. It was stored in an encrypted file called `umber-finch.bin`. [Anthropic describes it](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) as a fraud prevention test, now turned off.

### Does finding umber-finch on my computer mean my data was collected?

No. [Anthropic says](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) the file alone does not show that the check ran.

### Did Umber Finch read my Claude chats?

[Anthropic says no](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude). LiteLoaderCC saw no chat-reading call among the 153 queries it ran, but [says it cannot rule out every code path](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md) (report in Chinese).

### Which Claude Desktop version removes Umber Finch?

[Anthropic lists](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) 20.3155.2 on stable, 20.9373.0 or higher on latest, and 19.39161.8 or higher on staggered.

### Were Claude Team and Enterprise accounts affected?

[Anthropic says no](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude). A personal account used on a work device may have been included.

---
*Sources checked with Claude assistance on 29 December 2026. Browse all [Perspectives](/perspectives/) or [get in touch →](https://thesciencetalk.com/contact-us/)*
