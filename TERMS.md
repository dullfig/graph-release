# graph: terms of use

*Draft, last changed 2026-12-31. These terms have not yet been reviewed by a lawyer. They say plainly what
graph's author intends; if a lawyer's review changes them, the new version will be posted here.*

By installing or using graph you agree to these terms. If you don't agree, don't install or use it.

## 1. Free to use while in testing

graph is beta software. While it is in testing you may install it and use it free of charge, for personal or
work projects, on computers you use. This permission can change for future versions; if it does, the change
will be posted here before it applies to you.

## 2. All rights reserved

graph is not open source. Its author keeps all rights in graph, its installers and its documentation, except
for the third-party components listed in [NOTICES.md](NOTICES.md) and `THIRD-PARTY-NOTICES.txt`, which stay
under their own licences.

You may not:

- redistribute the installers or the installed program (link to this repository instead);
- sell, rent or resell graph, or offer it as a hosted service;
- remove or change its notices, including `NOTICES.md`, `THIRD-PARTY-NOTICES.txt`, `runtime\LICENSE.txt`,
  `claude\LICENSE.md`, and the `NOTICES\` folder.

Nothing your agents produce belongs to graph's author. Code, documents and other work your agents make in your
folders are yours, to the extent anyone's.

## 3. No warranty; use at your own risk

graph is provided **"as is"**, without any warranty of any kind, express or implied, including fitness for a
particular purpose, merchantability and non-infringement. It may have bugs, may lose data and may stop
working.

To the fullest extent the law allows, graph's author is not liable for any damage or loss arising from using
graph or being unable to use it, including lost data, lost work, damaged files, service charges or costs run up
by your agents.

## 4. Your agents act on your computer, under your control

graph runs AI agents that read and change files and run commands on your computer, in the folders you give
them, with the permissions you set. You choose what they may do, what you approve and what you merge.

**You are responsible for what your agents do**: for the commands and edits you allow, for the code you
accept, for what you send to online services through them, and for checking their work before you rely on it.
Keep backups. Don't give agents access to anything you can't afford to lose or expose.

## 5. Your AI providers, subscriptions, API keys, and local models

graph lets you mix and match models across your own subscriptions, direct cloud APIs, and local models:

- **You use your own credentials.** graph does not resell, share, pool or proxy third-party AI usage through
  any server of its own. Subscription sign-ins (such as Claude Code or Google Antigravity) use each provider's
  own sign-in flow. Any cloud API keys you enter (OpenRouter, Anthropic, Google Gemini, OpenAI, or custom
  OpenAI-compatible endpoints) are stored locally on your machine in `data\provider-keys.json` (excluded from
  backups and agent reads) and sent only to the provider you configure. Usage is billed to, and limited by,
  your own accounts.
- **Follow each provider's terms.** When you connect an AI provider or subscription, you must follow that
  provider's terms and usage policies (including Anthropic's
  [Consumer Terms](https://www.anthropic.com/legal/consumer-terms),
  [Commercial Terms](https://www.anthropic.com/legal/commercial-terms), and
  [Usage Policy](https://www.anthropic.com/legal/aup), as well as the applicable terms of Google, OpenRouter,
  OpenAI, or any other provider you configure).
- **Bundled Anthropic SDK:** graph ships Anthropic's Claude Agent SDK unmodified (see [NOTICES.md](NOTICES.md)),
  which is subject to Anthropic's own [legal agreements](https://code.claude.com/docs/en/legal-and-compliance).
- **Local models:** Optional local `.gguf` model weights you download and run via the bundled local engine
  (MultiSlice / Cortex / Ternary-rs) remain subject to each model's own licence.

graph is an independent project. It is not made, endorsed or supported by Anthropic, Google, OpenAI,
OpenRouter, or Microsoft. Questions about graph go to graph's
[issues](https://github.com/dullfig/graph-release/issues), not to those providers.

## 6. Other services

graph can use other tools and services you set up, such as git, GitHub, the GitHub CLI (`gh`), and companion
tools like `sign-o-matic`. Their own terms apply to your use of them.

## 7. Your data

graph keeps its data on your computer (in `%LOCALAPPDATA%\graph`, `%LOCALAPPDATA%\graph-work`,
`%LOCALAPPDATA%\graph-pins`, and your configured backup folder). graph's author receives none of it: graph has
no account system, no remote server of its own, and no telemetry. What you put in an issue report is public;
check it before you post.

## 8. Changes and ending

These terms can change. The current version is the one in this repository, and the date at the top says when
it last changed. You can stop using graph at any time by uninstalling it. If you break these terms, your
permission to use graph ends.
