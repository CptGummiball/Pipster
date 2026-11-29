# Security Policy

## Supported versions

Security fixes go into the next Pipster release for the Minecraft versions listed under
[Version status](README.md#version-status). Older Pipster versions are not patched; please update to the current
release.

## What counts as a security problem

Anything that lets a player or a client do more than the server allows, for example:

* moving, duplicating or deleting items, fluids, gas or energy they should not have access to,
* getting around claim protection, team sharing, build permissions or tesseract channel access,
* changing ports or channels through network packets without the server's checks,
* crashing or freezing a server with packets or with a setup a normal player can build.

Ordinary bugs (something does not move, a mod does not connect, a crash in singleplayer) belong in the
[issue tracker](https://github.com/CptGummiball/Pipster/issues/new/choose).

## Reporting a vulnerability

**Please do not open a public issue.** Use **"Report a vulnerability"** on the
[Security tab](https://github.com/CptGummiball/Pipster/security) of this repository. Only you and the maintainer
can see the report.

Please include:

* the Pipster jar name (it contains the Pipster and Minecraft version) and the loader version,
* what an attacker can do and what they need for it (normal player, operator, modified client),
* steps or a small setup to reproduce it,
* `logs/latest.log` of the server, if it helps.

You get an answer in the report. When a fix is released, the advisory is published with credit to you, unless you
prefer to stay anonymous.
