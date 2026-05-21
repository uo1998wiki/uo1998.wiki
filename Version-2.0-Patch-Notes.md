# UO: 1998 — Version 2.0 Test Center Announcement

---

## Announcement

UO: 1998 has always had one goal to be a faithful May 1998 server. We've been working toward that for a long time, using the UO Demo as our primary reference for countless systems, and we've gotten close. But "close" isn't the same as *exact*. OUO is a project released by Draxinar, which provides us exact, byte-for-byte C code showing how a May 1998 Ultima Online server actually operated. Now we have the ability to become a complete, faithful replica of a May 1998 server. With that we are announcing Version 2.0.

**These changes are now live on Test Center. We'll be running Test Center for 2–3 weeks before going live.**

The change list below is substantial, so we've compiled it into proper patch notes. The short version: nearly every major system on the server has been rewritten or rebuilt directly from the May 1998 source code.

---

### How we got here

With AI tooling, we were able to take the OUO May 1998 C99 source and systematically convert it into C# running on RunUO (a modern .NET 8 framework) while preserving the exact same mechanics. The old server ran on legacy .NET Framework; we've now migrated to .NET 8, which means the server is faster, more stable, and provides the modern language conventions to make it easier to do development.

The methodology is what makes us confident in this release. We built a **cross-binary test harness** that runs scenarios against both UO: 1998 and the May 1998 binary simultaneously, then compares their output event-by-event. Both outputs are required to match, so we know our C# port is behaviorally identical to the original C code.

We currently have **over 3,100 automated tests** across four test suites covering skills, loot, combat, NPC behavior, the crime system, guard AI, the region engine, line of sight, and more. The majority of these are pinned to OUO output directly, ensuring that what you're playing is the exact same thing to playing a May 1998 server.

---

### Special Thanks

- A huge thank you to Draxinar and the OUO decompilation project. We began our own UO Demo decompilation effort in March 2026, recognizing that the work Derrick and Batlin started at uo98.org in 2009-2012 could move dramatically faster with AI tooling. When OUO dropped with the full OSI May 1998 source, it changed the trajectory of UO: 1998 entirely. Releasing actual OSI May 1998 source code to the community is incredible, and thank you for that.
- Thank you to @Sage, who has contributed to the decompilation effort and done remarkable work getting era-accurate Assistants running on UO:1998. And a special thank you to @Rade for the incredibly having a copy of UOAssist version 1.25.36b dated December 26, 1998.

---

### Open Source

- We will be open sourcing UO:1998 as a faithful C# .NET 8 port of OUO and at a future date. There is still some work required to separate the "Production" related things specific to UO:1998 before releasing it to Github.

---

# Version 2.0 Patch Notes

*Test Center Build — May 2026*

---

## Skills System — Complete Rewrite

The skills system has been rebuilt from the ground up, ported directly from the May 1998 source.

- **New skill engine** — The UO Demo skill engine (use counts, gain rolls, focus/atrophy) is now running natively. Skill/stat gain and loss now match OSI source code exactly.
- **Skill focus and atrophy** — Skills you use rise; skills you neglect fall. The exact May 1998 formula is in place.
- **46-skill ruleset enforced** — All skills that existed in May 1998 are present and functional to how they were in May 1998.

The following skills have been individually ported and pinned to May 1998 behavior with cross-binary tests:

**Combat & Magic:** Magery, Resisting Spells, Anatomy, Arms Lore, Evaluate Intelligence, Detect Hidden, Hiding, Poisoning, Provocation, Peacemaking

**Crafting:** Blacksmithy, Bowcraft/Fletching, Carpentry, Tinkering, Alchemy, Tailoring, Inscription

**Gathering:** Mining, Lumberjacking, Fishing

**Animal Skills:** Animal Taming, Animal Lore, Herding, Veterinary

**Other:** Begging, Musicianship, Snooping, Camping, Stealing, Tracking, Lockpicking, Enticement, Healing, Item Identification, Forensic Evaluation, Taste Identification, Spirit Speaking, Cartography

---

## NPC Conversation System — New

We previously had the basics in place. Now now NPCs now have a fully ported conversation engine based on the UO:Demo `human.m` script. This is a major change to how NPCs feel and behave.

- **Greeting system** — NPCs will greet you when you approach them within range, just as they did in 1998.
- **Personal space** — NPCs react when you stand too close or in their way.
- **Keyword speech recognition** — NPCs understand keywords in your speech and respond contextually.
- **Location queries** — Ask an NPC "where is the healer?" and they'll point you in the right direction, based on the actual May 1998 location data.
- **Skill training** — NPCs can train you in their associated skills, with the correct May 1998 eligibility and cost logic.
- **Rumor/hint system** — NPCs share contextual rumors about the world.
- **NPC memory** — NPCs remember who they've recently spoken to and recognize famous (or infamous) players.
- **Murder witness** — NPCs who witness a killing will recognize a murderer if you speak to them.
- **Resource needs** — Merchant-type NPCs will request crafting materials from players, with the corresponding gift/reward flow.
- **Farewell behavior** — NPCs respond when you say goodbye.
- **Bark vs. reply** — The engine correctly distinguishes unprompted barks from direct speech replies.

