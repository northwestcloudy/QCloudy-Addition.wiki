# Skytility Wiki

[简体中文](https://github.com/northwestcloudy/Skytility/wiki/Home-zh-CN) · [Modrinth](https://modrinth.com/mod/skytility) · [Releases](https://github.com/northwestcloudy/Skytility/releases) · [Report an issue](https://github.com/northwestcloudy/Skytility/issues)

![Skytility icon](https://raw.githubusercontent.com/northwestcloudy/Skytility/main/src/main/resources/assets/qcloudy_addition/icon.png)

Skytility (formerly QCloudy Addition, or QCA) is a client-only Fabric mod for Hypixel SkyBlock. Use it to plan Shard Fusions, follow your pet through Dungeon transfers, track island weather and arrange your HUD. Press **O** to open settings. English and Simplified Chinese are available.

> **Renaming and settings**  The stable 0.3.13 JARs still use the QCloudy Addition name. Skytility uses the same Fabric ID and reads your existing `config/qcloudy_addition.json`. Keep your configuration in place and replace the previous JAR when upgrading. Do not install both.
>
> **This guide covers 0.3.13 for Minecraft 26.2 and 26.3.** Check [GitHub Releases](https://github.com/northwestcloudy/Skytility/releases) for published builds. Earlier versions have different requirements.
>
> **Wolf Slayer Helper** is off by default in new configurations. It uses an invisible boss’s position to identify a visible wolf. This may violate server rules. [Check your settings after upgrading from an Alpha](#slayer).

Skytility is an independent community project. Hypixel, Mojang, Microsoft and the authors of compatible mods do not endorse it.

> **Experimental editors** — Unified Settings Editor and Unified HUD Editor default to off. Back up settings before you enable either editor. After a mod update, check any changes in that mod’s own editor.

## Contents

- [Installation](#installation)
- [Development builds](#development-builds)
- [Changes since Release 0.3.9](#changes-since-release-039)
- [Opening the mod](#opening-the-mod)
- [Settings, language, and HUD editing](#settings-language-and-hud-editing)
- [Feature guide](#feature-guide)
  - [Dungeon parties and terminals](#dungeons) · [Wolf Slayer](#slayer) · [Chat and parties](#chat-and-parties)
- [Attribute Shard Guide and Planner](#attribute-shard-guide-and-planner)
- [Unified controls for compatible SkyBlock mods](#unified-controls-for-compatible-skyblock-mods)
- [Client-only and safety boundary](#client-only-and-safety-boundary)
- [Commands and outbound actions](#commands-and-outbound-actions)
- [Saved data](#saved-data)
- [Compatibility and troubleshooting](#compatibility-and-troubleshooting)
- [Reporting a bug](#reporting-a-bug)
- [Validation, license, and credits](#validation-license-and-credits)

## Installation

Use **Java 25** for both builds. The table lists minimum compatible versions for QCloudy Addition 0.3.13.

| Minecraft | Fabric Loader | Fabric API | Playable JAR |
| --- | --- | --- | --- |
| 26.2 | 0.19.3 | 0.154.2+26.2 | `QCloudy_Addition-0.3.13+26.2-Release.jar` |
| 26.3 | 0.20.1 | 0.166.2+26.3 | `QCloudy_Addition-0.3.13+26.3-Release.jar` |

1. Install Fabric Loader and Fabric API for the same Minecraft version.
2. Open [Releases](https://github.com/northwestcloudy/Skytility/releases) and expand **Assets**. Check that the release lists your game version. If you play on 26.1.2, use an earlier build made for it.
3. Keep one playable JAR for your Minecraft version in the instance’s `mods` folder. Remove the previous JAR when upgrading. Keep `-sources.jar` files outside `mods`.
4. Start Minecraft and press **O**. Your existing key bindings carry over to 26.3.

Skytility does not require SkyHanni, Skyblocker, Firmament, BabyZombieAddons, Feesh, or Mod Menu to load. Mod Menu only adds another way to open Skytility settings.

## Development builds

**Skytility `0.3.14-alpha21+26.3` · Minecraft 26.3**. These features are available to Alpha testers. The 0.3.13 downloads above predate them.

- **Appearance** → Adjust third-person proportions and first-person hand positions separately. Your own third-person name tag follows the model height.
- **Name tags** → Hide ordinary mob tags while keeping bosses, minibosses and recognized quest targets. The separate Wolf Slayer filter keeps the boss name and health while hiding summon and owner labels.
- **Fairy Souls** → The existing waypoint switch also covers the Hub, Golemforge and Deep Caverns.
- **Resource packs** → Enable a compatible `.qca.zip` or `.qca` pack under Options → Resource Packs to simplify SkyBlock chest menus while keeping buttons, input slots and your inventory.
- **Shortcuts** → `/cave` and `/warp cave` send `/warp restless_cave`. The optional middle-click shortcut sends `/ld` when no screen is open.
- **[F7/M7 terminals](#dungeons)** → With Terminal Middle Click enabled, Name accepts either mouse button. Match keeps separate forward and reverse controls.

[Development feature guide](https://github.com/northwestcloudy/Skytility/blob/main/docs/FEATURES.md) · [Build history](https://github.com/northwestcloudy/Skytility/blob/main/CHANGELOG.md)

## Changes since Release 0.3.9

- **Dungeons** now have newcomer cards, optional per-floor admission rules, a separate F7/M7 terminal switch and pet recovery after reconnecting to the same run.
- **Wolf Slayer** has a dedicated switch for your visible boss and the possessed wolf in Sven T5. Repeated cocoons trigger fresh ownership checks.
- **Island Weather** uses scoreboard icons on 11 islands. Shard Lab includes 324 Shards and can fetch Bazaar prices from `api.qcloudy.net`.
- **Party and chat** settings cover channel buttons, invite acceptance, command permissions and whitelists. Combat settings include death-save alerts and separate cooldown displays.
- **Updates** only recommend a newer stable release with a matching Minecraft build. The 0.3.9 client predates this checker. Download and install upgrades manually.
- The 0.3.13 builds use Minecraft’s normal block models and omit the experimental End resource pack.

See the full [English changelog](https://github.com/northwestcloudy/Skytility/blob/main/CHANGELOG.md) for the detailed history.

## Opening the mod

You can open the settings in any of these ways:

- Press `O` by default. Rebind it under **Controls → Key Binds → QCloudy Addition** in 0.3.13. The development build lists **Skytility**.
- Type `/qca` or `/qc`.
- In Mod Menu, select **QCloudy_Addition** in 0.3.13 or **Skytility** in the development build.

Development builds starting with `0.3.14-alpha20+26.3` also support `/skytility`. All settings commands are local. Each alias is registered only when another client command has not already claimed that name. They open a local screen and are not sent to Hypixel.

Use `/qshard [English query]` to open the offline Attribute Shard Guide with an optional prefilled search.

## Settings, language, and HUD editing

### Function-first categories

The left sidebar preserves this order for categories that currently contain at least one available feature. Empty categories are omitted entirely:

1. General
2. Maps
3. Items & Menus
4. Combat
5. Dungeons
6. Slayer
7. Mining
8. Farming
9. Foraging
10. Fishing
11. Hunting
12. Rift
13. Events

Safari is a collapsible subgroup under Hunting, Garden belongs under Farming, and Crimson Isle/Kuudra belong under Combat. The Fishing subgroup is named **Bite Alerts**, avoiding a redundant Fishing → Fishing hierarchy. A function has one owner and appears in one place rather than being duplicated across categories. Collapsible groups start closed.

### Feature cards

- Left-click a card to enable or disable the feature.
- An enabled card has a blue strip on its left edge.
- Right-click a card with editable options to open its settings. Cards without options have no secondary page.
- Secondary pages do not repeat the primary enable switch.
- Broad numeric values use draggable sliders. Feature sound volume is 0–100% and defaults to 64% unless explicitly documented otherwise.
- Editable colors use the shared RGB/HSV picker, presets, and a Transparent option for backgrounds.
- Keybind rows accept keyboard keys, mouse buttons, and Ctrl/Shift/Alt/Cmd-Super combinations. Press `Esc`, Backspace, or Delete while listening to clear a binding.

### Language

English is the default. Simplified Chinese can be selected inside Skytility settings.

Skytility translates its own interface text. Hypixel-provided item names, task names, location names, pets, skins, accessories, and player-renamed HOTM presets remain exactly as received from the client. This avoids incorrect translations and keeps searches compatible with in-game names.

### Edit HUD

Select **Edit HUD** at the bottom-left of the settings screen.

- Only enabled HUDs that are currently loaded and contain visible content are editable.
- Drag a panel to move it.
- Drag its border or corner to resize it like a desktop window.
- Every HUD stores its own 50–200% scale.
- The small gear on a HUD opens that HUD's own settings.
- Position and scale are saved when the mouse is released and persist after restart.
- Background color/opacity, border visibility/width/color, title color, bold text, and text shadow are configurable per HUD.
- A HUD with no visible rows renders nothing: no empty title, border, or background remains on screen.

## Feature guide

### General

- **Interface animations** control Skytility's local menu transitions.
- **Alert master mute** suppresses Skytility warning sounds without forcing every visual warning off.
- **Manual Reconnect** adds one normal Reconnect button to failed-connection and disconnect screens. It reconnects only after a physical click and has no timer or retry loop.
- **Chat Peek** temporarily expands already-received chat while a configurable key or chord is held. Its mouse wheel can scroll chat or remain assigned to the hotbar.

#### Chat and parties

- Channel buttons preserve your draft and wait for Hypixel to confirm the switch. All, Party, Guild and Co-op are available. Officer has a separate option.
- **Party Auto Accept** is off by default. Select friends or whitelisted names if you want Skytility to accept eligible invitations. Friend and guild membership comes from complete lists the client has received.
- **Fast Party Commands** can respond to eligible `!` commands in Party Chat. Set separate audiences for `!warp` and other commands, plus a self-trigger switch and a whitelist. Local `//` shortcuts support player-name completion. Review [outgoing commands](#commands-and-outbound-actions) before enabling automation.

### Maps

- **Dwarven Mines Map** uses the supplied single-layer 12-region overview and a live red arrow. One continuous transform maps the local player's real-time **X/Z only** to the background; Y and scoreboard sub-location names are deliberately ignored. The marker is an approximate visual position, not a survey-grade coordinate. Bridges above The Mist therefore do not select a different floor or region transform.
- **Glacite Tunnels Map** uses low, middle, and high artwork selected from the local Y coordinate. All layers share one coordinate system, and point-of-interest labels use collision avoidance.
- **Fairy Soul Waypoints** is one Maps feature for the bundled Torrhus and Safari coordinates. The feature defaults off; enabling it activates both coordinate sets together. Pink beams disappear after a matching received success/already-found confirmation.

Map point names use canonical English names.

### Items & Menus

- **Equipped Pet HUD** shows received pet level, rarity-colored name, real pet/skin head, XP progress, remaining XP to maximum, optional skin name, and held pet item. It supports level-200 Dragon curves and Ancient Golden Dragon overflow levels. A max-level pet hides only the redundant remaining-XP line, not its accessory.
- **Rejoining a Dungeon** restores a confirmed pet when the same account rejoins the same run and the record is less than ten minutes old. This works across restarts. The HUD shows **Pet (reconnect cache)** until fresh data takes over. The Dungeon Hub and a different known profile cannot use that record. You can leave the Pets menu closed.
- **Pet details** support SPECIAL and VERY_SPECIAL Phoenix rarities. Each Precursor Drone tracks its own Drone Mods.
- **Century Cake timers** track 20 effects for 48 real hours. Open `/cake` to see the remaining times. Expiring effects share a reminder.
- **Attribute Shard Guide and Planner** provide the offline 324-Shard browser, direct recipes, uses, multi-step planning, warehouse, and Fusion Lines described in the dedicated section below.
- **Item timestamps** display locally observed item creation times.
- **Cursor memory** restores configured cursor positions for supported menus.
- **AOTE/AOTV sounds** let Instant Transmission and Etherwarp use the original sound or a local preset at a configurable 0–100% volume, default 64%. Skytility does not change teleport distance, cooldown, movement, packets, or item use.

The old general menu click conversion, Slot Locking and Storage Overlay are absent. The separate [F7/M7 terminal option](#dungeons) applies only to specific vanilla containers.

### Combat

- **Ender Dragon Highlight** places received Hypixel Ender Dragons into Minecraft's vanilla outline pipeline while the player is in The End or Dragon's Nest. The color is configurable.
- **Power Orb & SOS Despawn Alert** uses exact player-owned despawn chat for Radiant, Mana Flux, Overflux, and Plasmaflux Power Orbs. Warning, Alert, and SOS Flare instead use an exact item-use candidate confirmed by the successful placement sound, followed by a local three-minute lifecycle. Failed placement, entity unload, player distance, and buff range never trigger an alert. Power Orb, Flare, center text, sound, and 0–100% volume are separately configurable; sound defaults to 64%.
- **Crimson Isle Faction Tasks** show incomplete rows from the received `Faction Quests:` Tab block using their original names and progress. Completed tasks are omitted.
- Recognised provider-backed Crimson Isle and Kuudra functions appear as Combat subgroups when the installed provider still exposes compatible live configuration capabilities.
- **Death-save alerts** and three separate cooldown HUDs for Spirit Mask, Bonzo’s Mask and Phoenix default to off. Enable only the displays you need.

### Dungeons

**Dungeon Player Quick View** is on by default. When Dungeon Finder announces a newcomer, the chat card shows Catacombs and class levels, the selected profile’s Secrets and average, records for the advertised floor, gear and historical peak Magical Power. Hover for details. Manual joins and existing members are exempt.

**Admission rules** are independent for F1–F7 and M1–M7. Entrance only shows the card. Set minimum runs, duplicate class restrictions, fastest time, average Secrets, Magical Power or equipment requirements for each floor. The rules and automatic action switch default to off. Enabling automatic removal requires confirmation.

- Skytility checks your own listing, the advertised floor and the joining player. Uncertain class information only blocks the duplicate class check. Missing information alone never causes removal.
- A separate confirmed failure can trigger one kick only after Skytility rechecks your listing, floor, active settings and session. Fresh PartyInfo must confirm that you still lead the party and the newcomer is still a member.

**Dungeons → Terminals → Terminal Middle Click** is a separate switch and starts off. In Release 0.3.13, it checks for a vanilla F7/M7 terminal and replaces one ordinary left click on an occupied puzzle slot with one middle click. Order, Name, Panes, Same Color/Rubix and Melody are supported. Color, right clicks, Shift-clicks, drags and inventory slots stay unchanged. You choose the answer and timing. Custom terminal screens may not be supported.

> **Development builds** · Since 0.3.14 Alpha 19, Match (Same Color / Rubix) keeps left and right clicks for cycling forward and backward. From Alpha 21, both five- and six-row Name terminals (`What starts with`) convert either ordinary mouse button to one middle click. Right clicks in all other terminals stay unchanged.

### Slayer

Open **Slayer → Wolf Slayer → Wolf Slayer Helper**. One switch controls the cyan highlight for your own visible boss and the possessed wolf. There is no separate Wolf Slayer HUD.

- **P1** previews a likely wolf with an outline. A confirmed host gets a cyan tint.
- **P2** checks the landing independently and handles position and health updates arriving in different orders. A hidden boss is never drawn. Obstruction pauses the highlight.
- **The Primordial** can revive a boss repeatedly. After a cocoon message for a recently confirmed boss, Skytility clears the previous target and waits up to 15 seconds for a new visible boss of the same tier with a matching owner tag.
- **Upgrading from Alpha** with either highlight active enables the entire helper. A disabled master switch or a HUD-only setup leaves it off.

> **Server rules** — This default-off feature uses the invisible boss’s position. It may violate server rules. Gyrokinetic Wand can also cause incorrect predictions by grouping wolves together. Leave the helper off to avoid this risk.

If a target disappears, run `/qcawolf status` before switching worlds. Note the current phase, whether the boss just revived and whether you could see the target.

### Mining

- **Mining Tasks & Powders** reads received Tab data in Dwarven Mines, Crystal Hollows, Glacite Tunnels, and Glacite Mineshafts.
- Crystal Hollows `Jungle` is matched as an exact received location; The Park's `Jungle Island` therefore cannot activate this HUD.
- Commission names are shown in full and use a separate measured progress bar.
- Progress can use one-decimal percentage mode or current/target mode.
- Mithril, Gemstone, and Glacite Powder are tracked separately.
- The optional `HOTM: <slot name>` row remembers a selected Heart of the Mountain preset observed in the relevant menu.

### Farming

Garden and Farming functions exposed through recognised live provider capabilities appear here. Skytility merges only truly equivalent functions; a price tooltip, profit tracker, and task tracker are not treated as the same feature simply because all relate to Farming.

### Foraging

- **Torrhus Chapter & Resources** combines the current Helia Chapter, complete task/progress, Forest Whispers, Desert Whispers, Forest Essence, Safari Essence, Sweep, and Forest Fortune in one wrapped HUD.
- **Galatea tracking** has separate settings for Hina Chapter and Agatha's Contest while following the same content and empty-panel rules.
- **Tree Critter Timer** shows the exact visible server countdown from a loaded Tree Protection Order nameplate. It does not start a guessed timer.
- **Miria and Agatha Contest information** can show the next bracket, remaining score, and estimated Safari Ticket without duplicating the scoreboard timer.
- **Benefactor state** is assembled from bounded received Tab, scoreboard, chat, and physically opened menu content.
- **Tree Gift alerts** require the local player's ownership-proven reward block. Configured rare loot and exact creature lines can create a center title and local sound; an unrelated nearby player's public line cannot arm an alert by itself.
- **Mango Dye** has a separate Tree Gift alert switch.

### Fishing

- Fishing functions are grouped under **Bite Alerts**, not another subgroup named Fishing.
- **Fishing Bite Sound** is disabled by default.
- It associates an exact nearby received `!!!` marker with the local player's water hook or bounded Hypixel lava-hook presentation.
- It plays the bundled Ciallo sound once per hook at a configurable 0–100% volume, default 64%.
- Reeling an active hook does not replay or re-arm the cue.
- Skytility never casts or reels automatically.

### Hunting

- **Beeheemoth helper** offers a configurable outline, temporary yellow spawn beacon, and independent Beeheemoth sound control. The beacon clears when the player approaches, receives their own capture confirmation, or the entity disappears.
- **Lasso REEL cue** plays once when the local player's received Lasso state changes to the exact `REEL` label.
- **Critter Behavior Assistant** presents bounded center-screen prompts for documented Critter mechanics.

#### Safari subgroup

- **Safari Run Dashboard** tracks local run time and Ticket Tier. The optional caught-Shard statistics are a separate switch and default off.
- **Safari Run Critterdex** groups the current run by Cavern, Forest, Haunted, and Icy and shows captured/missing progress without truncating names.
- **Critter highlights** use the official Shard rarity color on the real visible entity and do not render through walls. Armor Stand capture props are excluded.
- **Cold Safety** provides configurable first/second warnings (80/90 by default) and an optional nearest-loaded-campfire beacon that closes once Cold begins falling.
- **Doomspiral readiness** warns at four or more Soothing Incense. **Warden readiness** warns when the locally visible capture cooldown reaches its ready state.
- **Sparkling, Floor Drop, and Quest Item assistants** use received chat, visible names/entities, nearby already-loaded blocks, and the local inventory only.
- **Wumpa HUD** accepts personal and teammate Loot Share captures for the eight Icy prerequisites, then replaces the checklist with `Wumpa: Spawned`. Its red movement/collision projection is optional and defaults off.
- **Snoozle wall overlay** colors only nearby exposed matching wall faces. Its color is configurable.
- **Safari Belt tooltip** shows all four observed milestone levels and received attribute bonuses and saves confirmed progress per local account/profile.
- **Safari Eagle** shows unlock, presence and quality only when Skytility has observed the relevant shop or Safari Widget information.

### Rift

This category is reserved for recognised compatible provider capabilities. Skytility hides the group when no usable implementation is discovered.

### Events

- **Events → Island Weather → Island Weather HUD** uses the current island and its scoreboard symbol. A brief flicker is tolerated. After 15 seconds without a valid update, or on changing islands, the old reading clears. An icon alone supplies no countdown.

## Attribute Shard Guide and Planner

The Shard system is read-only and completely informational. Skytility never clicks a Fusion menu, selects an output, moves an item, sends `/hb`, or performs a Fusion.

### Guide

The offline catalog contains 324 Attribute Shards with individual icons, including Chocobun, Folf, Flora and Packrat.

- Search by canonical English name, Shard ID, effect, rarity, category, family, Skill, mob type, or acquisition text.
- **Details** shows the effect, semantic classifications, every bundled natural acquisition method, and whether the Shard is Fusion-only.
- **Recipes** shows all ordered input pairs that can make the selected Shard, including Shards such as Queen Bee that also have a natural source.
- **Uses** shows every recipe in which the selected Shard can be an input.
- Recipe cards preserve left/right input order, required quantities, up to three selectable outputs, ID/Chameleon/Special yield, and the Pure Reptile double-output note.
- Clickable Shard names darken and underline on hover. Rarity and semantic information use corresponding SkyBlock/Minecraft colors.
- A matching native ItemStack already received by the client takes presentation priority; otherwise the bundled per-ID icon is used.

Guide data and icons ship inside the JAR. Browsing the Guide works offline.

### Planner pages

- **Plan:** enter a target Shard and quantity, then build a bounded multi-step Fusion tree.
- **Recipes:** filter direct ordered recipes by independent input and output fields.
- **Shards:** inspect effect, family, Skill, mob type, acquisition, baseline rate, and an editable local Shards-per-hour rate.
- **Fusion Lines:** view ID, Special, and Chameleon relationships; click and drag nodes, with positions saved locally.
- **Warehouse:** use Shard counts observed from Hunting Box pages that the player physically opened.
- **Settings:** configure route mode, price side, handling assumptions, Kuudra/Kraken inputs, warehouse use, and other planner options.

Planner options include Fastest or Cheapest objectives, Normal or Ironman rules, alternative recipes, and **Materials Only** summaries. Ironman never uses Bazaar. Kraken calculations can include Kuudra tier, completion time, coins/hour opportunity cost, key cost, and downtime.

For Bazaar routes the Planner can request a market snapshot from `api.qcloudy.net`. Acquisition uses instant-buy prices and liquidation uses instant-sell prices. Missing prices stay unknown. The offline Guide, Ironman mode, rates, Fusion Lines and warehouse work without that service.

The warehouse reads only visible Shard IDs and exact `Owned: N Shards` lore on the Hunting Box page currently open. It does not open `/hb`, change pages, inspect hidden inventory, or automate a plan.

## Unified controls for compatible SkyBlock mods

Skytility can recognise supported settings and HUDs from these installed mods.

- SkyHanni
- Skyblocker
- Firmament
- BabyZombieAddons
- Feesh

These mods are optional and are not Skytility build or runtime dependencies.

> **Use cautiously:** both unified editors are experimental concept tests, not stable compatibility promises. They are disabled by default. Always keep a backup and use the provider's native editor to verify any important setting or HUD change.

Feesh support pairs its live public delegated-property getters/setters and saves through Feesh's own path. Its enabled, condition-valid, non-empty Overlays can enter Edit HUD with correct LEFT/CENTER/RIGHT anchor conversion, scale/alignment editing, and Feesh-native persistence. Ambiguous settings or changed HUD contracts are omitted and shown only in Compatibility Gaps.

Two independent master switches are located under **General**. **Unified Settings Editor** controls provider-setting discovery and editing; **Unified HUD Editor** controls provider HUD discovery and position editing. Both are disabled by default. Every provider scan requires a second confirmation. First enable without a valid session snapshot and every Refresh open a scope-specific dialog; cancelling the first dialog leaves the master off, cancelling Refresh preserves the latest validated snapshot, and an enabled master restored after restart does not scan silently. Confirmed jobs open the visual progress page. The settings page shows only settings totals and the HUD page only HUD totals. Uninstalled providers are not listed. Turning both off cancels pending work and unloads the session snapshot without disabling Skytility's own settings or HUDs.

When several supported mods implement the same exact function, Skytility displays one feature card. The secondary page begins with a provider selector. Selecting SkyHanni, for example, makes the card control SkyHanni's matching implementation and disables only exact equivalents in the other providers when the card is enabled. The same page then exposes the safely editable settings belonging to that selected implementation.

Skytility writes to the provider's live local configuration object and asks that mod to save through its own path. It does not edit an unloaded mod's raw configuration file. Recognised Boolean, enum, bounded numeric, HUD position, and HUD scale values can appear in Skytility; unsupported compound color/keybind objects remain in the provider's native editor.

When the HUD master switch is enabled, provider-owned HUDs can also appear in **Edit HUD** with the provider name shown. Changes are written on mouse release.

Provider version strings are not used as a whitelist. Only an explicitly confirmed initial scan or Refresh probes the installed provider's recognised configuration and save capabilities; opening an editor by itself does not scan. Compatible existing functions therefore remain editable after ordinary provider updates; new or changed structures that Skytility cannot safely understand are omitted. An absent provider or a missing required root/save contract fails closed without affecting Skytility's own features.

Under **General → Supported Mods**, **Compatibility Gaps** is a read-only information card rather than a function. It has no toggle or enabled strip, and either mouse button opens it. The report reads the latest completed snapshot, groups installed providers, and lists only confidently recognised functions that Skytility cannot manage through Settings, HUD Editor, classification, or a combination of these. Fully supported functions are hidden. The report does not change provider values, and completely unknown future structures are not assigned guessed names.

## Client-only and safety boundary

Skytility runs on the client. It uses received chat, scoreboard and Tab data, loaded entities, visible menus and local input. It does not automate movement, combat or fishing. Review the optional actions below before enabling them.

- **Hypixel Mod API** is bundled. Hello and Location establish session context. Admission checks can request fresh PartyInfo. Skytility contains no Hypixel application key.
- **Dungeon Player Quick View** sends the joining player’s Minecraft name and optional floor to `api.qcloudy.net`. The Shard Planner uses this service for market snapshots. Skytility does not send your Minecraft credentials, chat history or mod list to this service.
- **Update notices** in Beta and Release check `www.qcloudy.net` at most once per launch after joining a world. Only a newer stable Release for your game version triggers a local message. Alpha skips the check. Skytility never installs or downloads a JAR automatically.
- HTTPS services can observe your IP address and the mod’s User-Agent. Read the [privacy notes](https://github.com/northwestcloudy/Skytility/blob/main/docs/PRIVACY.md) for request and retention details.

Passive rendering is not the same as official approval. Entity outlines, beacons, wall overlays, and movement projections can make received information easier to see and may carry greater policy risk. Every Minecraft modification is used at the player's own risk. Review the current [Hypixel Allowed Modifications guide](https://support.hypixel.net/hc/en-us/articles/6472550754962-Hypixel-Allowed-Modifications) and [Hypixel SkyBlock Rules](https://support.hypixel.net/hc/en-us/articles/4508088842898-Hypixel-SkyBlock-Rules).

See the full [client data-flow and compliance inventory](https://github.com/northwestcloudy/Skytility/blob/main/docs/COMPLIANCE.md).

## Commands and outbound actions

| User action | Result | Server payload |
|---|---|---|
| `/qca`, `/qc` and, in the development build, `/skytility` | Opens local settings | None |
| `/qshard [English query]` | Opens the local offline Shard Guide | None |
| `/cake`, `/centurycakeeffect` | Show local Century Cake timers | None |
| `/qcawolf status` | Show Wolf Slayer diagnostics | None |
| Click the Cake renewal link | Visit the named island | `visit northwestcloudy` |
| `/th` | User-triggered Torrhus shortcut | `warp torrhus` |
| `/helia` | User-triggered Helia shortcut | `chapter torrhus` |
| Click **Reconnect** | Starts one normal connection to the remembered in-memory server target | Normal Minecraft connection |

Optional party and chat tools can accept invitations, respond to authorised requests, change channels and send commands to the Minecraft server. Coordinate commands can share your position in chat. Local `//` aliases run when you type them. Review allowed senders and whitelists before enabling automatic responses.

A manual kick requires a click on the Profile card. The separate admission system can send one `party kick` for a confirmed failure after the checks in [Dungeons](#dungeons). The terminal option sends a replacement container action for a physical click.

## Saved data

Local data includes the following files in your instance’s `config` folder.

- `config/qcloudy_addition.json` — language, feature settings, HUD appearance/position/scale, remembered pet details, received profile-scoped Hunting values, Fairy Soul state, and Shard Planner settings/rates/graph positions.
- `config/qcloudy_addition_shard_warehouse.json` — per-local-profile Shard counts from Hunting Box pages the player actually opened, plus observation time.
- `qcloudy-pet-rejoin.json` stores one recent record for the same account and Dungeon instance, including the last confirmed pet and timestamp. Records ten minutes old or older are ignored.
- `qcloudy_addition_century_cakes.json` stores confirmed Cake timers.
- `qcloudy_addition_friends.json` and `qcloudy_addition_guild.json` store local roster data for sender checks.

The old `autumecloudyaddition.json` is read once for migration. Writes use a temporary file and atomic replacement when supported.

Remote Dungeon Profile cards stay in memory. Skytility does not save session credentials or chat history.

## Compatibility and troubleshooting

### The game does not start

- Check the Minecraft version, Java 25 and both dependency versions in the [installation table](#installation).
- Remove duplicate/older Skytility JARs.
- Do not put the `-sources.jar` in the mods folder as the playable file.

### A HUD or edit box is missing

This is often intentional. A HUD is drawn and exposed in Edit HUD only when its feature is enabled, its location/state is loaded, and it has real visible rows. A title or placeholder cannot keep an otherwise empty panel alive.

### The Dwarven marker is not an exact block position

The Dwarven map is an approximate single-layer X/Z overview. It intentionally ignores Y and floor/sub-location names. The arrow should move continuously in real time, but the background is not a precise block-by-block survey.

### Cheapest Shard planning is unavailable

A missing or stale Bazaar quote can make a price route unavailable. Try again later or use offline rates and Ironman mode. Skyblocker is optional.

### A third-party provider does not appear

Under **General → Supported Mods**, enable the appropriate editor and confirm **Refresh**. Check **Compatibility Gaps** for unsupported settings. Opening Skytility alone does not rescan providers.

### A native icon looks different from the bundled Shard icon

When Skytility has already received a matching real ItemStack, it lets Minecraft render that stack so resource-pack/server presentation can take priority. Unseen catalog entries use the bundled offline per-ID icon.

## Reporting a bug

Open a [GitHub Issue](https://github.com/northwestcloudy/Skytility/issues) and include:

- Skytility version and exact filename
- Minecraft, Fabric Loader, Fabric API, and Java versions
- Complete installed mod list with versions
- Language and GUI Scale
- Exact island/location and steps to reproduce
- Expected result and actual result
- Screenshot or short video for UI/rendering problems
- `latest.log`, and the crash report when a crash occurred
- Whether the issue still happens with only Fabric API and Skytility installed

Do not include access tokens, session identifiers, private chat, or other secrets.

## Validation, license, and credits

Both 0.3.13 builds passed 684 automated tests and 27 isolated client scenarios each, including ten consecutive simulated cocoon revivals. Live Hypixel gameplay and full modpack compatibility remain unverified.

Automated tests and archive checks do not replace an authenticated Hypixel regression, every GUI Scale, every resource pack, or every future modpack combination. See the current [validation report](https://github.com/northwestcloudy/Skytility/blob/main/docs/VALIDATION.md) for the exact tested boundary.

Project documentation:

- [Changelog](https://github.com/northwestcloudy/Skytility/blob/main/CHANGELOG.md)
- [Feature specification](https://github.com/northwestcloudy/Skytility/blob/main/docs/FEATURES.md)
- [Implementation and data flow](https://github.com/northwestcloudy/Skytility/blob/main/docs/IMPLEMENTATION.md)
- [Compliance inventory](https://github.com/northwestcloudy/Skytility/blob/main/docs/COMPLIANCE.md)
- [Third-party notices](https://github.com/northwestcloudy/Skytility/blob/main/THIRD_PARTY_NOTICES.md)

Skytility source code is licensed under the **GNU Lesser General Public License v3.0 or later (`LGPL-3.0-or-later`)**. Reviewed offline facts/assets and their licenses are documented in `THIRD_PARTY_NOTICES.md`, including the Hypixel SkyBlock Wiki and MIT-licensed SkyShards icon data. The running mod does not contact those sources.
