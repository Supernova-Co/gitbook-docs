---
description: >-
  How to report a security vulnerability in Rates Exchange, what is in scope,
  and the rules every submission must follow.
---

# Bug Bounty

We reward researchers who find and privately report security vulnerabilities in Rates Exchange. This page explains what to report, how to report it, and the rules that decide whether a report is eligible. Rewards are set case by case and are not published.

## Before you submit

1. **Check that it's new.** Read the [audit reports](audits.md) and the [risks and trust assumptions](risks-and-trust-assumptions.md). Issues already listed there, or behaviour documented as intended, are not eligible.
2. **Reproduce it against the deployed code.** Test on a local fork of Base. Never test against live contracts or real user funds.
3. **Get a frontier model to confirm it.** Before you submit, have a current frontier AI model (for example the latest model from Anthropic, OpenAI or Google) independently review your report and proof of concept against the deployed code. It must agree that the issue is valid and reachable. Include the model's name and its conclusion in your report. Reports without this confirmation will not be reviewed.

## How to report

Email [team@rates.exchange](mailto:team@rates.exchange) with the subject line "Security report". Include:

* A clear description of the issue and its impact
* The affected contract addresses or components
* A proof of concept that runs on a local fork, with the steps to reproduce it
* The frontier model confirmation described above
* A wallet address or contact we can use to follow up

We'll acknowledge your report and keep you updated while we investigate.

## Confidentiality: public disclosure disqualifies you

Everything about your report stays private until we say otherwise in writing. That includes the vulnerability, the proof of concept, your conversation with us, and the fact that you submitted a report at all.

If you disclose or mention the bug bounty program, the vulnerability or the proof of concept in any public forum, you are disqualified and will not receive a reward. Public forums include social media, Discord, Telegram groups, GitHub, blogs, podcasts and other researchers' channels. This applies before, during and after our review.

## In scope

* The Rates Exchange smart contracts deployed on Base, as listed in these docs

## Out of scope

* Issues that require compromised infrastructure, such as a compromised backend, relayer, API, frontend host or operator key
* Issues already reported in our audits or documented as known risks or intended behaviour
* Attacks that need privileged roles, governance or the guardian Safe to act maliciously
* Third-party protocols, oracles and tokens, unless the issue is in how Rates Exchange integrates them
* Frontend-only issues with no impact on funds or on-chain state
* Spam, rate limiting, gas optimisations and best-practice suggestions with no concrete exploit
* Phishing, social engineering and physical attacks

## Rules

* Don't exploit an issue beyond what is needed to prove it, and never on mainnet
* Don't access, move or put at risk funds that are not yours
* One issue per report. Duplicates are credited to the first eligible report
* We decide eligibility, severity and any reward at our discretion
