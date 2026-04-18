# Monkey Project - Unity Roguelike

## Project Overview
A Unity C# roguelike/dungeon crawler featuring 4 playable classes, turn-based combat, weapon crafting, and world exploration across 18 biomes. All scripts are in `Assets/Scripts/` (90 total .cs files).

## Architecture

### Core Systems
- **`Core/GameState.cs`** (1017 lines) — Singleton (DDOL), central hub for all player state. Contains: HP/ATK/SPD stats, XP/level, gold, potions, equipped weapon/armor/item, owned inventory, boss/traversal tracking, shop state. All UI listens to its static events.
- **`Core/BattleAutoRunner.cs`** (1333 lines) — Runs automated turn-based battles. Reads from `GameState`, applies weapon effects, handles status conditions, triggers victory/defeat.

### Data Layer (Static Databases)
| File | Pattern | Contents |
|---|---|---|
| `Data/WeaponDatabase.cs` | Static dict | 18 weapons; access via `TryGet` only (no public `All` dict) |
| `Data/ArmorDatabase.cs` | Static dict | 18 armor pieces; `Rarity` enum is nested inside the class; has public `All` dict |
| `Data/ItemDatabase.cs` | Static dict | 8 consumables (bananas, potions, peels) |
| `Data/EnemyDatabase.cs` | ScriptableObject | Enemy stats, portraits, rewards; `GetNonBossIdsByBiome(BiomeType)` filters by `allowedBiomes[]` (empty = all biomes) |
| `Data/WeaponEffect.cs` | Enum | 50+ effect types |
| `Data/WeaponEffectCatalog.cs` | Static dict | Effect tier descriptions + smith caps per effect |
| `Data/WeaponEffectDefinition.cs` | Class | Per-effect definition; `maxSmithTier` is `int` |
| `Data/ArmorEffect.cs` | Enum | Armor effect types |
| `Data/ArmorEffectCatalog.cs` | Static dict | Armor effect tier descriptions |
| `Data/ArmorEffectDefinition.cs` | Class | Per-armor-effect definition |
| `Data/BiomeType.cs` | Enum | 18 biomes (Tavern, Plains, Forest, … DriedLake) |
| `Data/BiomeDatabase.cs` | Static dict | `BiomeDef` per biome: displayName, mapColor, ambientMusicId, encounterWeightOverrides |
| `Data/WorldPathSegment.cs` | ScriptableObject | 9 `WorldNodeDef` nodes + `nextSegmentIds[]` + `mapPosition` + `isUnlockedByDefault`; place in `Resources/Data/Segments/` |
| `Data/WorldNodeDef.cs` | Serializable struct | biome + locationName per node |
| `Data/NodeEventType.cs` | Enum | Unvisited, Fight, Chance, Shop, Boss |
| `Data/EncounterType.cs` | Enum | 8 types: Chest, Tree, Lake, RuinedAbbey, PaganShrine, TrollEncampment, AbandonedForge, MonkeyTroop |
| `Data/EncounterDatabase.cs` | Static dict | `RollRandom(BiomeType)` filters by `allowedBiomes[]` + weight overrides from BiomeDatabase |

Access pattern: `WeaponDatabase.TryGet(id, out def)` — same for Armor/Item. `ArmorDatabase.All` for full armor dict.

### Singletons (all DDOL)
- `GameState.Instance` — player state
- `MusicPlayer.Instance` — audio (loads from `Resources/Audio/`)
- `DamageNumberService.Instance` — damage popup spawner (note: BattleAutoRunner also has its own inline FadeAndRise coroutine; DamageNumberService is underused)

