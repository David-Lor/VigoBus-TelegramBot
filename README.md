# VigoBus-TelegramBot

[![@vigobusbot](https://img.shields.io/badge/Stable%20bot-@vigobusbot-blue?logo=telegram&style=plastic)](https://telegram.me/vigobusbot)
[![@vigobustestbot](https://img.shields.io/badge/Develop%20bot-@vigobustestbot-blue?logo=telegram&style=plastic)](https://telegram.me/vigobustestbot)

Telegram Bot that serves bus stops and real-time estimated time of arrival for the buses of the city of Vigo.

_Bot de Telegram que permite consultar las paradas y autobuses que se dirigen a las mismas -junto a su tiempo restante de llegada, en tiempo real-, en la red de transporte urbano de la ciudad de Vigo._

## Project structure

```mermaid
graph TD;
TelegramBotAPI[\Telegram Bot API/]
VigoBusBot(VigoBusBot)
VigoBusAPI["VigoBusAPI\n(wrapper library)"]
OfficialDataSources[/Official DataSources\]
CouchDB[(CouchDB)]
ElasticSearch[(ElasticSearch)]

TelegramBotAPI <-- Rx Webhook updates,\nTx responses --> VigoBusBot
VigoBusAPI -- Stops,\nBuses --> VigoBusBot
OfficialDataSources -- Stops,\nBuses --> VigoBusAPI

VigoBusBot <-- Saved stops --> CouchDB
VigoBusBot <-- Stops search --> ElasticSearch
```

- VigoBusBot: the current project, the Telegram Bot API backend
- [VigoBusAPI Wrapper](https://github.com/David-Lor/VigoBusAPI): a library that provides the information regarding Stops and Buses from the official datasources (source of truth).
- [CouchDB](https://couchdb.apache.org/): main persistence database for Stops, User-Saved Stops, etc. With CouchDB it is possible to create a cluster that can work with less than 3 replicas (although is not ideal).
- ElasticSearch/[ZincSearch](https://zincsearch-docs.zinc.dev): used for text-based search of Stops. Synchronized with the Stops from CouchDB.

### Replicated bot with webhook structure

```mermaid
flowchart TD;
  Telegram[Telegram Webhook POST]
  Cloudflare["Cloudflare tunnel\n(custom domain)"]
  subgraph Replicated Telegram Bot
    cloudflared1[cloudflared 1]
    cloudflared2[cloudflared 2]
    cloudflaredN[cloudflared N]
    VigoBusBot1[VigoBusBot 1]
    VigoBusBot2[VigoBusBot 2]
    VigoBusBotN[VigoBusBot N]
  end
  subgraph Replicated Database
    CouchDB1[(CouchDB 1)]
    CouchDB2[(CouchDB 2)]
    CouchDBN[(CouchDB N)]
    
    dbReplicas([<i>All databases connect\nwith each other</i>])
  end

  Telegram --> Cloudflare
  Cloudflare --> cloudflared1 --> VigoBusBot1 <--> CouchDB1
  Cloudflare --> cloudflared2 --> VigoBusBot2 <--> CouchDB2
  Cloudflare --> cloudflaredN --> VigoBusBotN <--> CouchDBN
  
  CouchDB1 --- dbReplicas
  CouchDB2 --- dbReplicas
  CouchDBN --- dbReplicas
```

## Requirements

- Python >= 3.9
- [VigoBusAPI](https://github.com/David-Lor/Python_VigoBusAPI)
- requirements listed in [requirements.txt](requirements.txt)
- A Telegram bot created with BotFather
    - For Inline mode: enable Inline Mode and set Inline Feedback to 100% on Bot Settings

### Deployment

- Docker recommended for deployment using the [Docker Python Git App](https://github.com/David-Lor/Docker-Python-Git-App) image
- Refer to [docker-compose.yml](tools/docker) file to deploy all the required services (deploying as-is requires Docker Compose >= 1.27.4)

## Changelog

- v3 (WIP)
  - support replicated execution of the bot server
  - change database to CouchDB + ElasticSearch/ZincSearch
  - remove /feedback command
  - change settings to YAML
- 2.6.0
  - update deprecated Stop messages with a warning
  - include calculated arrival time (HH:MM) on buses
  - avoid logging warnings on 404 HTTP responses
  - allow loading settings from an arbitrary env file specified by the ENV_FILE env var
  - upgrade requirements versions
- 2.5.1
    - fix error handling for HTTP timeouts
    - return the request id on error messages (only normal messages, not inline replies)
    - support for self-hosted Telegram Bot API
- 2.5.0
    - allow searching stops by name without command
    - upgrade requirements versions
    - refactor deployment docker-compose example
- 2.4.1
    - fix wrong characters from API responses due to bad encoding (switch from `json.loads(response.text)` to `response.json()`)
    - fix/improve request error handling: log exceptions, improve logging
- 2.4.0
    - search stop by id through inline mode
    - limit stop search results to 50 (Telegram Bot API limit for inline query results)
- 2.3.0
    - add request logs persistence in MongoDB
- 2.2.0
    - search stops by name (command & inline mode)
- 2.1.0
    - send bot commands list to Telegram programmatically
    - improve logging
- 2.0.2
    - delete original message with ForceReply markup after user sends its Feedback message
- 2.0.1
    - refactor message generators
    - refactor HTTP requester functions, merging in one service
- 2.0.0
    - refactor Telegram Bot request services/helpers
- 1.2.1
    - remove dotenv-settings-handler in favor of pydantic only
- 1.2.0
    - add one-way feedback communication system (adding "admin_userid" setting)
    - fix error when renaming stop after forcereply timeout (TTL)
    - rename Telegram setting "stop_rename_request_ttl" to "force_reply_ttl"
- 1.1.1
    - fix encoding on extracted user data (saved stops) on JSON file
- 1.1.0
    - extract user data (saved stops) into JSON file
    - delete all persisted user data (saved stops)
    - change Markdown for HTML, to avoid errors when including markdown characters in text (such as underscore)
- 1.0.0
    - **(breaking change @ Mongo/Persistence API)** encode/decode saved user stop data into/from Persistence API
    - fix "task exception was never retrieved" warning on aiogram error handler
    - add support for loading bot token from a secrets file
    - add request id as part of the logging context
    - fix stop remove name
    - remove usage of external pybusent library in favor of self-defined classes
    - sort user saved stops by stop custom or real name
    - fix stop rename failing
- 0.1.6
    - add logging
- 0.1.5:
    - fix stop rename crashing
    - add error handler for uncatched global, generic exceptions
    - switch from requests_async to httpx
    - add retries on HTTP requests
    - add user request rate limit (amount per time)
- 0.1.4
    - button on Stop messages to show More/Less buses
- 0.1.3
    - support for setting custom stop names on user saved stops
- 0.1.2
    - support for Saved Stops and working command to list all of them
- 0.1.1
    - inline keyboard markup with callback support for Refreshing Stop messages
- 0.1.0
    - initial async version (basic Get Stop messages)

## Disclaimer

This project is not endorsed by, directly affiliated with, maintained by, sponsored by or in any way officially related with the company, companies and/or entities responsible for the public transport service of the city of Vigo.

_Este proyecto no cuenta con soporte de, no está afiliado con, mantenido por, patrocinado por ni en cualquier otra manera oficialmente vinculado con la compañía, compañías y/o entidades responsables del sistema de transporte público de la ciudad de Vigo._
