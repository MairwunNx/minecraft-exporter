# minecraft-exporter

![minecraft-exporter: ваш сервер Minecraft в Prometheus](media/hero.webp)

[![Release](https://img.shields.io/github/v/release/MairwunNx/minecraft-exporter?label=release)](https://github.com/MairwunNx/minecraft-exporter/releases/latest) [![Build](https://img.shields.io/github/actions/workflow/status/MairwunNx/minecraft-exporter/ci.yml?branch=master&label=build)](https://github.com/MairwunNx/minecraft-exporter/actions/workflows/ci.yml)

**minecraft-exporter** отдаёт метрики сервера Minecraft в Prometheus. Он работает на Paper, Fabric или NeoForge и читает [WorldAPI](https://github.com/MairwunNx/minecraft-worldapi), поэтому серверу нужен только этот плагин или мод. Добавьте [дашборд для Grafana](https://github.com/MairwunNx/minecraft-grafana), и весь сервер будет на одной странице.

[English version](README.md)

![Дашборд Minecraft в Grafana: сервер, производительность и машина](https://raw.githubusercontent.com/MairwunNx/minecraft-grafana/master/media/overview.png)

![Игроки на дашборде: кто онлайн и статистика каждого](https://raw.githubusercontent.com/MairwunNx/minecraft-grafana/master/media/players.png)

## Что экспортируется

- **Производительность:** TPS за одну, пять и пятнадцать минут, время тика по перцентилям, ЦП, куча Java, сборка мусора и потоки.
- **Миры:** загруженные чанки, сущности по типам, блочные сущности, время суток, номер дня и погода.
- **Игроки:** кто онлайн, с пингом, здоровьем и уровнем, когда каждый игрок зашёл впервые и когда был в последний раз, а также статистика за всё время: время в игре, смерти, убийства, добытые блоки, пройденный путь и алмазы.
- **Активность:** входы, смерти по причинам и убийцам, достижения по рамкам, новые игроки и события, которыми другие плагины делятся через WorldAPI.
- **С токеном:** нагрузка, память и диск машины, предупреждения и ошибки консоли, плагины и их версии, что скопилось в каждом мире, где стоит каждый игрок и сколько сообщений написал каждый в чат.
- **Одиночная игра:** запустите экспортер рядом с игрой. Готовый Compose-файл поднимет Prometheus и Grafana для вашего мира.
- **Много серверов:** один экспортер опрашивает несколько серверов, как blackbox exporter.

Экспортер работает рядом с Prometheus, а не внутри игры. На каждый опрос он делает несколько HTTP-запросов к WorldAPI.

## Начало работы

Нужен [WorldAPI](https://github.com/MairwunNx/minecraft-worldapi) 3.0 или новее на Paper 26.3, либо 4.2.0 или новее на Fabric или NeoForge. Для мира, в который вы играете один, читайте [Singleplayer](https://github.com/MairwunNx/minecraft-exporter/wiki/Singleplayer).

1. Запустите экспортер с адресом вашего WorldAPI:

   ```sh
   docker run -d -p 10059:10059 -e WORLDAPI_URL=http://your-server:8110/api/v1 ghcr.io/mairwunnx/minecraft-exporter
   ```

2. Направьте Prometheus на `your-exporter:10059` и импортируйте в Grafana дашборд [25941](https://grafana.com/grafana/dashboards/25941).
3. На странице [Installation](https://github.com/MairwunNx/minecraft-exporter/wiki/Installation) — Compose, бинарный файл и готовый стек с Prometheus и Grafana.

## Документация

[Вики](https://github.com/MairwunNx/minecraft-exporter/wiki) — это руководство. Оно на английском.

Для владельцев серверов:

- [Installation](https://github.com/MairwunNx/minecraft-exporter/wiki/Installation)
- [Configuration](https://github.com/MairwunNx/minecraft-exporter/wiki/Configuration)
- [WorldAPI token](https://github.com/MairwunNx/minecraft-exporter/wiki/WorldAPI-token)
- [Prometheus](https://github.com/MairwunNx/minecraft-exporter/wiki/Prometheus)
- [Grafana](https://github.com/MairwunNx/minecraft-exporter/wiki/Grafana)
- [Metrics](https://github.com/MairwunNx/minecraft-exporter/wiki/Metrics)
- [Troubleshooting](https://github.com/MairwunNx/minecraft-exporter/wiki/Troubleshooting)

Для разработчиков:

- [Building from source](https://github.com/MairwunNx/minecraft-exporter/wiki/Building-from-source)
- [Architecture](https://github.com/MairwunNx/minecraft-exporter/wiki/Architecture)
- [Development](https://github.com/MairwunNx/minecraft-exporter/wiki/Development)
- [Releasing](https://github.com/MairwunNx/minecraft-exporter/wiki/Releasing)

## Связанные проекты

- **[Moonlands](https://minecraft.mairwunnx.com)** — сервер выживания, на котором всё это работает.
- **[WorldAPI](https://github.com/MairwunNx/minecraft-worldapi)** — REST- и WebSocket-API к миру, игрокам и статистике сервера на Paper, Fabric или NeoForge.
- **[Minecraft MCP](https://github.com/MairwunNx/minecraft-mcp)** — позволяет ИИ-клиенту читать сервер и управлять им через WorldAPI.
- **[Allay](https://github.com/allay-ai/minecraft)** — ИИ-помощник в игре: спрашивайте командой `/ask` прямо в чате.
- **[Allay Server](https://github.com/allay-ai/server)** — бэкенд Allay.
- **[Mo’Joins](https://github.com/MairwunNx/mojoins)** — сообщения о входе и выходе на языке каждого игрока.
- **[Mo’Afks](https://github.com/MairwunNx/moafks)** — безопасный режим AFK, который не мешает пропустить ночь.
- **[Mo’Bosses](https://github.com/MairwunNx/mobosses)** — монстры, которые появляются боссами с классами, способностями и добычей.
- **[minecraft-grafana](https://github.com/MairwunNx/minecraft-grafana)** — дашборд Grafana для WorldAPI.

## Раскрытие

- Большую часть кода написали ИИ-агенты.
- Экспортер читает WorldAPI и отдаёт метрики вашему Prometheus. Больше ничего не уходит.
- В экспортере нет генеративного ИИ, телеметрии, платных функций и рекламы.

> Сделал Павел Ерохин (Pavel Erokhin), он же mairwunnx.
