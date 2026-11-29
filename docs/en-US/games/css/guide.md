---
title: "Counter-Strike: Source – Server Setup"
description: "How to start and join your Counter-Strike: Source server on Craftserve."
---

<div data-doc-summary style="display: none;">
  <ul>
    <li>Start the server and wait until the console reports it is ready – the first start downloads the game files and can take several minutes.</li>
    <li>Open the in-game console (<code>~</code>) and type <code>connect &lt;server address&gt;</code>.</li>
  </ul>
</div>

# Counter-Strike: Source – Server Setup

## Starting the server

1. Open the server panel and start the server.
2. The first start downloads the game files, so it can take several minutes (the server has up to 10 minutes to start).
3. The server is ready when the console shows `Connection to Steam servers successful`.

## Configuration

- The start map is `de_dust2`. Server settings go in `cstrike/cfg/server.cfg`.

Stop the server before editing configuration files, then start it again to apply the changes.

## Joining the server

Open the in-game console (`~`) and type `connect <server address>`.

## Saving and stopping

Use the **Stop** button in the panel to shut the server down safely so the world is saved.
