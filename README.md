<h1 align="center"><img src="docs/title.png" alt="hytale-unpack" width="379"></h1>

<p align="center"><img src="docs/showcase/model.jpg" alt="A model loaded by hytale-unpack and drawn by the project's own renderer" width="520"><br><sub>A model read from a local installation by hytale-unpack, drawn by the project's own renderer (not the game).</sub></p>

[![rewrite-bridge on crates.io](https://img.shields.io/crates/v/rewrite-bridge.svg?label=rewrite-bridge)](https://crates.io/crates/rewrite-bridge)
[![rewrite-bridge docs](https://img.shields.io/docsrs/rewrite-bridge?label=docs.rs)](https://docs.rs/rewrite-bridge)

hytale-unpack reads models, animations and prefabs from your own Hytale installation for asset-tool and game-rewrite developers.

- `Assets.zip` (3.9 GB, 68,844 entries), through its central directory and single entries, never whole;
- `.blockymodel` (3,201 models: node trees of boxes and quads with texture layouts);
- `.blockyanim` (7,123 clips);
- prefabs (`Server/Prefabs/**.prefab.json`, 9,282 buildings, 22.7 million block cells);
- the JSON definitions that link them: entity models (`Server/Models`), items and blocks (`Server/Item/Items`),
  the attachments an entity wears and the tint gradients of its textures;
- a [rewrite-bridge](https://github.com/patodois/rewrite-bridge) `Provider` for all of it, so other game
  rewrites can load Hytale models, animations and buildings; and a glTF 2.0 exporter.

This project contains no game code or game data, and it is not affiliated with, endorsed by or
sponsored by Hypixel Studios. Hytale is a trademark of its owners. It only reads files from a copy of
the game you already have installed. See [Legal](#legal).

**Adding this to a game.** Read the [guide to adding a game](https://github.com/patodois/rewrite-bridge/blob/main/docs/INTEGRATING.md) first. Here: the provider is `hytale_unpack::bridge::Hytale::open(assets_zip)` (the `bridge` feature is on by default), or `open_default()`, which reads `$HYTALE_ASSETS` and otherwise only knows the macOS launcher path.

The rule of this crate is **nothing invented, 1:1 with the game data**: whatever cannot be determined
from the data or from the official Blockbench plugin is left out, and listed under
[What is left out](#what-is-left-out).

## Download

Programs built for each release are on the [Releases page](https://github.com/patodois/hytale-unpack/releases). Pick the archive for your system:

| System | Archive |
|--------|---------|
| macOS, Apple silicon | `hytale-unpack-<tag>-macos-arm64.tar.gz` |
| macOS, Intel | `hytale-unpack-<tag>-macos-x86_64.tar.gz` |
| Linux, x86_64 (glibc 2.35 or newer) | `hytale-unpack-<tag>-linux-x86_64.tar.gz` |
| Windows, x86_64 | `hytale-unpack-<tag>-windows-x86_64.zip` |

Each archive holds the program, this README, both license files and an `INSTALL.txt`. `SHA256SUMS` on the release page has
the checksum of every archive (`shasum -a 256 -c SHA256SUMS` on macOS, `sha256sum -c SHA256SUMS` on Linux,
`Get-FileHash` on Windows). They are built with the `bridge` feature (the default), so the rewrite-bridge provider and the glTF export are included.

The release workflow ([`.github/workflows/release.yml`](.github/workflows/release.yml)) builds the four archives and
`SHA256SUMS` and attaches them to the release; it signs nothing. `SHA256SUMS.sig` is not made by it: the maintainer
signs `SHA256SUMS` with the project's Ed25519 release key outside the workflow and adds the signature to the release
afterwards, so that you can also check that the list itself came from here. Every release up to v0.4.0 has the
file; a release that has just been published may not have it yet, and then only the checksums can be checked. The
script that verifies it is [`tools/verify-release.sh`](tools/verify-release.sh) in this repository; it is not in the
archives. From a checkout, with the downloads in one folder (needs OpenSSL 3):

```sh
sh tools/verify-release.sh hytale-unpack v0.4.0 path/to/folder
```

The signed text is `osp release patodois/hytale-unpack <tag>`, a newline, then `SHA256SUMS`, so a signature from another release
does not verify. The public key is in `RELEASE-KEY.pem` (SHA-256 of its DER form
`26c35ed9930be42fd266852135e2e81eb74c36ed9a2d0c527e86210a3dcb0946`), and the script carries the same key.

**The binaries contain no game data.** They are the program only; it reads the files of a copy of Hytale that you already have
installed.

They are not code-signed, so the first run may be blocked:

- **macOS (Gatekeeper)**: a file downloaded in a browser is quarantined, and macOS refuses to open it ("Apple could not
  verify ..."). Remove the mark once, from the folder you extracted to: `xattr -d com.apple.quarantine ./hytale-unpack`. Or open
  System Settings > Privacy & Security and press "Open Anyway" after the first refusal.
- **Windows (SmartScreen)**: "Windows protected your PC" appears the first time. Choose "More info", then "Run anyway". Or
  right-click the downloaded `.zip`, open Properties and tick "Unblock" before you extract it.

To build it yourself instead, see [Build and use](#build-and-use).

## What you need

- **Hytale, installed with the official launcher.** This tool reads `Assets.zip` from your own copy; it ships
  no game data. Default location of that file, which `hytale-unpack` looks at when you give no path:

  | OS | `Assets.zip` |
  |----|--------------|
  | macOS | `~/Library/Application Support/Hytale/install/release/package/game/latest/Assets.zip` |
  | Windows, Linux | no built-in default: find `Assets.zip` in the launcher's install folder (the same `install/release/package/game/latest/` layout, under the launcher's data folder) and point to it |

  On any system, `export HYTALE_ASSETS=/path/to/Assets.zip` (or pass `--assets /path/to/Assets.zip` before the
  subcommand) overrides the default. The Windows and Linux paths have not been tried by the author.
- **Rust**, the stable toolchain from [rustup.rs](https://rustup.rs) (edition 2021; written and tested with
  1.99). Cargo downloads [rewrite-bridge](https://crates.io/crates/rewrite-bridge) from crates.io.
  A first release build takes about 10 seconds on an M-series Mac with 4 jobs (`cargo build --release -j 4`),
  plus the dependency download.
- **Disk and memory.** Nothing is extracted: the 3.9 GB archive is read entry by entry. The commands below
  need between 100 MB and 350 MB of RAM (numbers beside each command), so a small laptop is fine.

## Words used here

- **`Assets.zip`**: the archive that holds the game's models, textures, sounds and JSON data. An *id* in this tool
  is an entry path inside it.
- **`.blockymodel`, `.blockyanim`**: Hytale's model (a tree of boxes and flat quads) and animation (keyframes per
  node) files. A *clip* is one animation. A *prefab* is a stored building: a list of block cells.
- **Entity model, block item**: JSON definitions that link a model to its texture and clips (`Server/Models`), or a
  model to a block (`Server/Item/Items`).
- **Attachment**: a separate model worn by another one (eyes, hair, armour, hats), listed in an entity's
  `DefaultAttachments`. Its `isPiece` nodes merge into the same-named nodes of the body. See [Attachments](#attachments).
- **Gradient**: a PNG ramp (256 wide, 13 to 16 rows) from dark to light that tints a greyscale texture (`GradientSet` and `GradientId`
  in the definitions).
- **glTF**: the open 3D file format the exporter writes; any viewer or Blender opens it.
- **[rewrite-bridge](https://github.com/patodois/rewrite-bridge)**: a small library with common model types, so
  rewrites of different games can load each other's assets into one scene. A **`Provider`** is a game's reader
  that implements it; this crate has one for Hytale. To write one for another game, see
  [docs/WRITING_A_PROVIDER.md](https://github.com/patodois/rewrite-bridge/blob/main/docs/WRITING_A_PROVIDER.md).
- **Other providers**: [nocturne-unpack](https://github.com/patodois/nocturne-unpack) (Shin Megami Tensei III
  Nocturne HD Remaster), [wf-unpack](https://github.com/patodois/wf-unpack) (Warframe) and
  [wt-unpack](https://github.com/patodois/wt-unpack) (War Thunder) read their games the same way and return the same
  types, so a Hytale model can stand next to their characters.
- **[bridge-testbed](https://github.com/patodois/bridge-testbed)**: a [Bevy](https://bevy.org) app that loads the
  assets of every provider side by side, to check scale, orientation and animation across games by eye. It needs your
  own game installs; no game data is in it.
- **Conformance checker**: the bridge's test that a provider's output has the right units, orientation and
  winding; see [Checking the provider](#checking-the-provider).
- **RSS**: the memory a process holds; "peak RSS" is the most it held.

## Build and use

```sh
cargo build --release          # the `bridge` feature (Provider, glTF, model/prefab export) is on by default
cargo build --release --no-default-features   # parsers, `anim`, `prefab` (print only), `check`

export PATH=$PWD/target/release:$PATH   # so `hytale-unpack` works from anywhere (this shell only);
                                        # or write `cargo run --release --` in front of each command below
# Assets.zip: $HYTALE_ASSETS, else the macOS launcher's install (see above); --assets <file> overrides

hytale-unpack list Kweebec                # ids of models, entity models, block items and prefabs containing the text
hytale-unpack list Kweebec --raw          # raw archive entries instead (this is where clips show up)
hytale-unpack model Human/Player -o out/  # entity model + its clips -> out/Player.gltf, Player.bin, Player_0.png
hytale-unpack model Server/Models/Intelligent/Trork/Trork.json --clips Walk -o out/
hytale-unpack model Bench_WorkBench -o out/                  # a block item (a block with a texture per side, such as Soil_Grass, exports too)
hytale-unpack model Common/NPC/Beast/Bear_Grizzly/Models/Model.blockymodel   # a bare model, print only
hytale-unpack list Walk --raw | grep Animations/Default       # find a clip id ...
hytale-unpack anim Default/Walk           # ... and print it: frames, nodes, keyframes (--keys lists them)
hytale-unpack prefab Server/Prefabs/Npc/Kweebec/Autumn/Houses_Small/Kweebec_Autumn_Houses_Small_001.prefab.json
hytale-unpack prefab <path> -o out/       # the same, plus the building as glTF in out/<prefab name>/ (one folder per prefab)

hytale-unpack check                       # parse every model, clip and prefab (streaming); counts and peak RSS
hytale-unpack check-bridge --scenes 30    # load everything through the Provider and validate it (prefabs under 30 MB)
hytale-unpack check-conformance --filter Server/Models/Beast/ --limit 20   # check what the Provider returns against the bridge's conventions
```

**Clip ids.** A clip is addressed by the folder under `Common/Characters/Animations/` plus its name, such as
`Default/Walk` (the player's walk); a bare `Walk` is not enough, because the archive has dozens of them
(`Items/Dual_Handed/Battleaxe/Walk`, `Default/Crouch_Walk`, ...). `list <text> --raw` shows the paths, and
`anim` with an id it cannot find prints the paths that contain what you typed. `list` without `--raw` shows
models, blocks and buildings, never clips; the clips of one model are in the output of `model <id>` (the
`--clips <text>` filter works there too).

**Historical measurements from 23 October 2026.** These timings describe the earlier archive and reader;
  they were not remeasured for the current archive and skipped-clip reporting behavior.
  **Time and memory** (release build, M-series Mac, 16 GB, with other builds running; "peak" is the
peak resident size): `list` 0.2 s and 120 MB (1 s when the archive's index of 60,695 entries is not in the file cache);
`model` under 0.5 s and 90 MB; `check` about 5 s and 80 MB; `check-bridge --scenes 30` about 25 s and 300 to 390 MB (the
23 MB prefab dominates); `check-conformance` over everything about 25 s and 400 MB. Nothing loads the archive whole.

The output of `list` goes through a pipe quietly (`hytale-unpack list Kweebec | head`).

**Exit status.** `check` and `check-bridge` exit with 0 when everything they looked at loaded, and with 1 when
something failed; each failure is on a line that starts with `FAILED`, and the last line of the error output gives
the count. For `check-bridge` a failure is a model, block or scene that does not load or validate, and also a
scene that had to leave a block out because that block did not load (see `SceneReport::failed` under
[Provider](#provider)). Block names that match no drawable block are printed and are not failures.
`check-conformance` exits with the checker's status, see [Checking the provider](#checking-the-provider). The
other commands exit with 1 on an error, and a mistake on the command line is status 2.

Ids are entry paths in `Assets.zip`; the commands also accept the file stem of an item or entity model
(`Rock_Stone`, `Player`) and paths without the leading folder.

Tests (`cargo test --release`) run against a real install when `HYTALE_ASSETS` points at it, or the default
install exists, and skip otherwise.

## The install this was written against

`~/Library/Application Support/Hytale/install/release/package/game/latest/`, 4.6 GB: `Assets.zip`,
`Client/`, `Server/` (including `HytaleServer.jar`, which this crate does not touch). The numbers in this file are from
game version 0.7.5 (build `4f7cd77ad`), as it was installed on 2026-11-05, except where a passage says that it is
from the earlier archive (the install of October 2026): the timings under [Build and use](#build-and-use) and some
breakdowns under [Attachments](#attachments).

Every `Assets.zip` entry is *stored* (method 0), so reading an entry is a seek and a copy. Entries are flat
paths: `Common/` (what the client needs: `Blocks`, `Characters`, `Cosmetics`, `Items`, `NPC`, `Icons`, `Sounds`,
textures), `Server/` (JSON game data: `Models`, `Item`, `NPC`, `Prefabs`, `World`, `Particles`, `Audio`, ...) and
`Cosmetics/`. By extension: 36,538 `.json`, 11,854 `.png`, 6,247 `.ogg`, 3,201 `.blockymodel`, 7,123
`.blockyanim`, 2,534 `.particlespawner`, 820 `.particlesystem`. `Server/Prefabs` holds 9,285 JSON files:
9,282 prefabs, one `BranchInfo.json` and two stray copies named like `Windmills_002.prefab (1).json`. `list`, `check`
and `check-bridge` take only `*.prefab.json` as prefabs, so those three are not listed or checked; `load_scene` and
`prefab <path>` read any `.json` under `Server/Prefabs/` that is named to them.

## Formats as decoded

The module docs are the reference: [`src/assets.rs`](src/assets.rs), [`src/blockymodel.rs`](src/blockymodel.rs),
[`src/blockyanim.rs`](src/blockyanim.rs), [`src/prefab.rs`](src/prefab.rs), [`src/defs.rs`](src/defs.rs),
[`src/rig.rs`](src/rig.rs). In short:

**`.blockymodel`** is JSON: `nodes` is a tree of `{id, name, position, orientation, shape, children}`.
Lengths are pixels, 64 per unit for characters and attachments, 32 for props and blocks (chosen by the file's
`format` field, else by a `Blocks` path segment, as the Blockbench plugin does). A node's `position` is its pivot
relative to its parent's pivot **plus the parent's `shape.offset`**; it rotates about the pivot. A `shape` is a
`box` (`size` x,y,z) or a `quad` (`size` x,y and a `normal` such as `+Z`) or `none`, drawn centred on
`pivot + offset`, scaled by `stretch` about that centre (negative mirrors, children are not affected).
`textureLayout` gives each face (`front` +Z, `back`, `left` -X, `right` +X, `top`, `bottom`) a pixel offset
into the texture, a `mirror` and an `angle` in quarter turns; faces without an entry are not drawn; a quad
reads `front`. UVs are pixels of the texture, divided by that texture's own size.

**`.blockyanim`** is JSON: `duration` in frames at **60 fps**, `holdLastKeyframe`, and `nodeAnimations`
keyed by node name with `position`, `orientation`, `shapeStretch`, `shapeVisible` and `shapeUvOffset` keyframes
`{time (frames), delta, interpolationType: "smooth" | "linear"}`. Values are deltas on the rest pose:
position adds, orientation composes after the rest orientation, stretch multiplies.

**Prefabs** are `{version: 8, blockIdVersion: 11, anchorX/Y/Z, blocks: [{x, y, z, name, rotation?, filler?,
support?, components?}], entities, fluids}`. `name` is an item id. A cell named `*Rail_State_Definitions_Corner_Left`
is the item `Rail` in state `Corner_Left`; `Empty` is air. They are streamed: the biggest is 24 MB of JSON.

**Definitions** use `"Parent": "<id>"` inheritance (objects merge recursively, everything else is replaced); a
`BlockType` can have its own `Parent` too. `Server/Models/**.json` give an entity's `Model`, `Texture` and
`AnimationSets`; items with a `BlockType` are blocks (`DrawType` `Cube`, `Model`, `CubeWithModel`).

The Blockbench plugin's source ([JannisX11/hytale-blockbench-plugin], GPL-3.0, copyright Hypixel Studios
Canada Inc.) was read to learn what the fields mean (units, UV mapping, hierarchy, animation semantics).
This crate contains none of its code; the formulas are re-implemented from the behaviour, with unit tests.
Credit for the format knowledge goes to that plugin and its authors.

## Provider

`hytale_unpack::bridge::Hytale` implements `rewrite_bridge::Provider` (rewrite-bridge `0.4`, from
[crates.io](https://crates.io/crates/rewrite-bridge)). Conventions are the
bridge's: metres, +Y up, right-handed, +Z front, counter-clockwise front faces, sRGB textures. One block (the
game's unit) is taken as one metre, which the data does not state; it fits the player (hitbox 1.85 high,
eye height 1.6, model about 1.89 tall).

To use it from another crate, depend on both. Every crate in one build has to end up with the same copy of
rewrite-bridge, or `Hytale` implements a `Provider` that your code's `Provider` is not, and the compiler reports
"multiple different versions of crate `rewrite_bridge`". From crates.io Cargo does this for you: every `0.4`
requirement (this crate asks for `0.4`, your `"0.4"` accepts it) resolves to one 0.4.x release and is built once.
A requirement on another minor line (`"0.3"`) would be a second copy, so stay on the same `0.x` as this crate.
`cargo tree -i rewrite-bridge` must show a single copy.

```toml
[dependencies]
hytale-unpack = { git = "https://github.com/patodois/hytale-unpack" }   # add rev = "<commit>" to pin it
rewrite-bridge = "0.4"
```

```rust
let hy = hytale_unpack::bridge::Hytale::open_default()?;
let ids = hy.list("Trork")?;                                   // ids are Assets.zip paths
let trork = hy.load_animated("Server/Models/Intelligent/Trork/Trork.json")?;
let clip = trork.animation("Walk").unwrap();
let model = hy.load("Server/Item/Items/Bench/Bench_WorkBench.json")?;
let house = hy.load_scene("Server/Prefabs/Npc/Kweebec/Autumn/Houses_Small/Kweebec_Autumn_Houses_Small_001.prefab.json")?;
```

| id | kind | `load` / `load_animated` / `load_scene` |
|----|------|-----------------------------------------|
| `Server/Models/**.json` with a `Model` | Character | model + texture + default attachments; clips from `AnimationSets` |
| `Common/**.blockymodel` | Character, Weapon, Prop, Other by folder | model + the texture found next to it; clips by folder rule |
| `Server/Item/Items/**.json` with a drawable `BlockType` | Prop | the block: textured cube or custom model, origin at the bottom centre of its cell |
| `Server/Prefabs/**.prefab.json` | Level | `load_scene` only: one instance per block cell |

- **Hierarchy.** One bridge node per Hytale node (its pivot), named after it; a node with a visible shape has one
  child `<name>/shape` carrying the shape's offset and stretch, and the mesh (one per shape, one triangle list of
  quads). Shapes with `visible: false` have no mesh. Materials: the texture, matte (`metallic 0`, `roughness 1`),
  in variants for double-sided shapes and for shapes with a `transparent` face; a texture with transparent texels is
  alpha-masked at 0.5, a `transparent` face blends.
- **Which clips belong to a model** (`load_animated`):
  1. an entity model's `AnimationSets` (with `Parent` inheritance, so the Trork gets the player's sets unless it
     overrides them): a one-clip set is named after the set (`Walk`), a bigger one `Set/<file>`. A set may list
     one file several times, told apart only by `Speed` (the bat's `Fly`: default, 1.25, 1.5); those clips are
     `Fly/Fly`, `Fly/Fly@1.25` and `Fly/Fly@1.5`, and entries equal in file and speed get `#2`, `#3`;
  2. for a bare model `<dir>/<name>.blockymodel`, the plugin's rule: every `.blockyanim` in each folder of
     `<dir>/../Animations/`, named `<folder>/<file>`.
  Clips address nodes by name and drive every node of that name; nodes the model lacks are skipped. The bridge
  rejects a key before time 0, and one such key must not cost a whole clip: if the channel also has a key at exactly
  0, the earlier keys are dropped (nothing sampled from 0 on changes: a rotation is interpolated between two keys,
  and a smooth position or stretch only counts when its segment from 0 is linear, because Catmull-Rom tangents read
  the key before); otherwise (no key at 0, or a smooth segment whose tangent used them) only that channel is left
  out. Both are named in `LoadReport::trimmed_channels` and `dropped_channels`, which `model` prints, and a clip is
  skipped whole (`skipped_clips`) only for a reason that is not one channel's. In the install this trims 2
  channels (`Hair-B2` of `RestUp` on `Kweebec_Sapling_HardHat` and `_Razorleaf`) and skips no clip.
- **Clips become channels:** `position` -> translation (rest + delta, metres), `orientation` -> rotation (rest *
  delta, spherical), `shapeStretch` -> scale of the `<name>/shape` node (stretch * delta). `smooth` position and
  stretch keyframes become cubic-spline keyframes reproducing the plugin's Catmull-Rom preview; rotations are always
  spherical (the plugin does this for Hytale formats). Times are frames / 60.
- **Scenes** hold one inline model per distinct block and one instance per cell: cell `(x, y, z)` is
  `[x, x+1] x [y, y+1] x [z, z+1]`, moved by minus the anchor, so the anchor cell is `[0, 1]` in x, y and z (its
  floor at y = 0, the origin at its lowest corner) and an unrotated block, whose model origin is its bottom centre,
  is at `(x - ax + 0.5, y - ay, z - az + 0.5)`. The data decides this: a prefab's entities are in the same frame as its cells. Of the 743 entities that are not
  spawn markers and stand at an integer y (in the prefabs under 3 MB), 680 have a block under their feet by either
  rule, 26 only if the cell is found by rounding down, none only by rounding to the nearest, and 37 neither (a mannequin
  at x = 2.85 stands on cell 2, which a cell centred on its coordinate would make cell 3). `rotation` is `yaw + 4 * pitch (+ 16 * roll)` in quarter turns, applied about the cell centre
  as `Ry(yaw) * Rx(pitch) * Rz(roll)`. Cells with a `filler` (parts of bigger blocks) and `Empty` cells are not drawn.
  `load_scene_report` also returns what was skipped: the counts of those cells, the names that match no drawable
  block (`SceneReport::unresolved`: a block the game does not draw, or a name with no item behind it), and, apart
  from them, the blocks that exist and failed to load, each with its error (`SceneReport::failed`: a state the item
  does not define, a model that does not parse, a missing texture). The cells of both are left out and the rest of
  the scene is returned.
- **Attachments** are composed for entity models; see [Attachments](#attachments).
- **What is listed.** Only what draws something. Definitions in `Server/Models` without a `Model` (the showcase
  mannequins that are only particles) and items whose `BlockType` draws nothing are not listed: `DrawType: Empty`
  (`Barrier`), and the editor's brush filters and prefab placers (`Filter_TreeWoodAndLeaves`, `Filter_Rock`,
  `ExamplePrefabPlacementBlock_Tree`), whose `BlockType` only names a block list or a prefab list
  (`BlockListAssetId`, `PrefabListAssetId`) for the tool to use. Prefab cells can still name any block.

## Attachments

What the game's data says, what this crate does with it, and where each rule comes from (a model such as the
player's face, an armour or the tusks of a Trork are separate `.blockymodel` files).

**Which game version the counts are from.** The counts in this section that are also under [Numbers](#numbers) or
asserted in `tests/game_data.rs` are those of game version 0.7.5: the models that wear attachments, the attachments
and pieces, the random sets, the entries that add nothing, the models with a gradient, the nodes that repeat a
name, the eight half pairs. The comparison with the icons and every breakdown that says "earlier archive" were
made on the install of October 2026 and have not been taken again. The smaller counts that say neither (texels,
gradient files, pieces on bare pivots, cosmetic parts) were written for that install too, and nothing records that
they were taken again. `check-bridge` prints most of the tallies, so a run on the current install renews them.

**The reference tool.** Where the data is silent, the rules below follow the Blockbench plugin's source
([JannisX11/hytale-blockbench-plugin](https://github.com/JannisX11/hytale-blockbench-plugin), version 0.11.0, commit
`485397c`, 2026-10-09: `src/blockymodel.ts`, `src/attachments.ts`). Its repository is a personal one of the author of
Blockbench (the package lists "JannisX11, Kanno"), its files carry "Copyright (C) 2025 Hypixel Studios Canada inc." under the GPL-3.0, and its README calls
some features ones "that the Hytale team uses". The studio's [modding post](https://hytale.com/news/2025/11/hytale-modding-strategy-and-status)
says a Blockbench plugin exists and links no address. So it is **third-party hosted, with the studio's copyright
notice, and not confirmed as the studio's own release by any official page**; this crate treats it as a reference to
check, not as the data. Each rule is marked below as confirmed by the game's own icons or not.

**The icons.** `Common/Icons/ModelsGenerated/*.png` are 128 px renders the game made of 255 entity models. Their
camera and pose are not known, and some creatures are seen from the side. The comparison used the 99 entity models
that have an icon and list at least one attachment: icon and render are both reduced to a silhouette (the icon's
alpha; the render on a keyed background), cropped to its bounding box, padded to a square and scaled to 64 x 64; the
score is the intersection over union (IoU) of the silhouettes and the mean difference of the colours, each image
divided by its own mean colour, inside the intersection. Renders are the first frame of `Idle`, seen from the front
and slightly above; where a rule could depend on the camera, the best of five (from -90 to 90 degrees) was taken, the
same for both variants. This is a coarse measure and was looked at by eye as well; the renders and contact sheets
are game content and are not in this repository.

| rule | from | the icons |
|---|---|---|
| A piece (`isPiece: true`) goes onto the first node of the same name, at any depth of the attachment's tree, among the nodes that exist before it (the body, then earlier attachments) | plugin (`existing_groups.find`, and a tooltip saying that a piece attaches to the node with the same name) | **confirmed**: worn vs bare body, IoU better in 89 of 99 models and worse in 8, mean 0.577 to 0.658, colour error lower in 69 and higher in 30 |
| The piece's children hang from that node, at their own position plus that node's shape offset (the rule for any parent) | plugin, and the crate's general hierarchy rule | **confirmed together with the rule above**: the alternative that keeps the pieces as ordinary nodes at their own place scores worse (mean IoU 0.602; better in 77 models, worse in 20, colour error 87 to 12) |
| The piece's own position is not used | the data: the face quad of `Player_Face_Detached` is authored 20 px below a `Head` piece at y 79, the body's head pivot is at 87, and it lands on the head box's front only on the body's node | **confirmed** by the same comparison |
| The piece's own orientation and shape offset are not used | plugin only (its code zeroes the rotation of a piece and the offset of its children, and a comment there saying the rotation matters for the model on its own but not once attached). in the earlier archive, of the 1,888 pieces merged, 429 were rotated and 560 had an offset of their own (of all 2,059 pieces in the entries that are worn or tried, 439 were rotated); 0.7.5 merges 2,034 pieces | **not confirmed**: on the 56 models with rotated pieces that have children, the best of five cameras gives mean IoU 0.758 ignoring the rotation and 0.761 applying it (better in 19, worse in 28; colour error lower in 34, higher in 16): the icons cannot tell the two apart. Kept because the plugin says so; this is the one rule resting on the plugin alone |
| A non-piece node is added as it is; a root keeps its own position and orientation | plugin | not tested (12 such roots in the data) |
| A piece with no node of that name, and what hangs below it, is left out | the data says no more; the plugin shows a loose group | not applicable |
| A piece whose node is a bare pivot (shape type `none`) with a non-zero shape offset, and what hangs below it, is **left out** | the plugin takes the body's shape offset only when the node has a box or quad, this crate's general rule takes it always, and nothing decides: 18 pieces (the ear anchors of `Zombie`, `Zombie_Aberrant`, `Zombie_Aberrant_Small`, `Zombie_Burnt`, `Zombie_Frost` and `Zombie_Sand`; the eyebrow anchors of `Feran` and `Feran_Civilian`; `R-Thigh` of `Zombie_Aberrant_Small`'s `Shorty_Slim` and `Bone`) | the icon of the Zombie did not settle it |

- **Which models.** An entity definition (`Server/Models/**.json`, with `Parent` inheritance: a child's list replaces
  its parent's) has `DefaultAttachments`, a list of `{Model, Texture, GradientSet?, GradientId?, Weight?}`: eyes, hair,
  armour, hats, weapons, back items. In the earlier archive 226 of the 436 entity models listed 778 entries; 0.7.5
  has 502 entity models, and its entries were not counted. The player has five (face, ears, mouth, eyes, eyebrows).
- **Which texture.** Each entry names its own texture. An entry with `GradientSet` / `GradientId` is tinted: the set
  and id are looked up in `Cosmetics/CharacterCreator/GradientSets.json`, which gives a gradient PNG (a ramp from
  dark to light, 256 wide, 208 of the 212 files 16 rows high and 4 of them 13). **The mapping from texture to ramp is inferred, not stated by the data or the plugin** (the
  plugin's source says nothing about gradients): every grey texel (red = green = blue) takes the colour of the ramp at
  its brightness, column 0 to 255, and texels that are not grey are painted colours and stay. It was inferred from the
  files (a brightness ramp and a texture that is grey where it is meant to be coloured by the set) and checked by eye
  against the game's icons: only 4 of the 99 icon models have a tinted attachment (`Skeleton_Pirate_Captain`,
  `_Gunner`, `_Striker` and `Zombie_Aberrant`); in the three skeletons the black hat and the red bandanas of the icons
  match the tinted render and not the grey one, and in `Zombie_Aberrant` the tinted piece is not visible. So 3
  icons confirm it; the whole-image colour score cannot see it (mean 0.352 tinted, 0.367 not).
  - **Which row.** The gradient files are not 16 identical rows: of the 212 files listed in `GradientSets.json`, 163
    have rows that differ from row 0 (by up to 12 levels in a channel) and 4 are 13 rows high. This crate reads row
    0, its own choice, since nothing says which row (or an average) the game uses; rows are not averaged. A
    gradient narrower or wider than 256 would be indexed in proportion, and none is.
  - **Which texels.** "Grey" is exact equality of red, green and blue, with no tolerance: a texel that is off by a
    level stays as painted. Of the 41 textures that get a gradient (39 attachment textures and the two player
    textures) 13 have such near-grey texels (red, green and blue within 4 levels of each other but not equal): 1,278
    in all, against 114,384 exactly grey ones. The most: `Santa_Jacket_Greyscale.png` 318 (of 6,368 opaque texels),
    `SantaHat_Greyscale_Texture.png` 229, `Santa_Greyscale.png` 197, the two player textures 135 each. They keep their
    own colour, which may show as speckles next to the tinted texels.
  - **Half a pair.** 8 attachment entries give `GradientId` without `GradientSet` or the reverse: three beards of
    `Warrior_Quest`, `PonyTail` and `Eyebrows_Medium` of `PlayerTestModel_G`, `Eyebrows_Medium` and `MediumCurly` of
    `NPC_Elf`, and `HeavyBoots_Single` of `NPC_Sound_Shoe` (the only one with a `GradientSet` and no `GradientId`). The missing half is not inferred: the model is worn with its
    texture as it is, and `AttachmentNote::tint_not_applied` says so (the same field says it when the pair names a
    gradient that `GradientSets.json` does not have, and `LoadReport::tint_not_applied` does for the entity's own
    gradient). `model` prints both.
- **The entity's own gradient** (`GradientSet` / `GradientId` next to `Texture` in the definition) tints the entity's
  texture **only where the data pairs the two**, which is how every other record with a gradient is written (a
  cosmetic's `GreyscaleTexture` and `GradientSet`, an attachment's `Texture` and `GradientSet`, in one object): when
  `Texture`, `GradientSet` and `GradientId` all come from the same definition file. `Player.json` gives all three. The
  gradient is in 164 entity models, almost all by inheriting it from the player, and nothing in the data, the
  plugin or the cosmetics files says which texture an inherited gradient tints: a child that gives its own `Texture`
  and does not restate the gradient breaks the pair. Result: 7 models are tinted (`Player`, `PlayerTestModel_G`,
  `PlayerTestModel_V`, `Temple_Mithril_Guard`, `NPC_Santa`, `Boy_Trail`, `Warrior_Quest`) and 157 are not, with the
  gradient reported in `LoadReport::tint_not_applied` and printed by `model`. In the earlier archive, where 138 were
  not, 137 of them had a texture painted in colour (the Trork, the skeletons, the Kweebecs...) and nothing to lose;
  the textures of the models added since were not looked at. **`NPC_Elf` is the one known to have a greyscale
  texture** (the player's, restated) and no restated gradient, so it stays grey. None of the 7 has an icon, so this
  rule is supported by the data's pairing only, not by the icons.
- **Names that repeat.** An attachment's node can have the name of a node that is already there (the body's, or
  an earlier attachment's): 682 nodes in 78 of the 196 models, listed in `AttachmentNote::name_collisions`. Nothing
  is renamed or merged, because neither the data nor the plugin defines what a repeated name means; a clip that
  names it drives every node of that name, as it does for the names that repeat inside one model file. Where a clip
  does name such a node, it moves both the body's and the attachment's: 12 of the 61 models that had such nodes in
  the earlier archive (`check-bridge` counts them).
- **How many.** 196 of the 502 entity models wear at least one attachment (772 attachments, 2,034 `isPiece` nodes
  merged into body nodes). Each attachment brings its own material and image.
- **Left out, and why** (all listed in `LoadReport::attachments_left_out`, which `model` prints):
  - `RandomAttachmentSets`: 219 sets ("one of Adult_Blue, Adult_Green, ... per instance", a weight on most
    options, `{}` for none); the earlier archive had 117 sets on 44 models. The data does not pick one, so none is
    worn.
  - the one `DefaultAttachments` entry with a `Weight` (`NPC_Santa`'s curly hair, 0.9): the data does not say what
    the weight means for a default.
  - 72 entries that add nothing. The split was taken on the earlier archive, which had 67: 58 (weapons held by
    projectile stand-ins and showcase mannequins) whose only pieces are `R-Attachment` (46), `Origin_Projectile` (11)
    or `L-Attachment` (1) with no node of that name in the body, and 9 whose pieces sit on bare pivots with an
    offset (above). The plugin shows an unmatched piece as a loose group; the data says no more.
  - More unmatched pieces inside worn attachments: 24 in the earlier archive, all of them the two anchors of the
    optional ear accessories (`R-Ear-EarAccessory`, `L-Ear-EarAccessory`) in `Ears1` on 12 models; they and what
    hangs below them are not added.
  - The player's *chosen* hair, clothes, armour and capes (`Cosmetics/CharacterCreator/*.json`, 590 parts
    for the player to pick from) and equipped armour items: no data says who wears what, so nothing is composed.
    The parts load as bare models as before. The same goes for items held in a hand (`R-Attachment`), which have
    no definition that names a wearer.
  - A piece's own shape is not drawn (none in the data has one).
  - An attachment whose numbers are not finite once built (a position that overflows, say) is taken back out whole
    and left out with the reason, so one bad attachment cannot fail the entity (none in the data).

`hytale-unpack model <entity> --no-attachments` writes the bare body; `Hytale::load_animated_with(id, false)` does the
same from code. Eight NPCs were also put next to their icons by eye, and the player (which has none) was checked
against the data (the face quad on the head box); see [Rendering checks](#rendering-checks).

## Checking the provider

`check-conformance` runs the bridge's conformance checker over what the provider returns, one asset at a time:
scale, orientation, winding, skins, materials, clip names and durations, scenes. Options are the checker's
(`--id` repeatable, `--filter`, `--kind`, `--limit`, `--compare-load`, `--allow`, `-v`, `--strict`; `--help`
lists them); put `--assets` before the subcommand. Exit status 1 means an asset has an error.

```sh
hytale-unpack check-conformance --filter Server/Models/Beast/ --limit 20   # 20 creatures (entity models)
hytale-unpack check-conformance --id Server/Models/Beast/Rat.json -v       # one creature, with the info findings
```

(`--kind character` would list the attachment models first: beards, hair and ears, which are bare pieces that
load as they are, not worn.)

On the install this was written against, every listed model, block and prefab loads, and no clip name repeats:
0 errors. A full run (`hytale-unpack check-conformance`, 16,157 assets, about 31 s, peak RSS 490 MB) ends with this
table of warnings, which come from the game's data or from what is left out, not from the loading:

| warning | count | assets | what it means here |
|---|---:|---:|---|
| `animation.zero_scale` | 1,848 | 245 | clips hide a node by scaling it to zero: the blink (`L-Eye`, eyelids) in nearly all of them |
| `orientation.feet_off_ground` | 700 | 700 | the lowest point is more than 0.3 m from the ground: attachment pieces modelled at head height (hair, beards, hats, eyes, ears) and a few flying creatures (bat, hawk, raven) |
| `animation.empty` | 529 | 529 | clips with no channels because they only move nodes the model lacks: bare attachment models (eyes, hair) loaded on their own, or another block's animation such as `Candle_Burn`, which a block model picks up from its folder |
| `geometry.degenerate_triangles` | 333 | 103 | triangles with no area: boxes of zero thickness in hair and costume pieces and a few bones |
| `scale.height_out_of_range` | 139 | 139 | under 0.2 m high: small pieces (eyebrows, shoes, gloves, a rattle) |
| `scene.empty` | 59 | 59 | prefabs whose cells are all `Empty` (they carve holes in terrain, e.g. `Klops_Basalt_Cave_001`) |
| `front.not_plus_z` | 79 | 75 | node names such as `Front`, `Nose` or `Eye` that point along +X or -X (36 of the assets are prefabs, i.e. block models inside them); the data does not say which way a block faces, so they are left as they are; `Zombie_Aberrant` wears big eyes (`L-Eye-Big`, `R-Eye-Big`), which the checker finds facing -X |
| `orientation.not_upright` | 37 | 37 | flat pieces (ears, earrings, eyebrows, bracers) that are wider than tall |
| `scale.too_small` | 4 | 4 | the two earring models and the two lip piercings |
| `geometry.no_vertices` | 6 | 6 | `Common/NPC/MISC/Empty.blockymodel` and five projectile or marker model definitions that have no shape, empty on purpose |

Counts are findings, assets are the assets with at least one (an asset can have several of one code).

## Rendering checks

`render/` has a three.js + Playwright script that renders an exported glTF headless in Chromium. It needs
[Node.js](https://nodejs.org) 20 or newer (tried with 24.16; `node -v` tells yours), and a browser for Playwright
to drive, which `playwright-core` does not download by itself (without it the script stops with "Executable doesn't
exist"):

```sh
cd render
npm install                          # playwright-core and three, into render/node_modules
npx playwright-core install chromium # the browser, about 580 MB in ~/Library/Caches/ms-playwright (once)
node shot.cjs out.png model.gltf "anim=Walk&frac=0.33&fit=1.0&dir=0.6,0.3,1" 800x700
```

(`CHROMIUM=/path/to/chrome` uses a browser you already have instead of the download.) The model is the `.gltf` that
`hytale-unpack model <id> -o <dir>` wrote, and the script prints what it drew (`{"tris":12,"nanim":0,...}`).
Used to check by eye (exported glTF files and renders are game content and are not in this repository):

- character: Trork (`Server/Models/Intelligent/Trork/Trork.json`) and the player;
- attachments: the player with and without its five attachments; eight NPCs (`Outlander_Hunter`,
  `Kweebec_Sproutling`, `Trork_Chieftain`, `Skeleton_Archer`, `Feran_Civilian`, `Goblin_Lobber`,
  `Skeleton_Sand_Ranger`, `Outlander_Priest`) side by side with the game's own icon of each: hair, armour, hats,
  tusks, eyes and colours agree; and `Trork_Chieftain` and `Outlander_Hunter` mid-walk, where the armour and hair
  stay on their bones. The icons are a reference by eye only (128 px, their camera is not known), and are game
  content like the renders;
- animation: Trork `Walk` and player `Run`, three frames each;
- block: `Bench_WorkBench`;
- building: `Encounter_Forest_Townhall_001` (4,092 cells, 43 block names) and a Kweebec tree house.

## Numbers

`hytale-unpack check` on the install above (release build, M-series Mac):

| | ok | failed |
|---|---:|---:|
| `.blockymodel` | 3,201 | 0 |
| `.blockyanim` | 7,123 | 0 |
| prefabs | 9,282 | 0 |

47,711 nodes, 529,731 keyframes, 22,735,704 block cells (43,692 fillers), 229,382 fluid cells, 6,192 entities.
Prefab versions: `version 8` with `blockIdVersion 11` in 9,276 and `blockIdVersion 8` in 6. Block `rotation` values seen: 1 to 19,
24 to 27, 32 to 35 and 48 to 51; under the `yaw + 4 * pitch + 16 * roll` reading the values from 16 up carry a roll, and
its direction is not verified (see [What is left out](#what-is-left-out)). 25 clips have a keyframe outside their
`duration` (noted, not an error). **Peak RSS 88 MB, about 5 s.**

`check-bridge --scenes 30` loads all 502 entity models with a model (79,357 clips built), all 3,201 bare models,
all 3,186 block items and all 9,282 prefabs as scenes (16.53 million instances), validating each: 0 failures.
Two block names in prefabs (`Barrier`, 41 cells, and `Spawn_Goblin_Initial_Breach_Marker`, 1 cell) are blocks the game
does not draw (`DrawType: Empty`), so they match no drawable block and are not placed. Peak RSS 460 MB (the 24 MB prefab
dominates), about 27 s. It also prints the attachment tally: 196 models wear 772 attachments (2,034 pieces merged); 130
models have entries left out (219 random sets, 1 weighted entry, 72 entries that add nothing), and counts the clips
skipped (0), the channels trimmed (2) and the channels left out of a kept clip (0).

## What is left out

- **Some attachments** (the rest is composed, see [Attachments](#attachments)): `RandomAttachmentSets` (219 sets) and
  the one weighted default entry, because the data gives no pick; entries that add nothing (72: held
  weapons with no node to attach to, and pieces on bare pivots with a shape offset); the entity gradient of the 157
  models whose texture the data does not pair with it; the cosmetics a player chooses and equipped armour, because no data says who
  wears what. Clips that animate the nodes of attachments that are not worn (`Hair-B`, `Cape1`, ...) are still
  reported as missing nodes.
- `shapeVisible` and `shapeUvOffset` keyframes (the bridge has no visibility or UV targets), `holdLastKeyframe`
  and looping, clip `Speed`/`Looping`/blending from the animation sets. Smooth rotations are spherical, not
  smoothed.
- Shading modes (`flat`, `standard`, `fullbright`, `reflective`) are read but not mapped; `unwrapMode` is ignored
  (every mode carries a layout); per-face `transparent` only chooses the material variant; `lockUVs` ignored.
- Biome tinting (grass and leaves are the greyscale textures), block randomness (`RandomRotation`, weighted
  textures: the first is used), `MinScale`/`MaxScale`, block animations (`CustomModelAnimation`), fluids,
  entities and block `components` in prefabs.
- Cube side textures read `North` as -Z and `South` as +Z; their UV orientation on top and bottom faces is the
  face's own, unrotated. Only 13 items give distinct side textures.
- Block `rotation`: the reading `yaw + 4 * pitch` is inferred from the values. **Yaw is verified** against real
  data (roofs climb towards -Z, -X, +Z, +X for 0 to 3, tested in `tests/game_data.rs`). The pitch and roll
  directions could not be checked (symmetric blocks only; roll values now occur in the data, 16 and up, but on blocks
  that were not checked against anything) and use the same
  right-handed sign; `bridge::ROTATION_SIGNS` flips them in one place if they prove wrong.
- The meaning of `filler` offsets is not decoded; only "does not draw again" is used.
- **Items with the same file name (known limitation).** A block is addressed by the file name of its item
  (`Rock_Stone`), which is what prefab cells and `Parent` references give, and one path is kept per name: a file
  under `Server/Item/Items/` wins, else the first in archive order. An item id (`Server/Item/**/X.json`) is reduced
  to `X` before it is loaded, so two item files with the same name load the same block, the one that path belongs
  to, and `list` decides whether either is drawable from that one's definition. In the CLI, `model <name>` takes an
  item of that name before an entity model of that name. Nothing is done about it yet.
- The server (`HytaleServer.jar`) is not touched.

## Changes after 0.4.0 (not yet released)

- The streaming reader of `Assets::with_reader`, which `check` and `prefab` read prefabs through, is bounded like
  `Assets::read`: an entry that claims more than 256 MiB is refused, and a read fails once more than that has
  actually come out. It had no bound before. The biggest entry in the install is 24 MB.
- `image::decode_png` refuses a PNG that would decode to more than 1 GiB of RGBA (16384 x 16384 pixels). Until now
  the only bound was a ratio to the length of the file, which lets a file of a few megabytes decode to many
  gigabytes. Every texture that a listed model, block or prefab uses is decoded in the full runs under
  [Numbers](#numbers) and [Checking the provider](#checking-the-provider), whose whole process peaks at 460 and
  490 MB, so none of them is near the limit; the sizes of the PNGs that no model refers to (which only a direct
  call reaches) were not measured.
- An interlaced PNG is decoded pass row by pass row and its frame is made once every row has been read, instead
  of reserving and zero-filling the frame the header declares before any data is decoded. The texels are the same.
- `check-bridge` exits with status 1 when anything failed; it used to print the failures and exit with 0. See
  "Exit status" under [Build and use](#build-and-use).
- `SceneReport` has a new field, `failed`: the blocks of a prefab that exist and did not load, with the cell count
  and the error of each. They used to be counted in `unresolved`, with the names that match no block and without
  their error. `prefab -o` prints them, and `check-bridge` counts such a scene as failed. Going by what
  [Numbers](#numbers) records for the install, no prefab there has one: the only two names that were in
  `unresolved` are blocks the game does not draw. `Defs::names_item` is new as well.
- A scene load parses its prefab once. It used to parse it twice, the first time only for the anchor, which a
  document may write after its blocks. The scene and its report are the same.
- `prefab` prints its fluid lines in a fixed order (most cells first, then by name) and `Defs::model_paths` returns
  the paths sorted; both came in the order of a hash map, different from run to run.
- A `GradientSets.json` that cannot be read or parsed is named as the reason a tint is not applied
  (`... could not be read: ...`); the reports used to say that the gradient "is not in" the file.
  `Defs::gradient_sets_error` is new.
- `check` and `check-bridge` leave the peak RSS out of their last line where it is not measured (Windows), instead
  of printing "peak RSS 0.0 MB".
- `image::tint` returns the texture untinted for a gradient whose data is shorter than its width declares, and a
  panic in a callback of `Assets::with_reader` no longer makes every later read of the archive panic.
- This file: the counts under [Attachments](#attachments) had stayed those of the earlier archive in places. They
  now agree with [Numbers](#numbers) and `tests/game_data.rs`, and what was not counted again says so. The text on
  `SHA256SUMS.sig` says who makes it (the release workflow does not).
- The note `check` gives for a model of more than 255 nodes names the limit as the Blockbench plugin's, which is
  where it comes from, not as the game's. No model of the install has that many (the largest has 239).

## Changes in 0.4.0

- The `bridge` feature (on by default) now uses rewrite-bridge 0.4; a program that also depends on rewrite-bridge
  has to ask for `"0.4"` so the build holds one copy.
- The provider reports failed clip reads and parse errors through `skipped_clips`, including the clip name,
  referenced path and reason.
- No public item was added or removed.
- Reading an `Assets.zip` entry is bounded by the bytes that actually come out, not by the size the archive claims for it.
- File names written into a glTF's buffer and image URIs are escaped, and exporting a prefab refuses path components
  that are special (such as `..`) instead of writing outside the output folder.
- A clip that a model refers to but that cannot be read or parsed is reported in the load report instead of being
  skipped silently.
- Asset counts, excluding the historical timings, were re-measured on game version 0.7.5 (build `4f7cd77ad`); the game has grown since the
  earlier figures (more models, clips, prefabs, sounds and textures), and the real-data tests expect the new counts.

## Legal

This repository publishes only code that reads files you already have: no game files, models, textures or
renders are included (the render scripts are ours; their output is game content and stays out). What the
official documents say, as read on 2026-10-23 (summarised, not legal advice):

- [EULA v2.3](https://hytale.com/eula) (effective 2026-01-13): the game is licensed, not sold, and Hypixel
  Studios Canada or its licensors own the game, art, audio and content (section 8.1). Mods, plugins, maps, skins
  and models may be created and distributed (3.1) and monetised under conditions, but you may not distribute the
  game or any part of it, including its files (3.2, 3.3), nor imply that a mod is official (3.2). Reverse
  engineering and decompiling are barred except as the law permits (4.1), with an interoperability carve-out that
  repeats the law's limits (4.2). "Hytale" may be used descriptively, not as a logo or endorsement (3.6).
- [Terms of Service v2.2](https://hytale.com/terms-of-service): the same reverse-engineering clause (4.2(a)),
  a bar on cheats, bots, hacks, exploits "or unauthorized third-party tools" (4.2(b), which does not define
  "unauthorized"), a bar on systematically collecting content from the Service to build collections (7.2(i), about
  the online service rather than local files), and a statement that mods are governed by the EULA (7.3).
- [Community Guidelines v1.0](https://hytale.com/community-guidelines) and
  [Server Operator Policies](https://hytale.com/server-policies): rules for servers and mods (no malware,
  respect others' IP).
- The studio's own [modding post](https://hytale.com/news/2025/11/hytale-modding-strategy-and-status) says
  modding is host-based, recommends Blockbench with its plugin for models and animations, and that the
  server is not obfuscated and can be decompiled until source is released.

Not found in these official pages: any rule that speaks to third-party tools that read the installed asset
files, or any fan-content or asset-use policy. This crate therefore ships no game data, claims no
affiliation, and leaves the legality of reading your own install to you.

## Licence

MIT or Apache-2.0, at your option ([LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE)).

[JannisX11/hytale-blockbench-plugin]: https://github.com/JannisX11/hytale-blockbench-plugin