### World Path Systems (static, non-DDOL)
- `Systems/WorldPathDatabase.cs` — lazy-loads all `WorldPathSegment` assets from `Resources/Data/Segments/`; cached by `segmentId`
- `Systems/MetaSave.cs` — PlayerPrefs+JsonUtility persistence; tracks `unlockedSegmentIds` + `visitedSegmentIds` across runs
  - Methods: `Load()`, `UnlockSegment(id)`, `MarkVisited(id)`, `IsSegmentUnlocked(id)`, `IsSegmentVisited(id)`, `ResetAll()`
  - Auto-unlocks segments with `isUnlockedByDefault=true` on first `Load()`
- `Systems/StatusArtResolver.cs` — art resolver for status effect icons

### Events (on GameState, all static Action<T>)
```csharp
OnWeaponChanged(string id)
OnGoldChanged(int gold)
OnXPChanged(int xp, int level)                   // ⚠️ second arg is LEVEL not maxXp
OnStatsChanged()
OnBattlesBeatenChanged(int count)
OnEquipChanged(string equipId)
OnArmorChanged(string armorId)
OnTraversalsTillBossChanged(int remaining)
OnBattlesTillBossChanged(int remaining)
OnPotionsChanged(int count)
OnClassAdvanced()
OnClassChanged()
OnInventoryChanged()
OnLocationChanged(BiomeType biome, string locationName)  // fires on each traversal step
OnBranchPointReached(WorldPathSegment segment)           // fires after boss when 2+ paths available
```

### World Path Properties (on GameState)
```csharp
CurrentSegmentId              // string, defaults to "plains_start"
CurrentNodeIndexInSegment     // int, -1=Tavern/pre-segment, 0–8=in segment
CurrentBiome                  // computed BiomeType from current node
CurrentLocationName           // computed string from current node
CurrentSegmentNodeEvents      // NodeEventType[] for the 9 nodes (seeded on EnterSegment)

EnterSegment(segmentId)       // resets index to -1, marks visited in MetaSave, seeds events, fires OnLocationChanged
AdvanceNodeInSegment()        // increments node index, fires OnLocationChanged
CompleteBoss()                // unlocks nextSegmentIds in MetaSave; fires OnBranchPointReached if 2+
```

## Game Flow
```
CharacterSelect → TraversalScene → EnemySelectOverlay → BattleScene
                       ↑         ↘ ChestScene / ChanceEncounter     ↓
                       └─────────────── Victory (XP/Gold) ──────────┘
                  Every 9 traversal steps → BossEncounter (TraversalsPerBoss = 9)
                  After boss: WorldMap shows branch choice → player picks next WorldPathSegment
```

### World Path / Biome Flow
- Each `WorldPathSegment` has **9 nodes**, each node has its own `BiomeType` and `locationName`
- Biome changes **per node step** within a segment (not per segment)
- `GameState.CurrentBiome` is computed from the current node index inside the current segment

```
GameState.Awake()
  └─ WorldPathDatabase.Initialize()  (loads Resources/Data/Segments/*.asset)
  └─ MetaSave.Load()                 (reads PlayerPrefs; auto-unlocks isUnlockedByDefault segments)
  └─ EnterSegment("plains_start")    (seeds 9 node events, fires OnLocationChanged)

Each traversal step:
  └─ AdvanceNodeInSegment() → CurrentBiome/LocationName update, OnLocationChanged fires
  └─ NodeEventType at current index determines: Fight / Chance / Shop / Boss

After boss clear:
  └─ CompleteBoss() → MetaSave.UnlockSegment(nextSegmentIds[])
  └─ OnBranchPointReached fires → MapOverlayUI shows WorldMap tab for branch selection
  └─ Player picks segment → EnterSegment(chosenId) → resets to node 0
```

## Classes & Combat
| Class | Advanced (Lv5+) | Mechanic |
|---|---|---|
| Fighter | Battlemaster | `fighterFlatBonus=2` always; Battlemaster: `AdvanceClass()` adds +3 ATK permanently, +3 more flat per hit in battle (total +5 flat/hit for Battlemaster) |
| Rogue | Assassin | 25% crit native, can Poison/Bleed; Assassin adds 25% second-hit chance |
| Mage | Wizard | Spell rotation Fire→Ice→Sleep; Wizard uses Lightning→Poison→Polymorph |
| Paladin | Hero | -1 dmg reduction; Hero adds 20% dodge passive |

