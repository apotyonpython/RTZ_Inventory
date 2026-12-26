# RTZ Inventory

> **[v0.4.3 is a pre-release](https://github.com/apotyonpython/RTZ_Inventory/releases/tag/v0.4.3).** This is a work in progress. Some features may be incomplete or may not work as expected.

Manage a 40-slot, 40 kg inventory in GTA 6 Story Mode. Press **Tab** to open your pockets, assign items to the five-slot hotbar and pick up dropped bags or weapons. Other scripts can use the same inventory screen for stashes, trunks and shops.

**Requires VISE 1.0.1 with the Luau plugin.** Use a backed-up Story Mode save. Inventory can change your character's weapons, ammo, health and armor.

## Try the pre-release with RTZ Mod Manager

The **Install** button and automatic updates only find stable releases. Use **Install from file** to test this build.

1. Close the game and launcher. Open [RTZ Mod Manager](https://github.com/apotyonpython/RTZ-Mod-Manager/releases/latest) and check that it points to your VISE folder.
2. Click **Check for updates** to refresh the catalog. In **Mod library**, open **⋯** beside **RTZ Inventory** and choose **GitHub releases**.
3. Download **RTZ-Inventory-v0.4.3-Manager.zip**. Return to **⋯ → Install from file**, select the ZIP and review the files.
4. Start Story Mode and press **Tab**. To pick up a nearby drop without compatible Target support, stand beside it with the inventory closed and press **G**.

The [manager package](https://github.com/apotyonpython/RTZ_Inventory/releases/download/v0.4.3/RTZ-Inventory-v0.4.3-Manager.zip) contains only Inventory scripts and images. It uses the built-in heading style when the custom font is absent. It leaves RTZ Target and PolyZones in place. Aiming at drops and trunk interactions depend on a compatible Target script. The PolyZones cursor plugin adds mouse dragging.

## Manual installation

The [full v0.4.3 ZIP](https://github.com/apotyonpython/RTZ_Inventory/releases/download/v0.4.3/RTZ-Inventory-v0.4.3.zip) includes the custom font, an enhanced Target script and detailed instructions in README.md. **This package replaces scripts/rtz_target.luau.** Use the manager package if RTZ Mod Manager manages Target or PolyZones. Choose one installation method.

For a manual install, close the game, back up the existing Target script outside the scripts folder, then merge the ZIP's scripts folder into the VISE folder containing vise.ini. Keep the backup in case you need to restore Target later.

## Controls

| Action | Default input |
| --- | --- |
| Open or close inventory | Tab or hold View/Share and press D-pad up |
| Select a slot | WASD or arrow keys |
| Move an item / use it | Enter / Space |
| Assign a hotbar slot while open or use it while closed | 1–5 |
| Split a stack | F, then arrow keys |
| Drop the selected item | G while open |
| Pick up a nearby drop | G while closed, or hold Left Alt and aim with compatible Target support |
| Close | Esc or Backspace |

Dropped bags and guns expire after **180 seconds** by default. Dropping a gun removes it from your character and loses its attachments. Set `drop_story_guns = false` in `scripts/lib/rtz_inv_config.luau` to protect story weapons.

Inventory data lives in `scripts/.data/rtz_inventory.json`. Back it up before changing installations. If Tab does nothing, check `vise.log` for `RTZ Inventory` or `rtz_inv` and verify the Luau plugin is installed.

## Release and testing

Use the ZIPs attached to [Releases](https://github.com/apotyonpython/RTZ_Inventory/releases) for the mod. GitHub's automatic source archives contain this installation guide. The v0.4.3 manager package passed catalog parsing, installation, disable, enable, reinstall and removal checks with RTZ Mod Manager HF3 in an isolated folder. Gameplay changes since v0.4.0 have only been tested offline.
