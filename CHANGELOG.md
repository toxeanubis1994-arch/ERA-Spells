# ERA Spells — release history

## 0.9.81

- **Tornado** uses the earlier animation again, from the first gust to the final burst.
- **Deep Freeze** now shatters as the target reacts to a melee hit. Ranged attacks keep their own animation. Tsunami continues across the battlefield while the ice breaks.
- **Heavenly Shield, Rampage and Confusion** now check level-based immunity against the actual spell level. Other immunities still apply.
- **Tsunami, Blizzard and Deep Freeze** now recognize cold immunity both in WoG without Amethyst and with the ResOunD version of Amethyst.

## 0.9.8

- **Storm is now Tornado.** Each cast places one moving vortex on a single hex. It deals more damage, pushes troops one hex and ends their turn. Nearby archers cannot shoot. At the limit, a new cast replaces your oldest vortex.
- Tornado has new icons and new animations for forming, spinning, moving and dispersing. Updated Invisibility and the Water Shield status icon. Revised the artwork for Survey, Tsunami, Cataclysm, Flame Spirit and Mobility across the relevant panels.
- The battle log now reports custom spell casts, damage absorbed by Water Shield and shield destruction. Status panels show the applied spell tier and remaining shield strength.
- Rampage is now a mind spell. Ice Dragon takes one fewer hit to destroy.
- Advanced Classes Mod adds Master and Grandmaster bonuses when enabled. Without ACM the standard ERA Spells rules apply.
- Choose which spells can appear randomly in Mage Guilds, Shrines, scrolls, pyramids and the Conflux Grail in `ToxData/spell_generation.ini`.

## 0.9.62

- Incineration now uses the same sound as the TOXEOS campaign build.
- Fixed immunity checks for custom offensive spells. A fully immune stack is no longer a valid target for a single-target spell such as Incineration or Deep Freeze. Partial resistance still works normally.
- Blizzard can be aimed at any playable hex, even an empty one or a hex occupied by an immune stack. Immune troops in the area take no damage and are not slowed.
- Cataclysm and Tsunami can be cast even when no stack can be affected. Each immune troop is skipped before damage or secondary effects.

## 0.9.61

- Strength is now called Water Shield. Updated its description, icons and sound. The new battle animation shows water curling around a shield bearing a seahorse.
- Redrew the Ice Dragon and Fury of the Elements icons in the spellbook, on scrolls, in the scenario window and on the status panel.
- Updated the crest and hit timing of Tsunami. Ice now shatters as the wave hits a frozen stack without interrupting the wave.

## 0.9.6

- Tsunami sweeps across the battlefield with a new wave crest. Each affected stack reacts as the wave reaches it.
- Blizzard now uses a 27-frame flurry of snow. Its area of effect is unchanged.
- Deep Freeze coats the target in pale frost from top to bottom. Surviving stacks stay still and keep their frozen colour during the initial hit. Shards fly off when the ice breaks.
- Incineration raises a pillar of fire at the target’s feet. The stack glows red, then surviving creatures turn to charcoal and regain their colour over 2.6 seconds. Updated the spell sound.
- Clarified Restoration’s description. It brings golems and machines back into the fight and does not affect elementals.

## 0.9.51

- Restored the Tsunami wave and impact timing from version 0.9.5.
- Reworked Incineration. The flame erupts at the target’s feet. Surviving stacks briefly glow like embers, then the charcoal tint fades over 2.6 seconds. Fixed cyan streaks around the fire and smoke.

## 0.9.5

- Reworked the Tsunami spell animation. A single wave sweeps across the battlefield from left to right. Each affected enemy stack takes damage as the wave reaches it.

## 0.9.4

- Storm is now a level 3 Air spell, with a 2% chance on the third floor of Mage Guilds. It can also appear at level 3 Shrines.
- Deep Freeze now immobilizes undead creatures, Titans, and other creatures immune to mind spells. Frozen stacks skip their turns and cannot retaliate against the hit that breaks the ice.

## 0.9.3

- Added Storm, a level 2 Air spell. It creates 1/2/3/4 vortices by Air Magic mastery for three rounds. Troops take damage when they enter a vortex, lose flight while inside and deal 25% less ranged damage. Costs 11 mana without Air Magic and 9 with it.
- Reworked Deep Freeze visuals. Frozen stacks turn dark blue and hold their idle pose until they thaw.
- Fixed adventure spell compatibility with Advanced Classes Mod (ACM) 1.11.

## 0.9.2

