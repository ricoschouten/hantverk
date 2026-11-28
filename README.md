# hantverk

A Fabric modpack for Minecraft 26.3, managed with [packwiz](https://github.com/packwiz/packwiz).
Every mod is pinned by URL and hash, so a given commit always produces the same pack.

## Mods

Performance first. Every mod is pinned in `mods/`.

| Mod | Side | Purpose |
|---|---|---|
| Sodium | client | Rendering engine rewrite |
| ImmediatelyFast | client | Faster immediate-mode rendering (HUD, text, entities) |
| Entity Culling | client | Skips rendering hidden entities and block entities |
| More Culling | client | Extra block and face culling |
| Dynamic FPS | client | Lowers FPS when the game is unfocused or idle |
| Distant Horizons | both | Far render distance via LODs; the server can pre-generate and send LODs to players |
| Lithium | both | Game logic, AI, and tick optimizations |
| C2ME | both | Parallel chunk generation, loading, and saving |
| ScalableLux | both | Fast, multithreaded lighting engine |
| FerriteCore | both | Reduces memory usage |
| Krypton | both | Network stack optimizations |
| Geyser | server | Lets Bedrock Edition clients join (UDP port 19132) |
| Floodgate | server | Bedrock players join with their Xbox account, no Java account needed |
| WorldEdit | both | In-game map editor (`//wand`, `//set`, `//copy`…); ops only; Bedrock-safe (no custom items) |
| spark | both | Profiler: `/spark profiler` to find lag |
| Fabric API, Cloth Config | both | Libraries |

Bedrock players connect to the server's address on **UDP port 19132**. Open or forward that port next to TCP 25565.
Geyser's config is managed in `config/Geyser-Fabric/config.yml` (`auth-type: floodgate`).
Floodgate's `key.pem` is generated per server in `server-data/`. Never commit it.

Not yet included: ModernFix (no 26.3 release yet).

## Install (players)

In Prism Launcher choose **Add Instance → Import** and paste:

```
https://github.com/ricoschouten/hantverk/releases/latest/download/hantverk.mrpack
```

## Setup

Tools come from the Nix flake, with versions pinned in `flake.lock`:

```sh
nix develop           # shell with packwiz on PATH
nix flake update      # deliberately bump the toolchain
```

## Common tasks

```sh
packwiz modrinth add <slug>     # add a mod from Modrinth
packwiz curseforge add <slug>   # add a mod from CurseForge
packwiz remove <name>
packwiz update --all            # upgrade mods (review the diff before committing)
packwiz refresh                 # rebuild index.toml after editing files in config/
packwiz modrinth export         # build a .mrpack for Prism Launcher / Modrinth App
```

Mod configs go in `config/`. Run `packwiz refresh` afterwards so they get indexed.

## Testing

Client: export the pack and import the `.mrpack` into Prism Launcher.

```sh
nix develop -c packwiz modrinth export
```

Server: run a local Fabric server built with [nix-minecraft](https://github.com/Infinidoge/nix-minecraft):

```sh
nix run .#server                    # defaults to -Xms4G -Xmx4G
nix run .#server -- -Xmx8G          # custom JVM args
```

It reads the Minecraft and Fabric versions from `pack.toml` and syncs the working-tree pack into
`server-data/` with packwiz-installer (server-side mods only). Then it starts the server on port 25565.
Running it accepts the Minecraft EULA (https://aka.ms/MinecraftEULA) by writing `eula.txt`.
Set `HANTVERK_SERVER_DIR` to use a different data directory.

Server-only files live in `server/` (e.g. `whitelist.json`, `ops.json`, `server.properties`).
They're copied over `server-data/` on every start, so the repo is the source of truth. Changes made in-game,
such as `/whitelist add`, are overwritten on the next start unless you copy them back into `server/` and commit.
This folder is public, so anything in it (player names and UUIDs) is visible to anyone.

## Releases

Push a tag like `v0.1.0`. CI checks the index, builds the `.mrpack` and attaches it to a GitHub release.
Bump `version` in `pack.toml` first.

## Installing from the hosted pack

Players and servers can stay in sync using [packwiz-installer](https://packwiz.infra.link/tutorials/installing/packwiz-installer/) pointed at:

```
https://raw.githubusercontent.com/ricoschouten/hantverk/main/pack.toml
```
