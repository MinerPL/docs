---
title: "Factorio – Server Setup"
description: "How to start and join your Factorio server on Craftserve."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Start the server and wait until the console reports it is ready – the first start downloads the game files and can take several minutes.</li>
    <li>Choose <strong>Multiplayer</strong> → <strong>Connect to address</strong> and enter <code>&lt;server address&gt;</code>.</li>
  </ul>
</div>

# Factorio – Server Setup

## Starting the server

1. Open the server panel and start the server.
2. The first start downloads the game files, so it can take several minutes (the server has up to 10 minutes to start).
3. The server is ready when the console shows `Hosting game at`.

## Configuration

- If no save exists, the server creates a new one on the first start using `data/map-gen-settings.json` and `data/map-settings.json`.

Stop the server before editing configuration files, then start it again to apply the changes.

## Joining the server

Choose **Multiplayer** → **Connect to address** and enter `<server address>`.

## Saving and stopping

Run `/save` in the panel console to save the world manually. Use the **Stop** button to shut the server down safely.
