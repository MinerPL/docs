---
title: "Mordhau – Server Setup"
description: "How to start and join your Mordhau server on Craftserve."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>An admin (RCON) password is generated automatically on the first start.</li>
    <li>Start the server and wait until the console reports it is ready – the first start downloads the game files and can take several minutes.</li>
    <li>Search for your server in the <strong>Server Browser</strong> or add it to favourites using <code>&lt;server address&gt;</code>.</li>
  </ul>
</div>

# Mordhau – Server Setup

## Before you start

- An **admin (RCON) password** is generated automatically on the first start (16 characters) and stored in the server's `RCON_PASSWORD` environment variable. Use it for administrator access and RCON.

## Starting the server

1. Open the server panel and start the server.
2. The first start downloads the game files, so it can take several minutes (the server has up to 10 minutes to start).
3. The server is ready when the console shows `Connection to Steam servers successful`.

## Configuration

- Server name, password and rules are in `Game.ini` (`Mordhau/Saved/Config/LinuxServer`).

Stop the server before editing configuration files, then start it again to apply the changes.

## Joining the server

Search for your server in the **Server Browser** or add it to favourites using `<server address>`.

## Saving and stopping

Use the **Stop** button in the panel to shut the server down safely so the world is saved.

This game accepts console commands only through RCON – commands typed in the panel console are forwarded to the server automatically.