**Class advancement:** Sets `PendingClassAdvance` at Lv5+. `ClassAdvancePrompt.cs` handles UI confirmation. Permanent once applied via `AdvanceClass()`.

> ⚠️ **Legacy path**: `ConfirmClassAdvance(name)` also exists in GameState but appears unused. `AdvanceClass()` is the active path called by ClassAdvancePrompt.

## Weapon System (Instance-Based)

### Active System (current)
- `OwnedWeaponInstances` — list of `WeaponInstanceEntry` objects
- Instance ID format: `w_SwordName_0001`
- Weapons have **base effects** (inherent) + **smith-slot effects** (player-added, 1–5 slots by rarity)
- Auto-merge in smithing: two identical effect+tier → upgrade to tier+1
- T4 effects are **native-only** (weapon must have base effect); smithing caps per effect (see `WeaponEffectCatalog`)
- Some effects go to T5 (Multihit via Assassin bonus)

### Legacy System (deprecated, auto-migrated)
- `OwnedWeapons` — simple `List<string>` of weapon IDs
- `EquippedWeaponId` — bare string (still read by some UI: `WeaponIconBinding`)
- `TrySmithAddEffect()` — **⚠️ still operates on legacy `OwnedWeapons`**, not instances
- `MigrateLegacyWeaponsIfNeeded()` converts on first load

**Key GameState weapon methods:**
```csharp
CreateWeaponInstance(baseWeaponId, rolledSlots)   // returns instanceId (active)
EquipWeaponInstance(instanceId)                   // equips + rebuilds effects (active)
RebuildEquippedWeaponEffects()                    // merge base + smith effects (active)
TrySmithAddEffect(weaponId, effect, tier)         // ⚠️ LEGACY — operates on OwnedWeapons
GetWeaponEffectTier(effect)                       // highest tier on equipped weapon
```

## Weapons (18 defined)
| ID | Allowed Classes | Base Effect | Slots |
|---|---|---|---|
| Sword | Fighter | None | 1 |
| Dagger | Rogue | None | 1 |
| Wand | Mage | None | 1 |
| Warhammer | Paladin | None | 1 |
| SanguineBlade | Fighter/Rogue/Paladin | Sanguine T1 | — |
| Stick | Fighter/Rogue | Multihit T1 | 2 |
| YetiClub | Fighter/Paladin | Freeze T1 | — |
| GreatSword | Fighter | Stagger T1 | — |
| Executioner | All | Execute T1 | — |
| Halberd | Fighter/Paladin | Crit T1 | 2 |
| Machete | Fighter | Bleed T1 | — |
| RustySword | Fighter/Rogue/Paladin | Poison T1 | — |
| BlazeBook | Mage | FireBoost T1 | — |
| TrollTreatise | Mage | Poison T1 | — |
| StormRecord | Mage | LightningBoost T1 | — |
| ToxicVial | Mage | PoisonBoost T1 | — |
| Morningstar | Paladin | Brace T1 | — |

Class equip restriction: `GameState.CanClassEquipWeapon(class, weaponId)`

