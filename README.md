# Banjo-Kazooie ReCaged

**Tap F4 to switch between original and ReCaged graphics while playing.**

Four Nicolas Cage expressions across Spiral Mountain and beyond. Banjo and Kazooie get custom 3D heads, and the original cursed face wrap is still an option.

**Private beta · v0.6.0 · Windows x64 · 198 MB**

## Installation

Set up [Banjo: Recompiled](https://github.com/BanjoRecomp/BanjoRecomp/releases) with your own US 1.0 ROM. Testing used version 1.0.2 of the port.

1. In the launcher, choose **Mods → Open Mods Folder**. Keep that folder open and close the game.
2. Download **Banjo-Kazooie-ReCaged-v0.6.0-Windows.zip** from [Releases](../../releases). Extract its contents directly into the mods folder. You should see `Banjo-Kazooie-ReCaged.nrm` and `ReCagedLive.dll` side by side. Installing the NRM alone will fail.
3. Run **Enable-F4.cmd** once with both games closed. It backs up the adjacent `graphics.json` before enabling developer shortcuts. For manual setup, set `"developer_mode": true` in that file instead. This also enables RT64's other developer shortcuts, including F1 for the inspector.
4. Restart the launcher, enable **Banjo-Kazooie: ReCaged** in Mods, and start playing. Tap **F4** with the game focused. The first press restores original graphics. Press again to bring back ReCaged. The game starts in ReCaged mode each session.

**Upgrading from an early build?** Close the game first. Move the old `banjo_cage.nrm` out of the mods folder. Disable Fast Demo Reel for normal play. Keep a backup if you want to roll back. Replace any earlier copy of `Banjo-Kazooie-ReCaged.nrm` too.

F4 controls all RT64 texture packs. Disable other visual mods for a clean comparison. Use the dedicated F4 key or Fn+F4 on media keyboards. Avoid Alt+F4, which closes the game. If F4 does nothing, check developer_mode with the game closed and restart. To undo setup, remove both mod files and restore your previous developer_mode value.

## Settings

Change these in the mod menu and restart the game.

- **Head style** switches between Custom Cage and Cursed wrap.
- **Cage portrait variety** rotates through four expressions. Turn it off to use one portrait.
- **Cage scenery and props** and **Cage on untextured surfaces** control environmental coverage.
- **HD Cage textures** enables the high-resolution texture pack.
- **Skip opening cutscene** is off by default on a fresh install.

## Troubleshooting

If the mod is missing, confirm you installed the file for Banjo-Kazooie and restart the launcher. If graphics look wrong, try disabling other texture and character mods. Tap F4 to compare in place. To unload the mod entirely, disable it and restart.

Some textures stretch on curved surfaces. Some models and transformations retain their original geometry. Testing covered startup and selected scenes. Full playthrough testing is still pending.

Report issues with the game area, port version and steps to reproduce. Please leave ROMs and game files out of reports.

[Release notes](CHANGELOG.md) · [SHA-256 checksum](SHA256SUMS.txt)

Unofficial fan parody using AI-generated portraits. No affiliation with or endorsement by Nicolas Cage, Rare, Nintendo or Microsoft. No ROM, game executable or soundtrack included.
