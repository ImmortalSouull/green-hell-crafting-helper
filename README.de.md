<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="green-hell-crafting-helper" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/green-hell-crafting-helper/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/green-hell-crafting-helper?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Green%20Hell-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/greenhell/mods/145"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · **Deutsch** · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

In Green Hell siehst du Rezepte erst, wenn du sie hergestellt hast. In negativen Steam-Rezensionen heißt es oft, man
brauche ein Wiki oder YouTube auf einem zweiten Bildschirm, nur um zu wissen, was auf den Werktisch gehört.

Crafting Helper fügt ein **Rezeptbuch** ins Spiel ein:

| | |
|---|---|
| **K** | Rezeptbuch öffnen / schließen (jederzeit: beim Laufen oder mit offenem Rucksack). |
| **Suche** | Tippe einen Gegenstand **oder eine Zutat** ein: „Stein“ findet jedes Rezept mit Stein. |
| **Jetzt herstellbar** | Zeigt nur, was du jetzt aus deinem Rucksack (und dem, was du hältst) bauen kannst, und wie oft (`bereit x3`). |
| **Zutaten** | Zeigt `vorhanden / nötig` für jede Zutat. Hat eine Zutat ein eigenes Rezept, führt **Rezept** dorthin. Die Liste **Wird verwendet für** zeigt, wofür ein Gegenstand gut ist. |
| **Auf den Werktisch legen** | Ein Klick legt alle Zutaten auf den Werktisch, auch schwere Dinge, die du trägst, wie lange Stöcke. Dann nur noch **Herstellen** drücken. |
| **Anheften** | Bis zu 5 Rezepte anheften. Sie bleiben mit aktuellen `vorhanden / nötig`-Zahlen auf dem Bildschirm, eine Meldung sagt, wenn alles da ist, und **Umschalt+K** blendet sie aus / ein. |
| **Bauen** | Bauwerke (Unterstände, Feuer, Gestelle...) mit ihrem Bedarf. |

- Gesperrte Rezepte (Baupläne, die du noch nicht gefunden hast) sind als **gesperrt** markiert.
- **Hinweise:** Eine fehlende Zutat, die du jetzt aus deinem Inventar herstellen kannst, ist mit **jetzt machbar**
  markiert. Wenn das Aufgesammelte etwas ermöglicht, das du noch nie hergestellt hast, kommt eine Meldung
  („Neu: du kannst jetzt herstellen ... [K]“).
- Nutzt die Namen und Symbole des Spiels selbst und folgt so der Spielsprache. Auch der Text der Mod ist auf Deutsch.
- Esc leert zuerst die Suche und schließt dann das Buch. Solange das Buch offen ist, lösen Tasten keine Spielaktionen aus.

## Installation
**Am einfachsten:** `GreenHellCraftingHelper-<Version>-with-BepInEx.zip` herunterladen und in den Green-Hell-Ordner
entpacken (neben `GH.exe`). Darin sind BepInEx und die Mod. Spiel starten und **K** drücken.

**Von Hand:**
1. **BepInEx 5** (x64) installieren: `BepInEx_win_x64_5.4.23.x.zip` von den
   [BepInEx-Releases](https://github.com/BepInEx/BepInEx/releases) laden und in den Green-Hell-Ordner (neben `GH.exe`)
   entpacken. Das Spiel einmal starten und beenden.
2. Den Ordner `GreenHellCraftingHelper` nach `Green Hell\BepInEx\plugins\` kopieren.
3. Spiel starten und **K** drücken.

## Einstellungen
`Green Hell\BepInEx\config\immortalsouul.greenhell.craftinghelper.cfg` (entsteht beim ersten Start):
- `OpenRecipeBook`: die Taste (Standard `K`).
- `ShowAllRecipes`: `true` zeigt jedes Rezept des Spiels, `false` nur Rezepte, die schon in deinem Notizbuch stehen (keine Spoiler).
- `Scale`: Größe der Oberfläche (`0` = automatisch).
- `ShowBackpackHint`: der kleine Hinweis „[K] Rezeptbuch“ bei offenem Rucksack.
- `TogglePinnedRecipes`: Taste zum Aus- / Einblenden der angehefteten Rezepte (Standard `Shift+K`).
- `NotifyPinnedReady`: die Meldung, wenn alles für ein angeheftetes Rezept gesammelt ist.
- `NotifyNewCraftable`: die Meldung, wenn du mit dem Aufgesammelten etwas herstellen kannst, das du noch nie gemacht hast.
- `CheckForUpdates`: fragt GitHub einmal pro Spielstart nach der neuesten Versionsnummer. `false` schaltet das ab.
- `SendErrorReports`: Bei einem Fehler sendet die Mod einen kurzen Bericht (Fehlertext, Mod- und Spielversion, keine
  persönlichen Daten), damit er behoben werden kann. `false` schaltet das ab.

## Kompatibilität
- Getestet mit Green Hell **v2.9.5** (Build 114117), Survival: allein und im Koop (Host + ein Freund).
- Ändert keine Spieldateien und fasst deine Spielstände nicht an. Angeheftete Rezepte stehen in der Konfigurationsdatei.
- Koop: funktioniert für den Host und für Freunde mit der Mod (jeder hat sein eigenes Buch und seinen Tisch). Spieler
  ohne Mod sind nicht betroffen.

## Änderungen
Siehe die [englische Seite](README.md#changes).

## Deinstallieren
`BepInEx\plugins\GreenHellCraftingHelper` löschen.

## Mitwirkende
- Mod erstellt von Claude (KI von Anthropic) für [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull), der sie veröffentlicht.
- BepInEx und HarmonyX vom BepInEx-Team.
- Green Hell von Creepy Jar.

## Lizenz
© 2026 ImmortalSouull. Alle Rechte vorbehalten — diese Mod ist **nicht Open Source**. Sie wird nur hier auf GitHub und auf [Nexus Mods](https://www.nexusmods.com/greenhell/mods/145) veröffentlicht. Du darfst sie spielen, in Videos und Streams zeigen (nenne die Mod, ihren Autor ImmortalSouull und die Seite, von der du sie geladen hast, mit Link) und sie zu Nexus Collections hinzufügen. Neu-Uploads, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes brauchen meine Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE); Teile Dritter: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