## Armor (18 defined — 4 non-purchasable class defaults + 14 purchasable)
| ID | Effect Type | Purchasable |
|---|---|---|
| FighterGear | FighterBuff | No |
| MageGear | MageBuff | No |
| RogueGear | RogueBuff | No |
| PaladinGear | PaladinBuff | No |
| CoconutTrousers | MaxHP | Yes |
| BigPocketPants | GoldPower (dmg scales with gold) | Yes |
| SturdyPads | FlatDamageReduction (-2 dmg taken) | Yes |
| ReinforcedChestpiece | PhysicalResistUp | Yes |
| EnchantedChestpiece | MagicResistUp | Yes |
| ThickFur | FrostResist | Yes |
| FireProofSuit | FireResist | Yes |
| ToxicLinedCoat | PoisonOnHit (poisons attackers) | Yes |
| MonkeyWings | SpeedBoost | Yes |
| BananaPeelPauldrons | UseBananaToReduceDamage | Yes |
| RatArmor | SpeedBasedDamage (extra dmg if player faster) | Yes |
| SlimeVest | HalvePhysOrMagDamage | Yes |
| JungleArmor | ReflectDamageFlat (1 dmg back) | Yes |
| BarbedWear | ThornsPercent (% dmg reflection) | Yes |

`Rarity` enum (nested inside ArmorDatabase): `Common, Uncommon, Rare, Epic, Legendary`
Armor effect types are **strings** — interpreted in BattleAutoRunner switch statements.

## Items / Consumables (8 defined)
| ID | Effect | Notes |
|---|---|---|
| Potion | Restores HP | Battle item |
| Banana | Slippery snack | Consumable |
| BlueBanana | +1 ATK pre-battle | ⚠️ Described as "+1 Magic" but code applies +1 ATK |
| RedBanana | +1 ATK pre-battle | Leaves peel |
| WhiteBanana | +1 Speed pre-battle | Leaves peel |
| BrownBanana | +1 Physical Resist pre-battle | Leaves peel |
| PurpleBanana | +1 Magic Resist pre-battle | Leaves peel |
| BananaPeel | No pre-battle effect | Used by armor effects |

Bananas applied via `GameState.ApplyItemSlotPreBattleEffects()` at battle start.

> ⚠️ `ItemIds` string constants are duplicated: `Systems/ItemIds.cs` AND `GameState.ItemIds` nested class. The nested GameState version includes `BananaPeel`; the Systems version does not.

## Key Weapon Effects (code behavior vs catalog)
| Effect | Code Behavior | Catalog Display Name |
|---|---|---|
| Sanguine | Lifesteal: T1=1HP, T2=2HP, T3=4HP, T4=4HP (**capped at 4**) | Sanguine |
| Poison | Apply stacking poison (1 dmg/stack/turn) | Poison |
| Freeze (Chill) | Apply Chill stacks; 3 stacks = Frozen (skip turn). T4: Frozen enemies take +40% dmg. T1=20% chance/1 stack; T2=guaranteed 1 stack; T3/T4=guaranteed 2 stacks | Freeze |
| Crit | % chance for 2x damage | Crit |
| Execute | Kill below threshold: **T1=10%**, T2=20%, T3=30%, T4=40% | Execute |
| Multihit | Extra hits per attack | Multihit |
| SpeedOnHit | Steal enemy speed per hit | Momentum |
| Stagger | -ATK enemy / +ATK player | Stagger |
| Brace | Reduce incoming damage | Brace |
| Bleed | Flat damage/turn | Hemorrhage |
| FireBoost | Enhanced fire damage | Pyromancy |
| LightningBoost | Enhanced lightning damage | Stormcalling |
| PoisonBoost | Enhanced poison | Toxicology |

> ⚠️ **Catalog vs code discrepancies:**
> - **Freeze**: Catalog says "Chill stacks"; code does speed-steal
> - **Execute**: Catalog says T1=5%; code starts at T1=10%
> - **Sanguine**: Catalog says T4=6HP/6%maxHP; code caps at T4=4HP flat

`WeaponEffectCatalog.GetDescription(effect, tier)` — returns tier-specific display string.
`maxSmithTier` per effect: most=3; SpeedOnHit/Stagger/BleedBoost/FireBoost/LightningBoost/PoisonBoost/StatusFarmer=4; Reach=1.

