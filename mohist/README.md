# Mohist - Minecraft

Installs and runs a [Mohist](https://mohistmc.com/downloadSoftware?project=mohist) dedicated server. Mohist is the Forge + Bukkit/Spigot hybrid. The default install is **Minecraft 1.20.1** on **Java 17**.

This is not Youer and not NeoForge. Youer is the separate 1.21.1 hybrid.

## Settings

| Variable | Default | Notes |
| --- | --- | --- |
| Minecraft Version (`version`) | `1.20.1` | One of 1.20.1, 1.20.2, 1.19.4, 1.19.2, 1.18.2, 1.16.5, 1.12.2, 1.7.10. |
| Mohist Build (`build`) | `latest` | `latest`, or a numeric build id from `https://api.mohistmc.com/project/mohist/<version>/builds` (the `id` field). The short commit hash on the download page is not a build id. |
| Java Version (`javaversion`) | `17` | 1.18.2–1.20.2 use 17. 1.16.5 uses 11. 1.12.2 and 1.7.10 use 8. Change this before install when you change the Minecraft version. |
| Memory (`memory`) | `4096` | Heap size in MB (`-Xmx`). Modded servers usually need 4 GB or more. |
| EULA Agreement (`eula`) | `false` | Must be set to `true` or the server will exit. Writes `eula.txt`. |
| Port (`port`) | `25565` | Written into `server.properties` on first install only. |
| IP (`ip`) | `0.0.0.0` | Bind address, also written on first install only. |
| MOTD (`motd`) | a short default | Written into `server.properties` on first install only. |
| JVM Arguments (`jvmArgs`) | empty | Extra arguments inserted before `-jar`. |

After the first install, edit `server.properties` in the file manager (or delete it and re-install) to change IP, port, or MOTD. Changing the Minecraft version or build requires a re-install.

## How install and launch work

1. Download `https://api.mohistmc.com/project/mohist/${version}/builds/${build}/download`. Mohist redirects that URL to a jar named `mohist-<version>-<commit>-server.jar`.
2. Rename that jar to `server.jar`. Install stops if the file is missing or smaller than 1 MB, so a redirect page is not saved as the server jar.
3. Create `mods` and `plugins`.
4. Write `eula.txt`, and write `server.properties` only if it does not already exist.
5. Start with `java -Xmx${memory}M -jar server.jar nogui`. The stop command is `stop`.

On a host environment PufferPanel downloads the selected JDK (`java17`, `java11`, or `java8`). Docker uses `eclipse-temurin:${javaversion}`.

The first start downloads Forge libraries, so the machine needs outbound network access and the console stays busy for a while.

Mods go in `mods`. Plugins go in `plugins`.

## Download source

Builds are published by [MohistMC](https://mohistmc.com/downloadSoftware?project=mohist). The current download page default is 1.20.1: `https://api.mohistmc.com/project/mohist/1.20.1/builds/latest/download`.
