### What is Auto Harvest SE?

Auto Harvest SE is a mod for Skyrim Special Edition that automates the busy-work of sifting through loose and container loot, gathering only the stuff you are interested in. This leaves more time for the fun parts: admiring the scenery, killing stuff, figuring out what mods to include in your next load order.

In addition to the looting features, the mod implements quality-of-life improvements for various things that annoyed me about the process of loot management.

### Features
* gather nearby loot
  * stuff that is sitting around loose
  * items in a container such as Chest, Barrel, the still-warm bodies of those Bandits you just killed
  * 'harvestables' - flowers, plants and crops
  * 'critters' - no more chasing Butterflies into a wolf pack by mistake, or drowning trying to catch that pesky Salmon
  * ore veins and geodes - be in and out of [Kolskeggr Mine](https://en.uesp.net/wiki/Skyrim:Kolskeggr_Mine) inside 30 seconds, Forsworn permitting
* prioritized, color-coded highlighting of lootable items, whether manual or automatic
  * Boss containers - ignore/loot/glow (flames)
  * Quest items - ignore/loot/glow (indigo); any quest item/only the quest target
  * Locked containers - ignore/loot/glow (red)
  * Enchanted items - ignore/glow (blue)
  * your 'personal property' - ignore/loot/glow (green)
    * including by virtue of faction affiliation
    * can be over-generous if auto-looted, distracting if glowed
  * play animation or brief glow (white) when a nearby container or stiff is auto-looted
    * includes a short delay to avoid spoiling your [Violens](https://www.nexusmods.com/skyrimspecialedition/mods/668) experience
  * for manual-only loot verbs, print 'it's nearby' message e.g. [Legacy of the Dragonborn](https://www.nexusmods.com/skyrimspecialedition/mods/11802) Dig Sites
* minimizes manual configuration of items and categories
  * walks the loaded objects during startup to taxonomize
  * no lists to be updated every time you add a mod that includes new items
* law-abiding citizen or utter scofflaw?
  * crimes allowed or prevented, during or out of sneak
* quality of life improvements
  * never loot while in Player House
  * disable looting during combat
  * disable looting while weapon unsheathed
  * disable looting while magically concealed (invisible, ethereal)
  * unencumbered in player home : no more 'slow walking' from your crafting materials chest or pack-horse follower to your Workbench
  * unencumbered in combat : don't suddenly stop moving when you auto-loot the third bandit out of five
  * unencumbered while weapon drawn : run entire dungeons without stopping, just be being in a combat-ready stance
* fully configurable via MCM including load and save of INI file settings
  * loot radius, in feet from Player Character
  * loot interval, in seconds
  * always loot, or loot respecting Value/Weight
  * Value/Weight can be set per category and via a global default
  * notification of looting per category
  * limit on items mined at one pass prevents infinite mining of Clay, Quarried Stone from overly-generous sources
  * configurable hotkeys
    * pause/unpause looting
    * add item to UserList of lootables
    * exclude item from looting
* selected mod support
  * [Complete Alchemy and Cookery Overhaul](https://www.nexusmods.com/skyrimspecialedition/mods/19924) ore veins auto-mined
  * [Immersive Armors](https://www.nexusmods.com/skyrimspecialedition/mods/3479) 'all the armor' chest at the Skyforge not auto-looted

### Acknowledgements
[towawot](https://forums.nexusmods.com/index.php?/user/3138394-towawot/) for permission to update this marvelous mod and upload to the existing [Nexus page](https://www.nexusmods.com/skyrimspecialedition/mods/17622).

[Ryan McKenzie](https://github.com/Ryan-rsm-McKenzie) for [CommonLibSSE](https://github.com/Ryan-rsm-McKenzie/CommonLibSSE), without which this would have been impossible on a non-geological timeline.

[Bethesda Softworks](https://bethesdagamestudios.com/) for making the game.