## Status Conditions (BattleAutoRunner)
| Condition | Source | Effect |
|---|---|---|
| Burned | Mage Fire spell | 1 dmg/turn (start of round) |
| `_enemyFrozen` | Mage Ice spell | -1 dmg from enemy (separate from weapon Chill) |
| Chill stacks | Weapon `WeaponEffect.Freeze` | `_chillStacks` 0–2; at 3 = Frozen (`_chillFrozenTurns=1`, enemy skips turn). T4: frozen enemies take +40% damage |
| Sleep | Mage Sleep spell | Skip 1–3 turns (33% per-turn wake chance) |
| Stun | Wizard Lightning | Skip turn |
| Poison | Weapon/Armor/Mage | X dmg/turn per stack (ticks end of enemy turn) |

> `_enemyFrozen` (Mage Ice spell, -1 dmg) is **completely separate** from the `Freeze` weapon effect (Chill stacks). Different systems, different names by design. `WeaponEffect.Freeze` = Chill stacks; Mage Ice spell = `_enemyFrozen` flag.

## Battle System (BattleAutoRunner)
- **Turn order**: Based on player SPD vs enemy speed at battle start
- **Mage spell rotation**: Deterministic `_mageSpellIndex` cycling 0→1→2→0: Fire/Ice/Sleep (Mage), Lightning/Poison/Polymorph (Wizard)
- **Speed control**: `BattleAutoRunner.SpeedMultiplier` static float + `SkipBattle` bool
  - `BattleSpeedOverlay` cycles through **4 states**: 1x → 1.4x → 2x → Skip
- **Coroutine**: `BattleLoop()` — `WaitScaled(duration)` = `WaitForSeconds(duration / SpeedMultiplier)`
- **Damage types**: `DamageTypes` enum in `UI/Battle/DamageTypes.cs` — `Physical, Magic, Fire, Ice, Poison, Lightning, True, Heal`
- **Victory**: `GrantVictoryRewards()` → XP + gold (from EnemyDatabase or hardcoded fallback)
- **Defeat**: `ShowGameOverOverlay()` → Restart Run or Return to Title
- Stats/effects read from GameState at Start; no stat mutation between turns

## Shop NPCs (4 types, via `TraversalNpcController`)
1. Merchant — potions
2. Fruit Vendor — bananas/consumables
3. Weapon Smith — 3 random weapons + smithing panel
4. Armor Smith — 3 random armor options

Selected randomly each traversal via `GameState.CurrentShopNpc` (ShopNpcType enum).

> ⚠️ Filename is `TraversalNPCController.cs` but class inside is `TraversalNpcController` (lowercase 'c' in Npc).

## Bosses (8 total)
`Manji`, `Antimage`, `FenAssassin`, `WallKnight`, `WatcherOfTheAbyss`, `ColossalBehemoth`, `SanctumGuardian`, `Wretched`

First boss is class-locked (`GetNextBossId()`):
- Fighter → Manji | Mage → Antimage | Rogue → FenAssassin | Paladin → WallKnight

Subsequent bosses random from pool. Triggered after 9 traversal steps (`TraversalsPerBoss = 9`).

## UI Patterns
- **GearCard hover**: `GearCardSpawner` + `GearCardService` (static registry) + `GearCardDataBuilders` — hover any weapon/armor to show popup with slots, tier dots, effect descriptions.
  - Six trigger components: `GearCardHover_WeaponId` (field is `weaponInstanceId`, handles instances), `_EquippedWeapon`, `_ArmorId`, `_EquippedArmor`, `_ItemId`, `_EquippedItem`
  - `GearCardHoverLock` prevents card from disappearing while cursor is on it
  - ⚠️ Rarity display inconsistency: `GearCardData.RarityNameFromSlots` (0-1=Common, 2=Uncommon, 3=Rare, 4=Epic, 5+=Legendary) vs `GearCardUI.RarityNameFromSlots` (0=Common, 1=Uncommon, 2=Rare, 3=Epic, 4+=Legendary) — off by 1 slot
