---
title: "Conan Exiles – Server Setup"
description: "How to start and join your Conan Exiles server on Craftserve."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>An admin (RCON) password is generated automatically on the first start.</li>
    <li>Start the server and wait until the console reports it is ready – the first start downloads the game files and can take several minutes.</li>
    <li>Open <strong>Online</strong> → <strong>Server Browser</strong> and search for your server, or use <strong>Direct Connect</strong> with <code>&lt;server address&gt;</code>.</li>
  </ul>
</div>

# Conan Exiles – Server Setup

## Before you start

- An **admin (RCON) password** is generated automatically on the first start (16 characters) and stored in the server's `RCON_PASSWORD` environment variable. Use it for administrator access and RCON.
- The generated password is also the server **admin password** – in-game open the settings menu, choose **Make me Admin** and enter it.

## Starting the server

1. Open the server panel and start the server.
2. The first start downloads the game files, so it can take several minutes (the server has up to 10 minutes to start).
   This game runs through a Windows compatibility layer (Wine/Proton), so the start may be slower than for native Linux servers.
3. The server is ready when the console shows `Connection to Steam servers successful`.

## Configuration

- Server settings (name, password, rules) are in `ServerSettings.ini`.

Stop the server before editing configuration files, then start it again to apply the changes.

## Joining the server

Open **Online** → **Server Browser** and search for your server, or use **Direct Connect** with `<server address>`.

## Saving and stopping

Use the **Stop** button in the panel to shut the server down safely so the world is saved.

This game accepts console commands only through RCON – commands typed in the panel console are forwarded to the server automatically.
