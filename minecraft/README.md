# Akash Minecraft

Run your own Minecraft: Java Edition server on Akash Network. The template uses the [itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server) image with a **Paper** server: it's fast, vanilla clients can join, and it works out of the box with sensible performance and security defaults for up to 10 players.

Everything is configured through environment variables in `deploy.yaml`. You don't need to build anything.

## What you get

- **Paper**, the latest Minecraft release, on Java 25
- **A pinned image tag** (`itzg/minecraft-server:2026.11.1-java25`). Adjust it if there is a newer image or if you want a different image
- **Aikar's JVM flags** and tuned view/simulation distance for smoother ticks
- **Whitelist on by default**: strangers can't join your server
- **Persistent storage** for the world, plugins and config, so they survive container restarts. It's always a good idea to keep an external backup as well (see [Backups](#backups))
- **Only the game port exposed**: RCON (the admin console) stays inside the container

## Quick start

You can deploy this `deploy.yaml` with [Akash Console](https://console.akash.network), [air.akash.network](https://air.akash.network) or the Akash CLI.

1. Optionally edit the `env` block (see [Configuration](#configuration)). At minimum, change `RCON_PASSWORD`.
2. Deploy and accept a bid.
3. Wait for `Done (...)! For help, type "help"` in the logs. The first start takes about 30–60 seconds while the server downloads and generates the world.
4. **Add yourself to the whitelist** (see below). Until you do, nobody can join, including you.
5. **Connect.** Open your lease's **URIs / Forwarded ports** and copy the host and port, e.g. `provider.example.com:30110`. In Minecraft, go to **Multiplayer → Add Server** and enter that address.

> **The external port is not 25565.** Akash assigns a random public port to every global port other than 80. Always use the host and port shown for your lease.

## Adding players and operators

The whitelist starts empty. To add players after deploying, open the deployment's **Shell** tab in Akash Console and run:

```sh
rcon-cli whitelist add <player-name>
rcon-cli op <player-name>          # give admin rights
rcon-cli whitelist list            # check who is on it
rcon-cli whitelist remove <player-name>
```

These changes are saved in `/data` and survive restarts.

You can also preset players in `deploy.yaml` before deploying:

```yaml
      - WHITELIST=player1,player2
      - OPS=player1
```

> Only use **real** Minecraft usernames. The server checks every name against Mojang when it starts, and it **won't start** if a name doesn't exist.

To run a fully public server, set `ENABLE_WHITELIST=FALSE`. Keep `ONLINE_MODE=TRUE` so only real Minecraft accounts can join.

## Checking that the server is up

- In the **Shell** tab, run `mc-monitor status`. It should print the version, player count and MOTD.
- From your browser, enter your `host:port` on a server status site such as [mcsrvstat.us](https://mcsrvstat.us).

## Configuration

Edit the `env` block in `deploy.yaml`. The defaults:

| Variable | Default | What it does |
|---|---|---|
| `EULA` | `TRUE` | Accepts the [Minecraft EULA](https://www.minecraft.net/en-us/eula). Required. By deploying you agree to it. |
| `TYPE` | `PAPER` | Server type. `VANILLA`, `PAPER`, `PURPUR`, `FABRIC`, `FORGE`, `NEOFORGE`, … |
| `VERSION` | `LATEST` | Minecraft version, e.g. `26.2`. See the note below. |
| `MOTD` | `My Akash Minecraft Server` | Text shown in the server list |
| `MEMORY` | `4G` | Java heap size. Keep it about 2 GB below the container memory. |
| `USE_AIKAR_FLAGS` | `true` | GC tuning flags recommended for Minecraft servers |
| `MAX_PLAYERS` | `10` | Player limit |
| `VIEW_DISTANCE` | `10` | Chunks sent to clients. Lower it to reduce load. |
| `SIMULATION_DISTANCE` | `8` | Chunks that are actively ticked. This has the biggest impact on CPU. |
| `DIFFICULTY` | `normal` | `peaceful`, `easy`, `normal`, `hard` |
| `ONLINE_MODE` | `TRUE` | Verifies accounts with Mojang. Leave this on. |
| `ENABLE_WHITELIST` | `TRUE` | Only whitelisted players can join |
| `RCON_PASSWORD` | `change-me-please` | Password for the admin console. **Change it.** |
| `TZ` | `UTC` | Time zone for the logs, e.g. `Europe/Madrid` |

Other useful options: `HARDCORE=true`, `MODE=creative`, `PVP=false`, `SEED=12345`, `LEVEL_TYPE=minecraft:flat`, `SPAWN_PROTECTION=0`. For the full list, see the [itzg documentation](https://docker-minecraft-server.readthedocs.io/en/latest/variables/).

### About `VERSION`

`VERSION=LATEST` downloads the newest Paper build each time the container starts. A redeploy onto an existing world may therefore upgrade the world, and you **can't downgrade** it afterwards. If you want the world to stay on one version, pin it, e.g. `VERSION=26.2`.

Minecraft 26.1 and newer require **Java 25**, which the image tag in this template provides. For older versions (1.21.x and earlier), switch to a `-java21` tag of the same release, e.g. `itzg/minecraft-server:2026.11.1-java21`.

## Plugins and mods

**Paper plugins** (from Modrinth or Spigot):

```yaml
      - MODRINTH_PROJECTS=luckperms,chunky
      - SPIGET_RESOURCES=9089,34315     # Spigot resource IDs
```

**Modded servers:** set `TYPE=FABRIC`, `FORGE` or `NEOFORGE`. Mod loaders often lag behind new Minecraft releases, so pin `VERSION` to one your mods support. Modrinth mods use `MODRINTH_PROJECTS` the same way as above. For whole modpacks, see [Modrinth modpacks](https://docker-minecraft-server.readthedocs.io/en/latest/types-and-platforms/mod-platforms/modrinth-modpacks/) and [CurseForge modpacks](https://docker-minecraft-server.readthedocs.io/en/latest/types-and-platforms/mod-platforms/auto-curseforge/) in the itzg docs. CurseForge needs an API key.

Modpacks usually need more resources: try `MEMORY=6G` with `memory: size: 8Gi` and 4 CPUs.

## Resources and cost

| Resource | Default | Notes |
|---|---|---|
| CPU | 3 | The main game loop uses 1 core. The rest handle chunk generation, GC and networking. |
| Memory | 6Gi | Must be about 2 GB above `MEMORY`. The JVM needs memory beyond the heap. |
| Root storage | 2Gi | The container only. Everything important lives in `/data`. |
| `/data` volume | 10Gi persistent | World, plugins, config. Increase it for big worlds or modpacks. |

To scale, change **both** `MEMORY` and `memory: size`, keeping the gap. A rough guide: 4G/6Gi for 10 players, 6G/8Gi for 20 players or light modpacks, 8G+/10Gi+ for heavy modpacks.

## Backups

The `/data` volume persists across container restarts, but **it is deleted when you close the deployment**. Back up before closing:

- From the **Shell** tab, run `rcon-cli save-all flush` to write everything to disk. Then pack the server folder, e.g. `tar czf /tmp/backup.tgz -C /data world world_nether world_the_end plugins`, and copy it off the container, for example by uploading it to your own S3 bucket or file host with `curl`.
- To restore on a new deployment, copy the world folders back into `/data` before the first start, or stop the server, replace them, and restart.

## Updating

- **Minecraft version:** with `VERSION=LATEST`, restarting the deployment picks up the newest Paper build. Back up first.
- **Image:** check the [releases](https://github.com/itzg/docker-minecraft-server/releases) and bump the tag in `deploy.yaml`, e.g. `2026.12.0-java25`. Pinned tags mean a provider never reuses a stale cached image.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `Could not resolve user from Playerdb: <name>` | A name in `WHITELIST`/`OPS` isn't a real Minecraft account. Fix or remove it. |
| `You are not whitelisted on this server!` | Run `rcon-cli whitelist add <you>` in the Shell tab. |
| Can't connect at all | Use the host and **forwarded port** from Console, not `:25565`. |
| Container restarts / killed | Out of memory: raise `memory: size` or lower `MEMORY`. |
| Lag with several players | Lower `SIMULATION_DISTANCE`/`VIEW_DISTANCE`, or raise CPU units. |
| `Unsupported class file major version` | Java mismatch. Use the `-java21` tag for 1.21.x and older, `-java25` for 26.x. |

## Links

- [itzg/docker-minecraft-server documentation](https://docker-minecraft-server.readthedocs.io/)
- [PaperMC docs](https://docs.papermc.io/)
- [Akash Network docs](https://akash.network/docs/)
