# MAIA Control — versions publiées

[English](README.md) · [Français](README.fr.md)

**MAIA Control** est un cockpit auto-hébergé pour les agents de programmation par IA (Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor, OpenCode et d’autres) : quel agent travaille, lequel vous attend, ce qu’il coûte, et les machines sur lesquelles ils tournent. Il observe seulement : il ne répond jamais à un agent, ne l’approuve pas et ne l’arrête pas. Vos données restent sur votre propre serveur.

Site : <https://maia-control.com/fr/>

Ce dépôt publie les **versions** de MAIA Control et sa clé de signature. Le code source n’est pas public.

## État

MAIA Control est en **bêta publique**. Les versions `0.x` sont des pré-versions : attendez-vous à des changements d’une version à l’autre, et sauvegardez votre base de données avant toute mise à jour.

## Vérifier un téléchargement

Chaque version contient un fichier `SHA256SUMS` signé avec la clé [minisign](https://jedisct1.github.io/minisign/) du projet, [maia-release.pub](maia-release.pub) :

```
untrusted comment: minisign public key 1DD3BEB303859C74
RWR0nIUDs77THWq6WulxDo7WffS7JQzdaokuazsnDKwL2zF8QZ+HIeiu
```

Dans le dossier des fichiers téléchargés :

```bash
minisign -Vm SHA256SUMS -P RWR0nIUDs77THWq6WulxDo7WffS7JQzdaokuazsnDKwL2zF8QZ+HIeiu
sha256sum -c SHA256SUMS --ignore-missing
```

La première commande prouve que `SHA256SUMS` vient du projet ; la seconde vérifie chaque fichier. Sous Windows, comparez `Get-FileHash <fichier>` avec la ligne de `SHA256SUMS`. Les fichiers ne sont pas signés pour Windows ni macOS, qui peuvent afficher un avertissement à l’ouverture.

## Retours

Questions et signalements de bugs : `support@maia-control.com`, ou les [Discussions](https://github.com/nwkyom/maia-control-releases/discussions) de ce dépôt.
