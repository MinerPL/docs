---
title: "Palworld – Server Setup"
description: "How to start and join your Palworld server on Craftserve."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>An admin (RCON) password is generated automatically on the first start.</li>
    <li>Start the server and wait until the console reports it is ready – the first start downloads the game files and can take several minutes.</li>
    <li>Choose <strong>Join Multiplayer Game</strong> and enter <code>&lt;server address&gt;</code>.</li>
  </ul>
</div>

# Palworld – Server Setup

## Before you start

- An **admin (RCON) password** is generated automatically on the first start (16 characters) and stored in the server's `RCON_PASSWORD` environment variable. Use it for administrator access and RCON.
- The generated password is the server **admin password** (`AdminPassword`). In-game, type `/AdminPassword <password>` in chat to become an admin.

## Starting the server

1. Open the server panel and start the server.
2. The first start downloads the game files, so it can take several minutes (the server has up to 10 minutes to start).
3. The server is ready when the console shows `Connection to Steam servers successful`.

## Configuration

- Server settings (name, join password `ServerPassword`, rates, player limit) are in `PalWorldSettings.ini` (`Pal/Saved/Config/LinuxServer`).

Stop the server before editing configuration files, then start it again to apply the changes.

## Joining the server

Choose **Join Multiplayer Game** and enter `<server address>`.

## Saving and stopping

Run `Save` in the panel console to save the world manually. Use the **Stop** button to shut the server down safely.

This game accepts console commands only through RCON – commands typed in the panel console are forwarded to the server automatically.
