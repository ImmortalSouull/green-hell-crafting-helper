<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="green-hell-crafting-helper" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/green-hell-crafting-helper/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/green-hell-crafting-helper?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Green%20Hell-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/greenhell/mods/145"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

**English** · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)


Green Hell gives you no way to see recipes until you've crafted them. A common complaint in recent negative Steam
reviews is that you need a wiki or YouTube open on a second screen just to know what to put on the crafting table.

Crafting Helper adds an in-game **recipe book**:

| | |
|---|---|
| **K** | Open / close the recipe book (any time: walking around or with the backpack open). |
| **Search** | Type an item **or an ingredient**: "stone" finds every recipe that uses stone. |
| **Can craft now** | Shows only what you can make right now from your backpack (and what you hold), and how many times (`ready x3`). |
| **Ingredients** | Shows `have / need` for every ingredient. If an ingredient has its own recipe, click **recipe** to jump to it. The **Used to craft** list shows what an item is used for. |
| **Put on crafting table** | One click puts all the ingredients on the crafting table, including heavy items you're carrying, like long sticks. Then just press **Craft**. |
| **Pin to screen** | Pin up to 5 recipes. They stay on screen with live `have / need` counts while you gather, a message tells you when you have everything, and **Shift+K** hides / shows them. |
| **Building** | Constructions (shelters, fire, racks...) with what they need. |

- Locked recipes (blueprints you haven't found) are marked **locked**.
- **Hints:** a missing ingredient you can make right now from what you carry is marked **can make now**. When
  what you pick up lets you craft something you've never made, a message says so (`New: you can craft ... [K]`).
- Uses the game's own item names and icons, so it follows the game's language. The mod's own text is in English,
  Russian, Polish, German, Spanish, Brazilian Portuguese and Simplified Chinese.
- Esc first clears the search, then closes the book. While the book is open, keys don't trigger game actions.

## Install
**Easiest:** download `GreenHellCraftingHelper-<version>-with-BepInEx.zip` and extract it into the Green Hell folder
(next to `GH.exe`). It contains BepInEx and the mod. Start the game and press **K**.

**Manual:**
1. Install **BepInEx 5** (x64): download `BepInEx_win_x64_5.4.23.x.zip` from
   [BepInEx releases](https://github.com/BepInEx/BepInEx/releases) and unzip it into the Green Hell folder (next to
   `GH.exe`). Start the game once and quit.
2. Copy the `GreenHellCraftingHelper` folder into `Green Hell\BepInEx\plugins\`.
3. Start the game and press **K**.

## Settings
`Green Hell\BepInEx\config\immortalsouul.greenhell.craftinghelper.cfg` (created after the first start):
- `OpenRecipeBook`: the hotkey (default `K`).
- `ShowAllRecipes`: `true` shows every recipe in the game. `false` shows only recipes already in your notebook
  (no spoilers).
- `Scale`: UI scale (`0` = automatic).
- `ShowBackpackHint`: the small "[K] Recipe Book" hint shown with the backpack open.
- `TogglePinnedRecipes`: the key that hides / shows the pinned recipes (default `Shift+K`).
- `NotifyPinnedReady`: the message when everything for a pinned recipe is collected.
- `NotifyNewCraftable`: the message when what you picked up lets you craft something you've never made.
- `CheckForUpdates`: asks GitHub for the latest version number once per start. `false` turns it off.
- `SendErrorReports`: when the mod hits an error it sends a short report (error text, mod and game version, no
  personal data) so it can be fixed. `false` turns it off.

## Compatibility
- Tested on Green Hell **v2.9.5** (build 114117), Survival: single player and co-op (host + one friend).
- It changes no game files and doesn't touch your saves. Pinned recipes are stored in the config file.
- Co-op: works for the host and for friends who have the mod (each player's book and table are their own).
  Players without the mod are not affected.

## Changes
- **1.3.2**
  - When a newer version is out, a message shows it shortly after the game starts. The mod asks GitHub for the
    version number once per start and sends nothing about you; `CheckForUpdates = false` in the settings turns it
    off.
  - Fixed: the lower edge of the letters was cut off in the pinned list and in messages, and a long message under the list lost its end.
- **1.3.1**
  - Nothing personal in error reports any more, checked in the whole code with made-up players: names (Windows, PC,
    Steam, nicknames), IP addresses, Steam and other ids, mail addresses and folder paths are taken out of every
    text before it is sent.
  - No memory dumps are sent, and the report server no longer works out a city from the sender's address.
- **1.3.0**
  - Hints: **can make now** next to a missing ingredient you can craft from what you carry, and a message when you
    can craft something new (`NotifyNewCraftable` turns it off).
  - The mod's text in German, Spanish, Brazilian Portuguese and Simplified Chinese too (follows the game's language).
- **1.2.0**
  - The list shows how many times you can craft something right now (`ready x3`), the recipe page too.
  - Pinned recipes: "ready" when you have everything, a message the moment you've collected the last ingredient,
    **Shift+K** hides / shows them. Their box no longer cuts off the last ingredient.
  - The mod's text in Polish (when the game is in Polish).
  - Error reports (can be turned off), so problems players hit get fixed faster.
- **1.1.0**
  - Fixed: after switching between keyboard and gamepad, **K** stopped opening the book. BepInEx's hotkey check
    ignores a key while any other key or gamepad button counts as held; the mod now checks only K (and its modifiers).
  - Fixed: "Put on crafting table" with a weapon in your hands (e.g. the **Bow** for a Fire Bow) and the backpack
    closed could leave the crafting hands looping forever, with moving, turning and the inspection wheel (C) blocked.
    The mod now opens the backpack first and waits for the game, like crafting by hand.
  - Safety net: Craft never starts without the game's crafting mode, and if crafting still gets stuck the mod cancels
    it after 1.5 s and gives the ingredients back.
  - Messages are shown on screen after the book closes.
- **1.0.0**: first release.

## Uninstall
Delete `BepInEx\plugins\GreenHellCraftingHelper`.

## Credits
- Mod created by Claude (Anthropic AI) for [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull), who
  publishes it.
- BepInEx and HarmonyX by the BepInEx team.
- Green Hell by Creepy Jar.

## License
© 2026 ImmortalSouull. All rights reserved — this mod is **not open source**. It is published only here on GitHub and on [Nexus Mods](https://www.nexusmods.com/greenhell/mods/145). You may play it, show it in videos and streams (name the mod, its author ImmortalSouull and the page you downloaded it from, with a link) and add it to Nexus Collections. Re-uploads, modified versions, translations and reusing the code need my permission — Discord: **immortal_souul**. Full terms: [LICENSE](LICENSE); third-party parts: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
