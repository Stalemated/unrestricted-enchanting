# Unrestricted Enchanting

**Unrestricted Enchanting** is a tool that allows you to fully customize enchantment compatibilities, as well as incompatibilities.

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