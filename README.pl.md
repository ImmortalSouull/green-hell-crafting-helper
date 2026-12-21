<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="green-hell-crafting-helper" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/green-hell-crafting-helper/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/green-hell-crafting-helper?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Green%20Hell-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/greenhell/mods/145"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · **Polski** · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)


W Green Hell nie da się podejrzeć przepisu, dopóki go nie wytworzysz. Częsta skarga w świeżych negatywnych recenzjach
na Steam: żeby wiedzieć, co położyć na stole rzemieślniczym, trzeba mieć wiki albo YouTube na drugim ekranie.

Crafting Helper dodaje do gry **księgę przepisów**:

| | |
|---|---|
| **K** | Otwórz / zamknij księgę przepisów (w każdej chwili: podczas chodzenia lub z otwartym plecakiem). |
| **Szukaj** | Wpisz przedmiot **lub składnik**: „kamień” znajdzie każdy przepis, który używa kamienia. |
| **Można zrobić teraz** | Pokazuje tylko to, co możesz zrobić od razu z plecaka (i z tego, co trzymasz), oraz ile razy (`gotowe x3`). |
| **Składniki** | Pokazuje `masz / potrzeba` dla każdego składnika. Jeśli składnik ma własny przepis, kliknij **przepis**, aby do niego przejść. Lista **Używane do** pokazuje, do czego służy przedmiot. |
| **Połóż na stole** | Jedno kliknięcie kładzie wszystkie składniki na stole rzemieślniczym, także ciężkie przedmioty, które niesiesz, np. długie kije. Potem wystarczy nacisnąć **Wytwórz**. |
| **Przypnij do ekranu** | Przypnij do 5 przepisów. Zostają na ekranie z bieżącymi licznikami `masz / potrzeba`, gdy zbierasz; gdy masz już wszystko, pojawi się komunikat, a **Shift+K** je ukrywa / pokazuje. |
| **Budowanie** | Konstrukcje (schronienia, ognisko, stojaki...) z tym, czego wymagają. |

- Zablokowane przepisy (plany, których nie znalazłeś) są oznaczone jako **zablokowane**.
- **Podpowiedzi:** brakujący składnik, który możesz zrobić od razu z tego, co masz, jest oznaczony **możesz zrobić**.
  Gdy to, co podniesiesz, pozwala zrobić coś, czego jeszcze nie robiłeś, pojawia się komunikat
  („Nowość: możesz już zrobić ... [K]”).
- Używa nazw i ikon przedmiotów z samej gry, więc podąża za językiem gry. Własne teksty moda są po angielsku,
  rosyjsku, polsku, niemiecku, hiszpańsku, brazylijsku-portugalsku i chińsku (uproszczonym).
- Esc najpierw czyści wyszukiwanie, potem zamyka księgę. Gdy księga jest otwarta, klawisze nie wywołują akcji gry.

## Instalacja
**Najprościej:** pobierz `GreenHellCraftingHelper-<wersja>-with-BepInEx.zip` i rozpakuj do folderu Green Hell
(obok `GH.exe`). W środku jest BepInEx i mod. Uruchom grę i naciśnij **K**.

