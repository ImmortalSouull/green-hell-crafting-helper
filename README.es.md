<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="green-hell-crafting-helper" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/green-hell-crafting-helper/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/green-hell-crafting-helper?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Green%20Hell-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/greenhell/mods/145"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · **Español** · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

Green Hell no te deja ver las recetas hasta que las has fabricado. En muchas reseñas negativas de Steam se repite que
necesitas una wiki o YouTube en una segunda pantalla solo para saber qué poner en la mesa de fabricación.

Crafting Helper añade al juego un **libro de recetas**:

| | |
|---|---|
| **K** | Abre / cierra el libro de recetas (en cualquier momento: caminando o con la mochila abierta). |
| **Buscar** | Escribe un objeto **o un ingrediente**: «piedra» encuentra todas las recetas que usan piedra. |
| **Puedo fabricar ya** | Muestra solo lo que puedes hacer ahora con tu mochila (y lo que llevas en la mano) y cuántas veces (`listo x3`). |
| **Ingredientes** | Muestra `tienes / necesitas` de cada ingrediente. Si un ingrediente tiene receta, haz clic en **receta** para ir a ella. La lista **Se usa para** muestra para qué sirve un objeto. |
| **Poner en la mesa** | Un clic pone todos los ingredientes en la mesa de fabricación, también objetos pesados que lleves, como palos largos. Luego solo pulsa **Fabricar**. |
| **Fijar en pantalla** | Fija hasta 5 recetas. Se quedan en pantalla con las cantidades `tienes / necesitas` al momento, un aviso te dice cuando tienes todo y **Mayús+K** las oculta / muestra. |
| **Construcción** | Construcciones (refugios, fuego, soportes...) con lo que necesitan. |

- Las recetas bloqueadas (planos que aún no has encontrado) se marcan como **bloqueadas**.
- **Pistas:** un ingrediente que te falta y que puedes fabricar ya con lo que llevas se marca con **puedes hacerlo**.
  Cuando lo que recoges te permite fabricar algo que nunca has hecho, aparece un aviso
  («Nuevo: ya puedes fabricar ... [K]»).
- Usa los nombres e iconos del propio juego, así que sigue el idioma del juego. El texto del mod también está en español.
- Esc primero borra la búsqueda y luego cierra el libro. Con el libro abierto, las teclas no activan acciones del juego.

## Instalación
**Lo más fácil:** descarga `GreenHellCraftingHelper-<versión>-with-BepInEx.zip` y descomprímelo en la carpeta de Green
Hell (junto a `GH.exe`). Contiene BepInEx y el mod. Inicia el juego y pulsa **K**.

**A mano:**
1. Instala **BepInEx 5** (x64): descarga `BepInEx_win_x64_5.4.23.x.zip` de las
   [versiones de BepInEx](https://github.com/BepInEx/BepInEx/releases) y descomprímelo en la carpeta de Green Hell (junto a
   `GH.exe`). Inicia el juego una vez y ciérralo.
2. Copia la carpeta `GreenHellCraftingHelper` en `Green Hell\BepInEx\plugins\`.
3. Inicia el juego y pulsa **K**.

## Ajustes
`Green Hell\BepInEx\config\immortalsouul.greenhell.craftinghelper.cfg` (se crea en el primer inicio):
- `OpenRecipeBook`: la tecla (por defecto `K`).
- `ShowAllRecipes`: `true` muestra todas las recetas del juego; `false` solo las que ya están en tu cuaderno (sin spoilers).
- `Scale`: tamaño de la interfaz (`0` = automático).
- `ShowBackpackHint`: el pequeño aviso «[K] Libro de recetas» con la mochila abierta.
- `TogglePinnedRecipes`: la tecla que oculta / muestra las recetas fijadas (por defecto `Shift+K`).
- `NotifyPinnedReady`: el aviso cuando tienes todo para una receta fijada.
- `NotifyNewCraftable`: el aviso cuando lo que recogiste te permite fabricar algo que nunca has hecho.
- `CheckForUpdates`: pregunta a GitHub una vez por inicio cuál es la última versión. `false` lo desactiva.
- `SendErrorReports`: cuando el mod tiene un error envía un informe breve (texto del error, versión del mod y del juego,
  sin datos personales) para poder arreglarlo. `false` lo desactiva.

## Compatibilidad
- Probado en Green Hell **v2.9.5** (build 114117), Supervivencia: en solitario y en cooperativo (anfitrión + un amigo).
- No cambia archivos del juego ni toca tus partidas. Las recetas fijadas se guardan en el archivo de configuración.
- Cooperativo: funciona para el anfitrión y para los amigos que tengan el mod (cada uno tiene su libro y su mesa). A los
  jugadores sin el mod no les afecta.

## Cambios
Consulta la [página en inglés](README.md#changes).

## Desinstalar
Borra `BepInEx\plugins\GreenHellCraftingHelper`.

## Créditos
- Mod creado por Claude (IA de Anthropic) para [ImmortalSouull](https://www.nexusmods.com/profile/ImmortalSouull), que lo publica.
- BepInEx y HarmonyX del equipo de BepInEx.
- Green Hell de Creepy Jar.

## Licencia
© 2026 ImmortalSouull. Todos los derechos reservados — este mod **no es de código abierto**. Solo se publica aquí en GitHub y en [Nexus Mods](https://www.nexusmods.com/greenhell/mods/145). Puedes jugarlo, mostrarlo en vídeos y directos (indica el mod, su autor ImmortalSouull y la página de donde lo descargaste, con enlace) y añadirlo a Nexus Collections. Volver a subirlo, versiones modificadas, traducciones y reutilizar el código requieren mi permiso — Discord: **immortal_souul**. Condiciones completas: [LICENSE](LICENSE); partes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
