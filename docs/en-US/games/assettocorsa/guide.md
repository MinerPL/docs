---
title: "Assetto Corsa – Server Setup"
description: "How to start and join your Assetto Corsa server on Craftserve."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Start the server and wait until the console reports it is ready – the first start downloads the game files and can take several minutes.</li>
    <li>Use Content Manager or the in-game <strong>Online</strong> list and search for your server, or add <code>&lt;server address&gt;</code>.</li>
  </ul>
</div>

# Assetto Corsa – Server Setup

## Starting the server

1. Open the server panel and start the server.
2. The first start downloads the game files, so it can take several minutes (the server has up to 10 minutes to start).
   This game runs through a Windows compatibility layer (Wine/Proton), so the start may be slower than for native Linux servers.
3. The server is ready when the console shows `Connection to Steam servers successful`.

## Configuration

- Server settings are in `cfg/server_cfg.ini` and the cars/slots in `cfg/entry_list.ini`.

Stop the server before editing configuration files, then start it again to apply the changes.

## Joining the server

Use Content Manager or the in-game **Online** list and search for your server, or add `<server address>`.

## Saving and stopping

Use the **Stop** button in the panel to shut the server down safely so the world is saved.