- Restores Survey, Mobility and Reinforcements with the expanded spell catalog. Supports the verified Advanced Classes Mod 1.11 placeholder.
- This version makes the adventure spell fix available through Update in Mod Browser. Restart the game after updating. Existing saves can be used.

## 0.9.1

- Restored Survey, Mobility and Reinforcements when Storm is in the spell catalog.
- Adventure spells also start with the verified Advanced Classes Mod 1.11 placeholder. Restart the game to apply the fix. Existing saves can be used.

- Storm creates a vortex on one empty hex with no or Basic Air Magic, two with Advanced and three with Expert.
- Damage per hex is 11 × Spell Power + 11 without Air Magic, or 12 × Spell Power plus 12, 24 or 60 at Basic, Advanced or Expert. Air Magic defenses apply.
- Storm costs 10 mana without Air Magic and 8 mana at each Air Magic mastery.

## 0.9.0

- Added Storm, a level 2 Air spell. Its vortices damage troops entering the affected hexes. It covers one hex with no mastery or Basic Air Magic, two with Advanced and three with Expert. The Basic damage bonus over Fire Wall increases from 5% to 10%.
- Deep Freeze now tints the frozen stack dark blue and holds its idle pose until the effect ends.
- Registered Storm in the Map Editor, random Mage Guild and Shrine generation, and GEM spell research.

## 0.8.1

- Fixed new spells missing from Mage Guild generation and GEM research after Reinforcements was added.
- Moved the Reinforcements selection hint inside the bottom status bar.

## 0.8

- Updated the release and mod browser metadata to version 0.8.

## 0.7.6

- Added **Reinforcements**, a level 3 Fire adventure spell. It transfers troops from the nearest owned town, or from a chosen owned town with Fire Magic. Each hero can cast it once per day for 20 / 18 / 16 / 14 mana.
- Verified the Vampirism fixes for area melee attacks and dragon breath. Healing uses only the health lost by the primary target.

## 0.7.5

- Fixed Vampirism healing for circular and cone-shaped melee attacks. Healing is calculated from the health actually lost by the selected primary target.

## 0.7.4

- Fixed the missing Flame Spirit, Ice Dragon and Earth Roots portraits: six PNG frames now use ERA's Data/Defs frame-override paths. The game's creature portrait banks are preserved.
- Mobility and Survey now use their expert record when another mod supplies a school mastery above expert, instead of silently rejecting the cast.
- Rejected adventure casts now record the reason in ToxAdventureSpells.log (runtime, hero/mastery, mana, daily limit or required victory).

## 0.7.3

- Fixed an invalid active-stack pointer access after Magog area shots, reported during quick battle (ToxeosBlizzard+0x4265).
- Added the same validation to Rampage attack handling and the visual anchor fallback. Existing spell mechanics, balance, artwork and the dragon-breath fix are preserved.
- Corrected the latest-update summary: this release adds no spells. No shared game DLL replacement is required.

## 0.7.2

- Fixed the dragon-breath crash when an attack hits two stacks. The fix is included in ERA Spells; no replacement of patcher_x86.dll or other mods is needed.
- Updated all four custom spell icon banks from the current story artwork, including Incineration and larger Vampirism/status icons; corrected native icon packing.
- Strength now absorbs17 × Spell Power +10/10/20/45 damage, matching the story mod.
- Removed bundled creature portrait banks and their source folders. Only the six required summon portrait PNG overrides remain; the game supplies its own creature banks and ordering.

## 0.7.1

- Restored the six author-provided screenshots; removed the unrequested icon demonstration.
- Survey, Mobility, Strength and Vampirism popup titles now show Basic/Advanced/Expert mastery; spellbook names stay unchanged.
- Simplified Confusion and Invisibility duration text; removed Confusion's repeated single-target sentence.

- Replaced Vampirism artwork with the approved bat in the spellbook, spell scroll, combat status icon, and adventure scroll (SpellBon.def).
- Synchronized all four formats between the story profile and both standalone installations. Spell mechanics are unchanged.

## 0.7

