# MAIA Control — releases

[English](README.md) · [Français](README.fr.md)

**MAIA Control** is a self-hosted cockpit for AI coding agents (Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor, OpenCode and more): which agent is working, which one is waiting for you, what it costs, and the machines they run on. It only observes; it never answers, approves or stops an agent. Your data stays on your own server.

Website: <https://maia-control.com>

This repository publishes the **releases** of MAIA Control and its signing key. The source code is not public.

## Status

MAIA Control is in **public beta**. Versions `0.x` are pre-releases: expect changes between versions, and keep a backup of your database before upgrading.

## Verify a download

Each release has a `SHA256SUMS` file signed with the project's [minisign](https://jedisct1.github.io/minisign/) key, [maia-release.pub](maia-release.pub):

```
untrusted comment: minisign public key 1DD3BEB303859C74
RWR0nIUDs77THWq6WulxDo7WffS7JQzdaokuazsnDKwL2zF8QZ+HIeiu
```

In the folder of the downloaded files:

```bash
minisign -Vm SHA256SUMS -P RWR0nIUDs77THWq6WulxDo7WffS7JQzdaokuazsnDKwL2zF8QZ+HIeiu
sha256sum -c SHA256SUMS --ignore-missing
```

The first command proves that `SHA256SUMS` comes from the project; the second checks each file against it. On Windows, compare `Get-FileHash <file>` with the line of `SHA256SUMS`. The files are not code-signed for Windows or macOS, which may warn when you open them.

## Feedback

Questions and bug reports: `support@maia-control.com`, or the [Discussions](https://github.com/nwkyom/maia-control-releases/discussions) of this repository.