---

## Crime & Guard System — Complete Rewrite

The criminal and guard system has been rebuilt from May 1998 source.

- **Criminal action system** — Attacking players, stealing, and other crimes now follow the exact May 1998 criminal flagging logic.
- **Witness pipeline** — Player crimes are witnessed by nearby NPCs and players using the May 1998 witness rules.
- **Guard spawning** — Guards spawn in response to crimes using the May 1998 spawn logic, with correct male/female 50/50 template selection.
- **Guard AI** — Guards patrol, return to post, recognize criminals and murderers on sight, and execute murderers. All behavior ported from May 1998 guard scripts.
- **Guard templates** — City guards and warrior guards now use the correct May 1998 stat/skill templates.
- **Guard bark formatting** — Guard speech (warnings, execution barks, reputation-scaled lines) matches May 1998 output exactly.

---

## Bounty System — Ported from May 1998

- **Bounty board** — Players can post bounties on murderers. The full bounty board UI and interaction flow is ported from May 1998.
- **Bounty claiming** — Guards accept player heads in exchange for bounty rewards, via the May 1998 `bountyclaim.m` flow.
- **Bounty info carrier** — The bounty information carrier NPC flow is implemented.
- **PK post (Recent Killings bulletin board)** — After a murder, a post automatically appears on town bulletin boards.
- **Murderer death penalty** — On death, murderers suffer stat/skill penalties per the May 1998 `bountymark.death` trigger.

---

## Loot System — Complete Rewrite

The loot system has been rebuilt from the May 1998 `magic_factory` source.

- **Magic item generation** — Magic items are now generated using the exact May 1998 seeded algorithm. Magic item quality, name, and properties match the original game.
- **Magic item names** — Item naming now mirrors the UO Demo format exactly (e.g., "a sword of ruin" rather than modern naming conventions).
- **Creature loot packs** — All creature loot tables have been migrated to the May 1998 template system. Dragons, elementals, daemons, undead, humanoids, animals, and miscellaneous monsters all use May 1998-sourced loot packs.
- **Creature equipment** — Humanoid creatures equip gear using the May 1998 template equip system. Non-human creatures use the May 1998 `nonhumaneq.m` logic.

---

## Combat — Swing Timer Rewrite

The melee combat swing timer has been rebuilt from May 1998 source.

- **Swing phase machine** — Combat now follows the May 1998 three-phase swing loop: preparation → animation → damage.
- **Swing delay formula** — Swing timing is calculated using the exact May 1998 formula, pinned to cross-binary fixture tests.
- **Reset swing state** — Weapon swaps and other interrupts reset the swing state correctly per May 1998.
- **Ranged combat** — Arrows and bolts now stick in targets per May 1998 behavior, and the no-ammo failure path is correct.

---

## World & Region System — Rewrite

- **Region engine** — A new region engine ported from May 1998 handles dungeon detection, guard zone assignment, stuck menu policy, and region-tagged NPC data.
- **Line of sight** — The LOS algorithm has been rebuilt to match the May 1998 source exactly, including all edge cases around walls, tiles, and Z-level checks.
- **Ambient music** — Region-based music transitions match May 1998.
- **Dungeon light** — Dungeon lighting follows the May 1998 global light override system.
- **Spawn system** — Creature and camp spawning uses the May 1998 resource budget system, including equipment budget calculations for spawned creatures.
- **Moongates** — Moongate travel uses the May 1998 portal dispatch logic.
- **Portcullis** — Portcullis mechanics ported faithfully from May 1998 `portcullis.m`.
- **Escort system** — Escort NPCs and the escort destination table are built from May 1998 region data.
- **Prisoner system** — NPC prisoner release and escort flow ported from May 1998.

---

## Item Behavior — Single-Click Names

The single-click item name display system has been completely rebuilt.

- **Item labels** — Every item type's single-click label now matches the May 1998 output.
- **Magic weapon and armor names** — Single-click names on magic items display in the correct 1998 format.
- **Clothing, containers, deeds, signs, boats** — All item categories were audited and migrated.
- **Corpse and guildstone names** — These now display correctly.

---

## Networking & Client

- **Client 1.25.32 support** — The server now supports the era-correct 1.25.32 client.
- **Drop Item Approved packet (0x29)** — The server now sends the drop acknowledgment packet at the correct point in item drop processing. Thanks @Sage
- **Creature animations** — Creature action animations are now sent correctly for the 1.25.x client version range.

---

## Miscellaneous

- **Hunger system** — Player hunger is now tracked and affects gameplay per May 1998 rules.
- **Bulletin boards** — Town bulletin boards are functional. Posts persist. Guards post kill notices automatically.
- **Ambient music** — Region-based music transitions match May 1998.
- **Test Center mode** — Test Center is enabled on this build. Character creation is open with full skill selection.

---

*UO: 1998 is a volunteer project. There will be bugs. Please report what you find. We'll be monitoring Test Center closely over the next 2–3 weeks before the live launch.*
