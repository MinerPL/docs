---
title: "ARK: Survival Evolved – Server Setup"
description: "How to start and join your ARK: Survival Evolved server on Craftserve."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>An admin (RCON) password is generated automatically on the first start.</li>
    <li>Start the server and wait until the console reports it is ready – the first start downloads the game files and can take several minutes.</li>
    <li>Open <strong>Join ARK</strong>, switch to <strong>Unofficial</strong> and search for your server, or add <code>&lt;server address&gt;</code> to your Steam favourites.</li>
  </ul>
</div>

# ARK: Survival Evolved – Server Setup

## Before you start

- An **admin (RCON) password** is generated automatically on the first start (16 characters) and stored in the server's `RCON_PASSWORD` environment variable. Use it for administrator access and RCON.

## Starting the server

1. Open the server panel and start the server.
2. The first start downloads the game files, so it can take several minutes (the server has up to 10 minutes to start).
3. The server is ready when the console shows `Connection to Steam servers successful`.

## Configuration

- Gameplay settings are in `GameUserSettings.ini` and `Game.ini` (use the **Files** tab).

Stop the server before editing configuration files, then start it again to apply the changes.

## Joining the server

Open **Join ARK**, switch to **Unofficial** and search for your server, or add `<server address>` to your Steam favourites.

## Saving and stopping

Run `saveworld` in the panel console to save the world manually. Use the **Stop** button to shut the server down safely.

This game accepts console commands only through RCON – commands typed in the panel console are forwarded to the server automatically.
