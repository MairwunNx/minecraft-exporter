# minecraft-exporter

![minecraft-exporter: your Minecraft server in Prometheus](media/hero.webp)

[![Release](https://img.shields.io/github/v/release/MairwunNx/minecraft-exporter?label=release)](https://github.com/MairwunNx/minecraft-exporter/releases/latest) [![Build](https://img.shields.io/github/actions/workflow/status/MairwunNx/minecraft-exporter/ci.yml?branch=master&label=build)](https://github.com/MairwunNx/minecraft-exporter/actions/workflows/ci.yml)

**minecraft-exporter** serves a Minecraft server’s metrics to Prometheus. It runs on Paper, Fabric, or NeoForge and reads [WorldAPI](https://github.com/MairwunNx/minecraft-worldapi), so the server needs that one plugin or mod and nothing else. Pair it with the [Grafana dashboard](https://github.com/MairwunNx/minecraft-grafana) to see the whole server on one page.

[Русская версия](README.RU.md)

![The Minecraft dashboard in Grafana: server, performance, and host](https://raw.githubusercontent.com/MairwunNx/minecraft-grafana/master/media/overview.png)

![Players on the dashboard: who’s online and every player’s statistics](https://raw.githubusercontent.com/MairwunNx/minecraft-grafana/master/media/players.png)

## What it exports

- **Performance:** TPS over one, five, and fifteen minutes, tick times by percentile, CPU, the Java heap, garbage collection, and threads.
- **Worlds:** loaded chunks, entities by type, block entities, time of day, day count, and weather.
- **Players:** who is online, with ping, health, and level, when each player joined and was last seen, and lifetime statistics such as play time, deaths, kills, blocks mined, distance, and diamonds.
- **Activity:** joins, deaths by cause and killer, advancements by frame, first-time players, and events that other plugins share through WorldAPI.
- **With a token:** the host’s load, memory, and disk, console warnings and errors, plugins and their versions, what crowds each world, where each player stands, and chat messages per player.
- **Singleplayer:** run the exporter beside your game. A Compose file starts Prometheus and Grafana for your world.
- **Many servers:** one exporter reads several servers, the way the blackbox exporter does.

The exporter runs next to Prometheus, not inside the game. Each scrape makes a few HTTP requests to WorldAPI.

## Get started

You need [WorldAPI](https://github.com/MairwunNx/minecraft-worldapi) 3.0 or newer on Paper 26.3, or 4.2.0 or newer on Fabric or NeoForge. For a world you play alone, read [Singleplayer](https://github.com/MairwunNx/minecraft-exporter/wiki/Singleplayer).

1. Run the exporter with your WorldAPI’s address:

   ```sh
   docker run -d -p 10059:10059 -e WORLDAPI_URL=http://your-server:8110/api/v1 ghcr.io/mairwunnx/minecraft-exporter
   ```

2. Point Prometheus at `your-exporter:10059`, and import dashboard [25941](https://grafana.com/grafana/dashboards/25941) into Grafana.
3. Read [Installation](https://github.com/MairwunNx/minecraft-exporter/wiki/Installation) for Compose, a binary, or the whole stack with Prometheus and Grafana ready.

## Documentation

The [wiki](https://github.com/MairwunNx/minecraft-exporter/wiki) is the manual.

For server owners:

- [Installation](https://github.com/MairwunNx/minecraft-exporter/wiki/Installation)
- [Configuration](https://github.com/MairwunNx/minecraft-exporter/wiki/Configuration)
- [WorldAPI token](https://github.com/MairwunNx/minecraft-exporter/wiki/WorldAPI-token)
- [Prometheus](https://github.com/MairwunNx/minecraft-exporter/wiki/Prometheus)
- [Grafana](https://github.com/MairwunNx/minecraft-exporter/wiki/Grafana)
- [Metrics](https://github.com/MairwunNx/minecraft-exporter/wiki/Metrics)
- [Troubleshooting](https://github.com/MairwunNx/minecraft-exporter/wiki/Troubleshooting)

For developers:

- [Building from source](https://github.com/MairwunNx/minecraft-exporter/wiki/Building-from-source)
- [Architecture](https://github.com/MairwunNx/minecraft-exporter/wiki/Architecture)
- [Development](https://github.com/MairwunNx/minecraft-exporter/wiki/Development)
- [Releasing](https://github.com/MairwunNx/minecraft-exporter/wiki/Releasing)

## Related projects

- **[Moonlands](https://minecraft.mairwunnx.com)** – the hard-survival server where all of these run.
- **[WorldAPI](https://github.com/MairwunNx/minecraft-worldapi)** – REST and WebSocket API to the world, players, and stats of a Paper, Fabric, or NeoForge server.
- **[Minecraft MCP](https://github.com/MairwunNx/minecraft-mcp)** – lets an AI client read and run a server through WorldAPI.
- **[Allay](https://github.com/allay-ai/minecraft)** – an AI helper in the game: ask with `/ask`, right in the chat.
- **[Allay Server](https://github.com/allay-ai/server)** – the backend behind Allay.
- **[Mo’Joins](https://github.com/MairwunNx/mojoins)** – join and quit messages in each player’s language.
- **[Mo’Afks](https://github.com/MairwunNx/moafks)** – a safe AFK mode that doesn’t block the night.
- **[Mo’Bosses](https://github.com/MairwunNx/mobosses)** – monsters that spawn as bosses with classes, abilities, and loot.
- **[minecraft-grafana](https://github.com/MairwunNx/minecraft-grafana)** – the Grafana dashboard for WorldAPI.

## Disclosures

- AI agents wrote much of the code.
- The exporter reads WorldAPI and serves metrics to your Prometheus. Nothing else leaves.
- The exporter has no generative AI features, telemetry, paid features, or ads.

> Made by Pavel Erokhin (Павел Ерохин), aka mairwunnx.
