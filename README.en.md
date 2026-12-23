# TacticalMarkers

**Team-based tactical pings for Minecraft, without client-side mods.**

TacticalMarkers brings shooter-style world markers to a Minecraft server. Point at a block or entity, share its location with your team, and see the distance to the target — even behind obstacles on Java Edition. Inspired by the convenience of ping-wheel systems; uses its own original icons and server-side implementation.

[Русская документация](README.md) · [Download v0.2.3](https://github.com/DanexaPlay/TacticalMarkers/releases/latest) · [Resource pack](https://raw.githubusercontent.com/DanexaPlay/TacticalMarkers/main/TacticalMarkers-ResourcePack-0.2.2.zip) · [Report an issue](https://github.com/DanexaPlay/TacticalMarkers/issues)

![Version](https://img.shields.io/badge/version-0.2.3-2ea44f) ![Server API](https://img.shields.io/badge/Paper%20%2F%20Spigot_API-1.21-blue) ![Java](https://img.shields.io/badge/Java-21%2B-orange) ![Client mods](https://img.shields.io/badge/client_mods-not_required-brightgreen)

> **Current release: 0.2.3.** One universal JAR targeting Paper, Purpur and Spigot from Minecraft 1.21. Java Edition is the primary target; Bedrock support through Geyser is experimental. In-game menus and messages are currently in Russian; command syntax is language-independent.

### What's new in 0.2.3

- Spigot compatibility without extra libraries or client mods.
- Paper/Purpur: original icons for players who loaded the pack, vanilla symbols for players who decline or cannot load it.
- `resource-pack.enabled` disables pack requests and switches existing and new labels to vanilla symbols without a restart.
- Spigot and Bedrock use vanilla symbols. Spigot never requests this pack.
- Config schema 3 migrates to schema 4 with a backup and preserves existing settings.


## Features

- Place markers by looking at a block or entity; place markers at explicit coordinates or at your own position.
- Contextual icons: ◆ point, ! danger (hostile monsters), ■ resources (e.g. ores, chests and dropped items), ● here.
- Java markers visible through walls, with distance, optional author/channel name, smooth fade and distance-dependent size.
- Precise block-face anchoring nearby; directional projection for distant targets.
- Optional moving-entity tracking, configurable lifetime, sound and anti-spam limits.
- Private invite-only channels, a personal channel, an optional global channel and automatic Minecraft scoreboard team channels.
- Player channel GUI and an admin GUI for changing settings live.
- Optional original resource pack; vanilla symbols work without it.
- Optional Geyser/Floodgate detection, Bedrock marker tool and Action Bar guidance. No required ProtocolLib, PacketEvents or other plugin dependencies.

## Compatibility

| Server software / environment | Versions | Status |
| --- | --- | --- |
| Paper | 1.21, build 130 | 0.2.3 candidate startup and core protocol tests passed |
| Paper | 1.21.8, build 60 | 0.2.3 candidate core and resource-pack toggle tests passed |
| Purpur | 1.21, build 2284 | 0.2.3 candidate core and resource-pack toggle tests passed |
| Paper | 26.3, build 277 | v0.2.1 gameplay verified; v0.2.3 not tested on this build |
| Paper | Other 1.21.x / 26.x | Targeted from 1.21; other individual versions not verified; test first |
| Other Purpur versions, Pufferfish, Leaves and other Paper API-compatible forks | 1.21+ | Expected compatible where Paper API is retained; not individually tested |
| Spigot | 1.21.1, build 4344 | 0.2.3 candidate core and pack-toggle tests passed; vanilla symbols |
| Spigot / CraftBukkit | Other versions from 1.21 | Targets API 1.21; individual builds not tested |
| Folia | Any | Not supported: uses the standard Bukkit scheduler |
| Vanilla, Fabric, Forge, NeoForge | Any | Not supported as a standalone server plugin |
| Velocity / BungeeCord | Any | Install on the supported backend server, not the proxy |
| Geyser-Spigot / Floodgate | Compatible with the chosen server | Optional; real Bedrock clients and bridges not separately verified in 0.2.3 |
| Geyser on a proxy / standalone | Compatible with the chosen server | Manual Bedrock mode available if detection fails; not tested |

- **Runtime:** Java 21 or newer, subject to your server version's own Java requirements. The JAR targets Java 21 bytecode, declares API 1.21, builds against Paper API 1.21 and separately checks the shared code against Spigot API 1.21.
- **Java Edition clients:** no mod loader or client mod needed. Join with a client version supported by your server. ViaVersion/ViaBackwards may assist protocol compatibility, but individual translated client combinations have not been tested.
- **Bedrock Edition:** requires a working Geyser setup on your server/network. No separate Bedrock addon is needed for the built-in fallback. Java-style through-wall visuals are not guaranteed.
- Server API compatibility is different from game-client and resource-pack compatibility. A successful startup does not guarantee every rendering feature works on every client.

## Download and install

| File | Purpose |
| --- | --- |
| [TacticalMarkers-0.2.3.jar](https://raw.githubusercontent.com/DanexaPlay/TacticalMarkers/main/TacticalMarkers-0.2.3.jar) | Current server plugin |
| [TacticalMarkers-ResourcePack-0.2.2.zip](https://raw.githubusercontent.com/DanexaPlay/TacticalMarkers/main/TacticalMarkers-ResourcePack-0.2.2.zip) | Optional Java icons; metadata updated for 1.21+ |
| [config-example-0.2.3.yml](config-example-0.2.3.yml) | Documented sample configuration |

1. Stop your server.
2. Place the JAR in the server's `plugins/` directory. When upgrading, remove the old plugin JAR from that directory (keep a backup). Do not install multiple versions at once.
3. Start the server and check the console for `TacticalMarkers enabled`.
4. Join, look at a block and press **Shift + F** (sneak + swap hands) or run `/mark`. Open the channel menu with `/marks`.
5. Configure the plugin with `/marks admin` as an operator, or edit the generated `plugins/TacticalMarkers/config.yml` and run `/marks reload`. Avoid the global server `/reload`.

The resource pack is optional; the plugin works immediately using vanilla symbols. No server resource pack is required for basic operation.

<details>
<summary>Upgrade from 0.1.0–0.2.2</summary>

Back up the plugin JAR and `plugins/TacticalMarkers/` before updating. Config schema 4 automatically migrates older files with a backup. For schema 3, only `resource-pack.enabled: true` is added; existing settings and channel data are preserved. Older configs also receive the previous migrations: the old default projection radius of 20 becomes 64, and `air-fallback` is disabled (you can re-enable it). The 0.2.2 resource pack URL and SHA-1 still work. A restart clears temporary markers.

</details>

## Controls and commands

| Input | Action |
| --- | --- |
| Sneak + swap hands (default Shift + F) | Contextual marker in the direction you are looking |
| F by itself | Normal hand swap by default |
| `/mark` | Mark the aimed target |
| `/mark danger` | Force a danger marker at the aimed target |
| `/mark here` | Mark your own location |
| `/mark at <x> <y> <z>` | Mark coordinates in your current world, within the configured range |
| `/mark clear` | Remove your temporary markers |
| `/marks` | Open channel menu (aliases: `/tm`, `/markers`) |
| `/marks tool` | Obtain the special carrot-on-a-stick marker tool |
| Use marker tool | Place marker; sneak + use opens menu |
| `/marks help` | Show command hints |

The shortcut uses Minecraft's existing swap-hands action, not an extra keybind. Set `swap-hand-requires-sneak: false` for one-key marking; this then intercepts normal hand swapping. Disable `swap-hand-shortcut` to restore vanilla behavior.

## Channels and teams

| Channel | Who receives its markers? |
| --- | --- |
| Global | Players with access to the enabled global channel |
| Personal | Only the author |
| Private | Invited players who accepted membership |
| Scoreboard team | Current members of the same main-scoreboard team |

Select one active channel to send markers. Receiving works across your joined, unmuted channels, even when a different sending channel is selected. Players outside a private or team channel do not receive its marker entities. Switching teams revokes access to old team markers. Team channels do not need manual invitations.

### Invite-only channel example

Player A:
```text
/marks create Alpha
/marks invite PlayerB
```
Player B:
```text
/marks join Alpha
/marks switch Alpha
```

| Command | Action |
| --- | --- |
| `/marks create <name>` | Create and select a private channel |
| `/marks invite <online player>` | Owner invites a player to the active private channel |
| `/marks join <name>` | Accept an invitation and select the channel |
| `/marks switch <name\|global\|personal\|team>` | Change sending channel |
| `/marks mute [channel]` | Toggle incoming markers for that channel (defaults to active) |
| `/marks leave` | Leave active private channel (non-owner) |
| `/marks delete confirm` | Owner deletes active private channel |
| `/marks client <auto\|java\|bedrock>` | Override client detection |

The GUI also supports invitations, kicking members and channel deletion with confirmation. Names are 2–24 characters (letters, digits, spaces, underscores or hyphens). Each player may own up to 10 private channels; each private channel supports up to 100 members.

### Automatic scoreboard team channels

Run as an operator (replace the names with your players):
```mcfunction
/team add Red
/team add Blue
/team join Red PlayerA
/team join Red PlayerB
/team join Blue PlayerC
```
With `team-channels.enabled: true`, the team channels are created automatically from Minecraft's **main scoreboard**. With `team-channels.auto-select: true`, players automatically switch to their team channel on membership changes. `/marks switch team` manually selects it.

For a match where rival teams must not share public pings, disable the global channel. Private channels remain independent of teams: an invite-only channel may still deliberately include players from different teams.

```mcfunction
/marks config set global-channel false
```

## Administrator configuration

| Permission | Default | Description |
| --- | --- | --- |
| `tacticalmarkers.use` | Everyone | Markers, channel commands and tools |
| `tacticalmarkers.admin` | Operators | Administration and configuration |

Operators can use `/marks admin` in-game, or use these commands (configuration commands also work from console):
```text
/marks config
/marks config get <key>
/marks config set <key> <value>
/marks reload
```
Boolean settings toggle in the GUI; numeric settings are entered in chat (45 seconds, `cancel` to abort). The plugin validates ranges and saves settings. Most settings apply live.

### Marker behavior and appearance

| Key | Default | Allowed values / meaning |
| --- | ---: | --- |
| `target-range` | 1024 | 4–4096 blocks; creation range |
| `max-distance` | 8192 | 16–60000 blocks; viewing range |
| `projection-radius` | 64 | 4–96 blocks; exact-placement radius, subject to tracking |
| `duration-seconds` | 30 | 0–3600 seconds; 0 = no expiry timer |
| `air-fallback` | false | Allow a marker after a missed raycast |
| `follow-entities` | true | Follow marked entities |
| `remove-lost-entity-markers` | false | Delete instead of keeping last known position |
| `marker-scale` | 0.115 | 0.015–0.3; base apparent size |
| `marker-growth-per-100-blocks` | 0.18 | 0–2; growth with real distance |
| `marker-max-multiplier` | 2.4 | 1–5; growth cap |
| `show-author` | true | Show author name |
| `show-channel` | false | Show channel name |
| `sounds` | true | Play marker sound |

A lifetime change affects new markers; a zero lifetime does not make them persistent. Markers are cleared on author disconnect, restart, removal, or relevant limits/access changes.

### Channels, inputs and performance

| Key | Default | Allowed values / meaning |
| --- | ---: | --- |
| `global-channel` | true | Enable global channel |
| `team-channels.enabled` | true | Generate scoreboard team channels |
| `team-channels.auto-select` | true | Automatically select team channel |
| `max-per-player` | 5 | 1–25 markers per author |
| `max-total-markers` | 250 | 10–2000 total markers |
| `max-visible-per-player` | 10 | 1–35 displays per viewer |
| `min-interval-ms` | 650 | 100–10000 ms between markers |
| `update-ticks` | 3 | 1–10 ticks between updates |
| `swap-hand-shortcut` | true | Enable swap-hands shortcut |
| `swap-hand-requires-sneak` | true | Require sneaking |
| `bedrock-world-markers` | true | Show translated world markers |
| `resource-pack.enabled` | true | Offer optional pack on Paper/Purpur; false forces vanilla symbols |
| `bedrock-action-bar` | true | Show nearest marker guidance in Action Bar |

Higher display limits, lower update intervals and longer projection radii can increase server/network load. Start with defaults; large-server performance has not been benchmarked.

## Optional Java resource pack

The ZIP contains original font glyphs. Do not unzip it. In `plugins/TacticalMarkers/config.yml`, add the following settings (or host your own copy at a direct HTTPS URL):

```yaml
resource-pack:
  enabled: true # 0.2.3+: false disables pack requests
  url: "https://raw.githubusercontent.com/DanexaPlay/TacticalMarkers/main/TacticalMarkers-ResourcePack-0.2.2.zip"
  sha1: "3b1dde4bb268aaf65385b6b9747a638903017932"
  required: false
```

Run `/marks reload` or restart the server. On Paper/Purpur, Java players who accept and successfully load the pack see custom icons; those who decline or fail to load an optional pack see vanilla symbols. If you modify the ZIP, recompute its SHA-1. Keep `required: false` unless you deliberately want to require the pack.

**Since 0.2.3:** set `resource-pack.enabled: false` or run `/marks config set resource-pack.enabled false` to switch existing and new markers to vanilla symbols immediately. You can also use `/marks admin` or edit the file and run `/marks reload`. Setting it to `true` offers the configured pack to online players on Paper/Purpur again; Spigot and Bedrock always use vanilla glyphs. The plugin does not forcibly unload previously loaded packs; after reconnecting it no longer requests a disabled pack. URL, SHA-1 and `required` are preserved, and even `required: true` will not trigger requests while disabled.

Pack metadata declares legacy formats 34 (1.21–1.21.1) through 64 (1.21.8), and new min/max formats 34–104, but actual loading on all those clients has not been verified. On other clients use vanilla symbols or a pack adapted to their version. Bedrock uses vanilla symbols instead of these Java glyphs.

## Bedrock via Geyser

Install and configure [Geyser](https://geysermc.org/) on your network as usual; TacticalMarkers does not include Geyser. Local Geyser-Spigot and Floodgate detection is automatic when the bridge exposes its API. If it is on another server/proxy or detection fails:

```text
/marks client bedrock
/marks tool
```

Use the tool to ping; sneak + use to open channels. `/mark` and `/marks` also work as alternatives to key shortcuts. Bedrock mode supplies an Action Bar with direction, actual distance and author of the nearest accessible marker, plus optional approximate world markers. If world markers render poorly, set `bedrock-world-markers: false`; keep the Action Bar enabled. Use `/marks client auto` to restore automatic detection.

## Limitations and troubleshooting

- **Marker appears to float at long range:** close markers are anchored to the block face. Beyond the effective tracking radius, per-viewer displays are projected along the direction to the target; the distance label uses real target coordinates. Motion, third-person view and tracking limits can cause visual offset. Increase `projection-radius` up to 96 cautiously; loaded chunks and server entity tracking can reduce the effective radius. Bedrock and untracked entities use a smaller fallback radius.
- **Cannot mark a distant block:** raycasts stop at the edge of loaded chunks/world height, without generating chunks. Try a nearer target, check `target-range`, or use `/mark at x y z`. Missing a block produces no marker by default.
- **Another team sees a ping:** check the sending channel, private memberships and global-channel setting. Team membership is read from the main scoreboard, not custom per-player scoreboards.
- **No icons / squares:** use the default vanilla symbols, ensure the HTTPS pack URL is a direct ZIP download, check the hash and client pack format. Bedrock custom Java glyphs are not supported.
- **Plugin will not enable:** check your Paper build, Java runtime and logs. Preserve configuration and channel files before fixing invalid YAML.
- No cross-dimension or cross-server marker synchronization, true custom HUD, new client keybind or radial selection wheel. This is a server-side implementation with vanilla client constraints.

### Data and upgrades

`plugins/TacticalMarkers/config.yml` stores settings. `channels.yml` stores private channel memberships, invitations, selected channels, muted channels and client mode. Back up these files before an upgrade or server move. World markers are temporary; there is no database dependency.

## Release history

| Version | Changes |
| --- | --- |
| **0.2.3** | Spigot support, configurable resource pack, per-player vanilla/custom icons, safe config schema 4 migration |
| 0.2.2 | Universal Paper API 1.21 build, backward-compatible tracking check, updated resource-pack metadata for early 1.21.x |
| 0.2.1 | Accurate block-face anchors, default precise radius 64 (up to 96), no false air markers by default, improved distant projection |
| 0.2.0 | Longer ranges, live admin GUI/config, adjustable lifetime/following/size, automatic scoreboard team channels |
| 0.1.0 | Initial pings, private channels, optional custom icons, experimental Bedrock fallback |

### Testing status

30/30 unit tests passed on the universal Maven build and on the Spigot API 1.21 compatibility profile. Core protocol tests of the 0.2.3 candidate passed on Paper 1.21/1.21.8, Purpur 1.21 and real BuildTools Spigot 1.21.1: precise targeting, projection, channel visibility/isolation, permissions, admin GUI, chat and forced Bedrock Action Bar. Pack-toggle tests passed on Paper 1.21.8, Purpur 1.21 and Spigot 1.21.1, including simulated acceptance/decline, existing-marker glyph updates, and no requests when disabled. The release build changes the version metadata; compiled class files and config are identical to the tested candidate. Real graphics clients, actual pack download, real Geyser/Bedrock, other individual versions/forks and large-server performance remain unverified.

## Feedback

Please use [Issues](https://github.com/DanexaPlay/TacticalMarkers/issues) to report bugs or suggest features. Include the plugin version, exact server software/build, Java version, game client version, steps to reproduce and relevant log excerpts. For Bedrock, include Geyser/Floodgate versions and whether the bridge runs locally or on a proxy. Remove passwords, private IPs and tokens from logs.

TacticalMarkers is an independent project, not the official Ping Wheel mod or a Mojang/Paper/Geyser product.
