# Unrestricted Enchanting

**Unrestricted Enchanting** is a tool that allows you to fully customize enchantment compatibilities, as well as incompatibilities.

Supports Fabric and Forge on Minecraft 1.20 and 1.20.1, and Fabric and NeoForge on 1.21 and 1.21.1. Requires [S-Lib](https://github.com/Stalemated/s-lib).

---

## Features

### Make any enchantment compatible with any other!
- Customize a list of enchantments that will be made compatible with the selected one (e.g., **Infinity + Mending**, **Sharpness + Smite**, or allowing all the protections at the same time)
- Customize a list of custom restrictions if you want to balance your modpack (e.g., making **Mending** incompatible with **Unbreaking**)
- Restrictions always take priority over the Default and Allowed compatibilities
- Automatically detects every enchantment in the game, no matter if modded
- No need to write duplicate entries: allowing Enchantment A with Enchantment B automatically applies the rule in reverse (even if it isn't explicitly set in the config!)

### In-game GUI
- Configure and edit compatibilities directly inside the in-game config
- Server configs instantly sync to joining players
- Only OPed players can modify the config on servers, singleplayer world configs can be edited as usual
- The config file can also be edited directly with a text editor. It is located in `config/unrestricted_enchanting.json5`

---

## Config

The config file is `config/unrestricted_enchanting.json5`. The server's rules are synced to every client.

`rules` has one entry per enchantment id, each with two lists of enchantment ids:

| Key          | Meaning                                                                       |
|--------------|-------------------------------------------------------------------------------|
| `allowed`    | Always compatible with this enchantment, even if vanilla says otherwise       |
| `restricted` | Never compatible with this enchantment. Wins over vanilla and over `allowed`  |

```json5
{
    "rules": {
        "minecraft:mending": {
            "allowed": ["minecraft:infinity"],
            "restricted": ["minecraft:unbreaking"]
        }
    }
}
```

- Ids always go in quotes, like `"allowed": ["minecraft:infinity"]`. Without them, the id is split in two at the colon.
- Every enchantment in the game gets an empty entry: on 1.20 and 1.20.1 when the game starts, and on 1.21 and 1.21.1 when a world starts, including the ones added by datapacks.
- Invalid ids in `allowed` and `restricted` are removed when the file loads, after saving a backup. Rules under an invalid id are skipped with a warning in the log.
- An enchantment is never made compatible with itself, even if it is in its own `allowed` list.

---

## Building from Source

Building needs JDK 25 and S-Lib in your mavenLocal, or set `slibLocal=false` in `gradle.properties` to pull S-Lib from Modrinth's Maven.

If going the first route, publish S-Lib first with `./gradlew publishToMavenLocal` in the [S-Lib repository](https://github.com/Stalemated/s-lib).

### Useful commands

The sources in git are written for `1.20.1-fabric`. To work on another node:

```bash
./gradlew "Set active project to 1.21.1-neoforge"
```

Go back before committing:

```bash
./gradlew "Reset active project"
```

Build and test every node, then collect the jars in `build/libs/<mod version>/`:

```bash
./gradlew build
```

```bash
./gradlew buildAndCollect
```

---

## Available Platforms

| Platform | Versions                     |
|----------|------------------------------|
| Fabric   | 1.20 - 1.20.1, 1.21 - 1.21.1 |
| Forge    | 1.20 - 1.20.1                |
| NeoForge | 1.21 - 1.21.1                |

---

## Dependencies

- [S-Lib](https://www.curseforge.com/minecraft/mc-mods/s-lib)
- **Optional:** [YACL](https://www.curseforge.com/minecraft/mc-mods/yacl) for the in-game config screen

### Fabric Only
- [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api)
- **Optional:** [ModMenu](https://www.curseforge.com/minecraft/mc-mods/modmenu) for the config button

---

## License

[MIT](LICENSE)