- Added four spells: **Survey**, **Mobility**, **Strength**, and **Vampirism**; the catalog now contains 23 custom spells (IDs 81–103).
- Survey reveals a chosen area until the owner's next turn. Ordinary exploration remains visible. Mobility grants 300 movement points; a hero must win a battle before casting it again that day.
- Strength is a Water spell lasting 3 rounds. Its independent shield formula is 9 × Spell Power + 9/9/18/27.
- Vampirism drains 15/20/25/30% damage and reduces maximum Health by 25/20/15/10%, according to Fire Magic mastery. Cure removes it. Successful healing now plays the native Vampire Lord life-drain animation and sound on the attacker.
- Fury of the Elements uses its own formula: floor(97.5 × Spell Power +130/130/260/390). It does not read Implosion's parameters.
- Summon Phoenix is now **Summon Flame Spirit**; the creature itself is named **Flame Spirit**. The description explains the army contribution to its stats and mana scaling from hero level 20; the redundant base-cost sentence was removed.
- Updated the author's Vampirism book/scroll/status artwork and Survey scroll. Included the approved Survey status portrait with the thumb in front of the telescope and fingers behind it.
- Installed the author's selected Mobility scroll.
- Updated private spell sounds, including Strength's selected Magic Shell sound, and Incineration's small icon.
- Fixed the GEM right-click description path for IDs 100–103 without modifying GEM files. Improved custom status-icon compatibility with RK/Amethyst.
- Successful Counterstrike and Confusion applications cancel each other. Corrected a combat-hook overlap affecting Vampirism and quick battle.
- Shortened spell descriptions, clarified war-machine exclusions and Deep Freeze's 200/150/50% modifiers, and removed excessive popup spacing. Deep Freeze's damage and duration now share one compact value block.
- Added a read-only **spell-restrictions API v1**, C++ header and example for third-party object/spell generators in Developers/SpellIntegration.
- Updated screenshots with the author's current game captures.

Validation: 44,239 standalone callback checks, 44,132 story callback checks, 474 codec/state checks, 23 editor IDs, 129 EN/RU text keys, native resource lookup and package/resource hashes. The Survey miniature is approved by the author. The new drain presentation still needs an in-game check. Full ACM Master/Grandmaster mechanics and exhaustive replay/campaign/mod-combination testing remain outside this release's validation scope.

## 0.6 Beta

- Fixed custom buff/debuff icons in the creature window when Amethyst is installed. Standard spell icons remain unchanged.
- Fixed native physical-effect activation after loading an adventure save and entering battle with no saved timed effects. Heavenly Shield and status icons were checked in Complete with TUM/Amethyst and JS enabled.
- Fixed the initialization conflict with JS InstantAnim that could prevent native buffs and summons from loading.
- Updated native event registration for campaigns and round effects.
- Unified the live spell table used by ERA spell parameters and descriptions, addressing ACM tooltip updates. Full ACM Master/Grandmaster and campaign gameplay testing is still pending; this release does not add new Master/Grandmaster spell mechanics.
- Included Toxeos' new Invisibility animation: the supplied DEF resources and all 15 PNG frames.
- Shortened the Mod Browser description; older release notes now live in separate changelog files.

Validation: the author confirmed the current build works with Amethyst. The Complete test profile includes TUM, JS main module and GEM. Runtime logs record Heavenly Shield absorbing 9 and 6 damage and custom Shield/Dragon Wrath/Invisibility icon selection. Automated checks cover hook chaining, saved-state activation, spell-table access, acquisition and package integrity. This is not a claim that every combination of mods or every campaign has been tested.

## 0.5

- Removed the runtime ERM command/array update path associated with the map-loading crash.
- GEM research now reads the native spell availability table and the correct spell range. GEM files do not need modification; GEM is optional.
- Added custom-spell learning through the Conflux Grail, respecting map bans and the hero's Wisdom. Learned spells remain available after leaving the town.
- Added temporary custom spells from equipped elemental tomes. Removing a tome removes its temporary spells, while previously learned spells remain.
- Corrected small spell/status icons and restored original spell icons instead of replacing them with custom artwork.
- Included the current Desktop build, preserving its balance, English/Russian localization and map-editor support.

Validation: build, callback checks, executable signatures and package integrity checked. The latest changes have NOT yet been verified in a running game. To check the new GEM research catalog, start a new game on an existing map; research arrays already stored in old saves are not rebuilt. Maps do not need to be recreated.

Updating manually: replace the old **ERA Spells** folder with this version rather than merging files; obsolete icon overrides must be removed. Keep any personal configuration files separately if you want to retain customized settings.

## 0.4 beta

Fixes a division-by-zero crash during random map generation. The summon-only creatures (Phoenix 122, Ice Dragon 124 and Earth Bonds 126) are now excluded from both single-creature and multi-creature dwelling generator pools. Combat mechanics, resources and Spell IDs are unchanged.

The fix was checked with compiled callback tests and executable-byte validation on both ERA installations. The game was not launched for this update; a fresh random-map generation still needs in-game verification.