- **Art resolution**: `WeaponArtResolver`, `ArmorArtResolver`, `EquipArtResolver` — static Dict caches, loads `Resources/<Folder>/<ID>.png`
- **StatsPanelUI**: Uses reflection to read `GameState` fields dynamically
- **Slot dots**: `SlotDotUI.cs` — T1=white, T2=green, T3=purple, T4=orange

## UI Scripts (~55 total, organized into subfolders)
```
UI/
  TitleMenu.cs                  — Title screen

  Battle/
    BattleCounterUI.cs          — Battles won counter
    BattlePortraitBinder.cs     — Binds enemy portrait to selection
    BattleSpeedOverlay.cs       — Speed toggle: 1x / 1.4x / 2x / Skip
    DamageNumberService.cs      — Singleton, spawns DamageNumberPopup prefabs
    DamageNumberPopup.cs        — Animated damage number popup
    DamageTypes.cs              — Enum: Physical/Magic/Fire/Ice/Poison/Lightning/True/Heal

  Traversal/
    TraversalHUD.cs             — In-traversal HUD
    TraversalToBattle.cs        — Scene transition
    TraversalsTillBossUI.cs     — Countdown to boss
    BossDoorUI.cs               — Boss encounter trigger
    Chest.cs                    — Treasure chest; traversal step counted on Continue click (not chest open)
    ChestSceneManager.cs        — Chest scene manager
    ChanceEncounterButton.cs    — Random encounter button
    SimpleEncounterSceneManager.cs
    ChoiceEncounterSceneManager.cs

  Shop/
    ShopUI.cs                   — All shop logic (all 4 NPC types, 50KB+)
    NPC.cs                      — NPC entity display/dialog
    MoveRowUI.cs
    MovesetPickerUI.cs

  Inventory/
    InventoryOverlayUI.cs       — Inventory panel
    WeaponRowUI.cs              — Weapon inventory row
    ArmorRowUI.cs               — Armor inventory row
    ItemRowUI.cs                — Item inventory row
    SlotDotUI.cs                — Smithing slot dot visuals (tier colors)

  HUD/
    HPEXPBarUI.cs               — Class inside is BarsByScale (filename ≠ class name)
    GoldCounterUI.cs            — Gold display
    PlayerLevelText.cs          — Level display
    PotionButtonUI.cs           — Potion use button
    StatsPanelUI.cs             — Reflective stats panel (reads GameState via reflection)
    LocationTextUI.cs           — TMP_Text "Location: {BiomeName} – {LocationName}"; listens to OnLocationChanged

  Character/
    CharacterSelect.cs          — Class selection
    ClassAdvancePrompt.cs       — Level 5+ class advance UI (calls AdvanceClass())
    EnemySelectOverlay.cs       — Enemy selection before battle
    EnemySelectCard.cs          — Individual enemy card

  GearCard/
    GearCardService.cs          — Gear hover card service (static Spawner registry)
    GearCardSpawner.cs          — Instantiates gear cards
    GearCardUI.cs               — Gear card display
    GearCardData.cs             — Gear card data structure
    GearCardDataBuilders.cs     — Builds GearCardData from weapon/armor/item
    GearCardHover_WeaponId.cs   — Hover trigger (field: weaponInstanceId, instance-aware)
    GearCardHover_EquippedWeapon.cs
    GearCardHover_ArmorId.cs    — Hover trigger (armor ID)
    GearCardHover_EquippedArmor.cs
    GearCardHover_ItemId.cs     — Hover trigger (item ID)
    GearCardHover_EquippedItem.cs
    GearCardHoverLock.cs        — Locks card while hovering

  IconBinding/
    WeaponIconBinding.cs        — Binds weapon icon; reads legacy EquippedWeaponId (not instance-aware)
    WeaponIconById.cs           — Resolves weapon icon by ID (Resources/WeaponArt/)
    ArmorIconBinding.cs         — Binds armor ID → sprite
    ArmorIconById.cs            — Resolves armor icon by ID
    ItemIconBinding.cs          — Binds item ID → sprite

  WorldMap/
    MapOverlayUI.cs             — Tabbed overlay (NodeMap + WorldMap tabs); blocks close button during branch selection
    NodeMapUI.cs                — 9-node cycle display for current segment (reads CurrentSegmentId + CurrentNodeIndexInSegment)
    NodeMapNodeWidget.cs        — Individual node visual: biome color, location name, event icon, visited/current state
    WorldMapUI.cs               — Full fog-of-war world map; branch selection logic; fog: 1.0=locked, 0.5=unlocked/unvisited, 0.0=visited
    WorldMapSegmentWidget.cs    — Segment visual: fog overlay, current segment marker, selectable button
```