**Ręcznie:**
1. Zainstaluj **BepInEx 5** (x64): pobierz `BepInEx_win_x64_5.4.23.x.zip` z
   [wydań BepInEx](https://github.com/BepInEx/BepInEx/releases) i rozpakuj do folderu Green Hell (obok `GH.exe`).
   Uruchom grę raz i wyjdź.
2. Skopiuj folder `GreenHellCraftingHelper` do `Green Hell\BepInEx\plugins\`.
3. Uruchom grę i naciśnij **K**.

## Ustawienia
`Green Hell\BepInEx\config\immortalsouul.greenhell.craftinghelper.cfg` (tworzony po pierwszym uruchomieniu):
- `OpenRecipeBook`: klawisz (domyślnie `K`).
- `ShowAllRecipes`: `true` pokazuje każdy przepis w grze. `false` pokazuje tylko przepisy już zapisane w notatniku
  (bez spoilerów).
- `Scale`: skala interfejsu (`0` = automatyczna).
- `ShowBackpackHint`: mała podpowiedź „[K] Księga przepisów” przy otwartym plecaku.
- `TogglePinnedRecipes`: klawisz, który ukrywa / pokazuje przypięte przepisy (domyślnie `Shift+K`).
- `NotifyPinnedReady`: komunikat, gdy zebrano wszystko do przypiętego przepisu.
- `NotifyNewCraftable`: komunikat, gdy to, co podniosłeś, pozwala zrobić coś, czego jeszcze nie robiłeś.
- `CheckForUpdates`: raz na uruchomienie pyta GitHub o numer najnowszej wersji. `false` to wyłącza.
- `SendErrorReports`: przy błędzie mod wysyła krótki raport (treść błędu, wersje moda i gry, bez danych
  osobowych), żeby go naprawić. `false` wyłącza.

## Zgodność
- Sprawdzone na Green Hell **v2.9.5** (build 114117), Przetrwanie: gra jednoosobowa i kooperacja (host + znajomy).
- Nie zmienia żadnych plików gry i nie dotyka Twoich zapisów. Przypięte przepisy są zapisywane w pliku konfiguracji.
- Kooperacja: działa u hosta i u znajomych, którzy mają mod (każdy gracz ma własną księgę i stół). Gracze bez moda
  nic nie zauważą.

## Zmiany
- **1.3.2**
  - Gdy wyjdzie nowsza wersja, krótko po uruchomieniu gry pojawi się komunikat. Mod raz na uruchomienie pyta
    GitHub o numer wersji i nie wysyła niczego o tobie; `CheckForUpdates = false` w ustawieniach wyłącza
    sprawdzanie.
  - Poprawione: na przypiętej liście i w komunikatach ucinało dół liter, a długi komunikat pod listą tracił koniec.
- **1.3.1**
  - W raportach błędów nie ma już niczego osobistego, sprawdzone w całym kodzie na zmyślonych graczach: nazwy
    (Windows, PC, Steam, nicki), adresy IP, Steam ID i inne numery, adresy e-mail i ścieżki folderów są usuwane z
    każdego tekstu przed wysłaniem.
  - Zrzuty pamięci nie są wysyłane, a serwer raportów nie ustala już miasta na podstawie adresu nadawcy.
- **1.3.0**
  - Podpowiedzi: **możesz zrobić** przy brakującym składniku, który zrobisz z tego, co masz, i komunikat, gdy możesz
    zrobić coś nowego (`NotifyNewCraftable` go wyłącza).
  - Teksty moda także po niemiecku, hiszpańsku, brazylijsku-portugalsku i chińsku uproszczonym (według języka gry).
- **1.2.0**
  - Lista pokazuje, ile razy możesz coś teraz zrobić (`gotowe x3`), strona przepisu też.
  - Przypięte przepisy: „gotowe”, gdy masz wszystko, komunikat w chwili zebrania ostatniego składnika,
    **Shift+K** je ukrywa / pokazuje. Ramka nie ucina już ostatniego składnika.
  - Teksty moda po polsku (gdy gra jest po polsku).
  - Raporty błędów (można wyłączyć), żeby szybciej naprawiać to, na co trafiają gracze.
- **1.1.0**
  - Naprawione: po przełączeniu między klawiaturą a padem **K** przestawało otwierać księgę. Sprawdzanie skrótu w
    BepInEx nie działa, gdy wciśnięty jest jakikolwiek inny klawisz lub przycisk pada; mod sprawdza teraz tylko K.
  - Naprawione: „Połóż na stole” z bronią w rękach (np. **łuk** do Fire Bow) przy zamkniętym plecaku mogło zostawić
    niekończącą się animację wytwarzania, z zablokowanym ruchem, obracaniem i kołem oględzin (C). Mod najpierw
    otwiera plecak i czeka na grę, jak przy ręcznym wytwarzaniu.
  - Zabezpieczenie: „Wytwórz” nie startuje bez trybu wytwarzania gry, a jeśli wytwarzanie i tak się zawiesi, mod po
    1,5 s je anuluje i oddaje składniki.
  - Komunikaty są widoczne także po zamknięciu księgi.
- **1.0.0**: pierwsze wydanie.

## Odinstalowanie
Usuń `BepInEx\plugins\GreenHellCraftingHelper`.

## Podziękowania
- Mod stworzony przez Claude (AI od Anthropic) dla [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull),
  który go publikuje.
- BepInEx i HarmonyX — zespół BepInEx.
- Green Hell — Creepy Jar.

Tłumaczenie przygotowane przy pomocy AI.

## Licencja
© 2026 ImmortalSouull. Wszelkie prawa zastrzeżone — ten mod **nie jest open source**. Publikuję go tylko tutaj, na GitHubie, i na [Nexus Mods](https://www.nexusmods.com/greenhell/mods/145). Możesz w niego grać, pokazywać go w filmach i na streamach (podając nazwę moda, autora ImmortalSouull i link do strony, z której go pobrano) oraz dodawać go do kolekcji Nexus. Ponowne wrzucanie, zmienione wersje, tłumaczenia i używanie kodu wymagają mojej zgody — Discord: **immortal_souul**. Pełne warunki: [LICENSE](LICENSE); komponenty innych autorów: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
