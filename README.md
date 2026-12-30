# Wayfarer Stones

**Place stones around your world, activate them, and travel between the ones you know.**
A native mod for [Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.4.1 in Rust).

## Features

- **Place & own stones**: two-block-tall Wayfarer Stones automatically get a name you can customize and are owned by the player who placed them.
- **Activate & travel**: right-click a stone to add it to your known list; right-click any stone to open the travel screen, search destinations, and teleport safely beside it (or on top if its sides are blocked). Unsafe destinations refuse travel and charge nothing.
- **Wayfarer's Scroll**: open the travel screen from anywhere without a nearby stone (consumed on travel).
- **Village generation**: newly generated plains, desert, savanna, snowy, and taiga villages include their own Wayfarer Stone (breakable by anyone, renamable by operators).
- **Configurable rules**: per-world XP costs, distance scaling, cross-dimension multipliers, cooldowns, warmups, ownership rules, and custom name pools.
- **Localization**: supports English and Russian, following the game's language setting.
- **Single-file distribution**: textures, models, text, recipes, and village structures are bundled inside `wayfarer_stones_native` (since `0.6.2`, no separate assets mod is needed).

## Installing

### Via Horizon Launcher (recommended)

1. Open the **Horizon Launcher** (or browse [playhorizon.dev/mods](https://playhorizon.dev/mods)).
2. Go to the **Mods** page for your instance and search for **Wayfarer Stones**.
3. Click **Install**, enable it, and let the launcher build the native mod for your instance.

### Manual `.hmod` install

1. Download the latest `.hmod` package from [Releases](https://github.com/horizon-rust/wayfarer-stones/releases).
2. Place the `.hmod` file into your instance's `horizon-native-mods/` folder (open the game folder from the launcher's instance menu).
3. Enable the mod in the launcher (or add `mod.wayfarer_stones_native:true` to `horizon-mods.txt`) and launch so the launcher compiles it against your Horizon build.

> [!NOTE]
> Every player needs the mod installed to use the travel screen. Gamepads can close the screen, but mouse input is required to click destinations. Native mods run with your user account's permissions.

## Usage, Recipes & Commands

### How to play

- **Place** a Wayfarer Stone (requires two blocks of vertical clearance). Only the owner or an operator can break it (configurable); breaking either block drops the item.
- **Activate** a stone by right-clicking it once to add it to your list.
- **Travel** by right-clicking any activated stone, or by using a **Wayfarer's Scroll** from anywhere.

### Crafting recipes

**Wayfarer Stone** (crafting table):

| | | |
|---|---|---|
| | Ender Pearl | |
| Stone Bricks | Amethyst Shard | Stone Bricks |
| Stone Bricks | Stone Bricks | Stone Bricks |

**Wayfarer's Scroll** (shapeless): 1 Paper + 1 Ender Pearl.

### Commands

| Command | Description |
|---|---|
| `/wayfarer` | Open the travel screen |
| `/wayfarer list` | List the stones you know |
| `/wayfarer to <name>` | Travel to a known stone |
| `/wayfarer name <name>` | Rename your stone (must be within 4 blocks) |
| `/wayfarer forget <name>` | Remove a stone from your known list |
| `/wayfarer global <name>` | Make a stone known to all players (operators) |
| `/wayfarer remove <name>` | Remove a stone from the registry without breaking its blocks (operators) |

### Configuration

Each world stores its settings in `<world>/horizon-wayfarer-stones/config.json`:

| Setting | Default | Description |
|---|---|---|
| `xp_levels_cost` | `1` | Base XP levels per travel (`0` for free) |
| `blocks_per_level` | `500` | Additional XP level per N blocks (`0` to disable) |
| `max_levels_cost` | `5` | Maximum XP levels per travel (`0` for no limit) |
| `cross_dimension_multiplier` | `3` | Cost multiplier when travelling across dimensions |
| `free_within_blocks` | `0` | Free travel within this distance (`0` to disable) |
| `cooldown_seconds` | `10` | Cooldown between travels (`0` for none) |
| `warmup_seconds` | `0` | Seconds to stand still before teleporting |
| `owner_only_break` | `true` | Restrict breaking to the stone's owner or operators |
| `wayfarers_scroll` | `true` | Enable Wayfarer's Scrolls |
| `travel_anywhere` | `false` | Allow travelling from anywhere without a stone or scroll |
| `max_stones_per_player` | `0` | Maximum stones a player may own (`0` for no limit) |
| `name_pool` | *(list)* | Pool of default names for newly placed stones |

## Building from source

Install `cargo-horizon-mod` from the Horizon SDK:

```sh
cargo install --locked --git https://github.com/horizon-rust/horizon cargo-horizon-mod
```

Then run tests, type-check against Horizon, or package the mod (Linux or WSL):

```sh
cargo test                # Run the mod's rule tests
tools/build.sh check      # Apply the native bundle to Horizon and run cargo check
tools/build.sh package    # Build content/ (.hmod) and package the native mod into dist/
```

`tools/build.sh package` builds `content/` via `cargo horizon-mod build` into `mixins/wayfarer_stones_native/data/wayfarer_stones-content.hmod` so the native mod ships as a single self-contained package.

To regenerate textures or village structures:

```sh
python3 tools/make_textures.py
python3 tools/make_structures.py
```

## License & Links

Licensed under the [MIT License](LICENSE).

- [Horizon Website](https://playhorizon.dev)
- [Horizon Mods Registry](https://playhorizon.dev/mods)
- [Horizon on GitHub](https://github.com/horizon-rust/horizon)
- [Wayfarer Stones Releases](https://github.com/horizon-rust/wayfarer-stones/releases)