## Known Issues / Bugs
1. **`BlueBanana`** — Described as "+1 Magic" but code applies +1 ATK (no `PlayerMagic` field in GameState)
2. **`TrySmithAddEffect()`** — Still operates on legacy `OwnedWeapons` list, not `OwnedWeaponInstances`
3. **`WeaponIconBinding`** — Reads `GameState.EquippedWeaponId` (legacy bare string), not instance-aware
4. **Catalog vs code discrepancies** — Catalog was updated with intended design but code not yet updated:
   - **Execute**: Catalog T1=5%/T2=10%/T3=20%; code does T1=10%/T2=20%/T3=30%
   - **Sanguine**: Catalog T3=4HP+1%maxHP, T4=6HP/6%maxHP; code caps flat at 4HP for T3 and T4
   - **WeaponEffect.Freeze (Chill)**: ~~speed-steal — now implemented as Chill stacks~~ ✓ fixed
5. **`ConfirmClassAdvance(name)`** — Exists in GameState but appears unused; `AdvanceClass()` is the active path

## Conventions
- UI scripts use `FindObjectOfType` or inspector references with null-safe fallbacks
- Coroutines in BattleAutoRunner use `WaitScaled(duration)` for speed multiplier support
- `ItemIds` constants duplicated between `Systems/ItemIds.cs` and `GameState.ItemIds` nested class
- Armor effect types are **strings** (not enums); logic handled in BattleAutoRunner switch statements
- Weapon equip restriction: `GameState.CanClassEquipWeapon(class, id)` / `GameState.CanClassEquipArmor(class, id)`
- `GameState.GetDisplayClassName()` returns advanced class name if applicable, else base class

## Assets Layout
```
Assets/Scripts/
  Core/         — GameState.cs, BattleAutoRunner.cs, BattleStatusStructs.cs
  Data/         — WeaponDatabase, ArmorDatabase, ItemDatabase, EnemyDatabase, EncounterDatabase
                  WeaponEffect (enum), WeaponEffectCatalog, WeaponEffectDefinition
                  ArmorEffect (enum), ArmorEffectCatalog, ArmorEffectDefinition
                  BiomeType (enum), BiomeDatabase, WorldPathSegment, WorldNodeDef
                  NodeEventType (enum), EncounterType (enum)
  Systems/      — WeaponArtResolver, ArmorArtResolver, EquipArtResolver, StatusArtResolver
                  MusicPlayer, TraversalNPCController, ItemIds
                  WorldPathDatabase, MetaSave
  UI/           — ~65 scripts across subfolders (see UI Scripts section)
                  Battle/     Traversal/    Shop/       Inventory/
                  HUD/        Character/    GearCard/   IconBinding/   WorldMap/

Assets/Resources/
  WeaponArt/    — <weaponId>.png sprites
  ArmorArt/     — <armorId>.png sprites
  EquipArt/     — <equipId>.png sprites
  ItemArt/      — <itemId>.png sprites
  EnemyArt/     — enemy portrait sprites
  Audio/        — music clips
  Data/
    Segments/   — WorldPathSegment .asset files (must include plains_start.asset)
  SceneArt/
    EncounterArt/ — <EncounterType>.png sprites
```
