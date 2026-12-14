# PES Stadium Exporter — macOS

This is a macOS-compatible fork of the PES Stadium Exporter Blender addon.
The original addon bundles Windows binaries and assumes Windows-style file
paths everywhere, so this version runs those same binaries through
Mono/Wine and patches the addon's path handling so it actually works on
macOS, Apple Silicon included.

## Before you install the addon

Run through these steps in Terminal first.

### 1. Install Homebrew

Skip this if you already have it.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Install Mono

Lets Mac run `GzsTool.exe`, `FtexTools.exe`, and
`FoxTool.exe` - .NET/Mono assemblies rather than native
Windows binaries, no emulation needed.

```bash
brew install mono
```

### 3. Install CrossOver

```bash
brew install --cask crossover
```

Once it's installed, you're done — the addon automatically finds
CrossOver's bundled Wine binary on its own. Nothing else to configure.

### 4. Install the addon in Blender

Blender → Preferences → Add-ons → Install... → select the addon `.zip` →
enable it.

## What this fork adds

### Edit a single FMDL

No need for a second Blender with the old pes-fmdl addon: **File → Import → PES FMDL (.fmdl)** and
**File → Export → PES FMDL (.fmdl)** open and save one model on its own. The same two buttons,
**Import FMDL** and **Export FMDL**, sit in the addon's panel in the Scene tab.

* Import takes several files at once. When the `.fmdl` sits inside a stadium folder (for example
  unpacked from `Asset/model/bg/st009/#Win/st009.fpk`), its textures are found in that stadium's
  `sourceimages/.../#windx11` folders. An existing `.dds` is used as is; an `.ftex` is converted into
  Blender's temporary folder, so nothing is written into the stadium. For a model outside a stadium,
  set **Texture folder** in the import options.
* Export works with any part of an imported model selected, and starts at the file it came from.

### Borrowed textures no longer block an export

The stadium export used to stop with "Stadium ID doesn't match" whenever a texture came from another
stadium's folder, and even for shared folders like `common/standsFlag`, because any path containing
"st" counted. Now only real stadium IDs (`st` plus three digits) are looked at, nothing is blocked,
and textures borrowed from other stadiums are listed in the System Console, so you know which
stadiums need to be installed for them to show in-game.
