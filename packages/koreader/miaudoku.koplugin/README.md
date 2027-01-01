# MiauDoku para KOReader 🐱

[![Descargas](https://img.shields.io/github/downloads/zoirethl/miaudoku/total?label=descargas&color=ff69b4)](https://github.com/zoirethl/miaudoku/releases)

> **Versión alpha** — probada en un PocketBook Verse Pro Color.
> Buscamos personas que la prueben en otros lectores (Kobo, Kindle con
> KOReader, otros PocketBook, Android…) y nos cuenten qué tal va.
> Si algo se ve mal en tu lector, abre un *issue* en este repositorio.

Un jueguito de lógica con gatitos para tu lector con [KOReader](https://koreader.rocks/):
coloca **un gatito en cada fila, cada columna y cada región de color**,
sin que dos gatitos se toquen, ni siquiera en diagonal.

![Tablero](previews/preview-board.png)

## Cómo se juega

1. El tablero está dividido en regiones de colores (con patrones de
   líneas, para distinguirlas también en blanco y negro).
2. Tienes que colocar **un solo gatito en cada fila**, **uno en cada
   columna** y **uno en cada región**.
3. Dos gatitos **no pueden tocarse**, ni siquiera en diagonal.
4. Toca una casilla para marcarla con **×** (ahí seguro que no va un
   gato), tócala otra vez para poner un **gatito** y otra vez para
   vaciarla.
5. Si dos gatitos se molestan (misma fila, columna, región o se tocan),
   se marcan con un borde rojo.
6. Cuando todos los gatitos están bien puestos, ¡puzzle resuelto!
   Todos los puzzles tienen **una única solución**, así que siempre se
   puede llegar razonando, sin adivinar.

### Botones y ayudas

- **Niveles**: Fácil 6×6, Normal 7×7, Difícil 8×8, Experto 9×9,
  Maestro 10×10 y Leyenda 11×11.
- **Pista**: coloca un gatito correcto por ti.
- **Reiniciar**: vacía el tablero y empieza el puzzle de cero.
- **Nuevo**: otro puzzle al azar del mismo nivel (no repite los ya
  completados).
- **¿Mal puesto?**: te señala un gatito equivocado con una × pequeña
  en su esquina, sin darte la solución.
- **Ver aciertos**: ✓ pequeño en la esquina de cada gato bien puesto.
- **× automáticas**: al poner un gatito, marca solas las casillas
  donde ya no puede ir otro. Las × que pongas a mano nunca se borran.
- **Del día**: el puzzle del día, con racha de días seguidos.
- **Puzzles**: elige un puzzle por su número (✓ = ya resuelto).
- **Datos**: tus estadísticas, tiempos y progreso por nivel.
- **Medallas**: 25 logros en 5 categorías. Los que aún no tienes son
  **secretos** (medalla gris con "?"): se descubren al ganarlos, y al
  tocar una medalla ganada te cuenta por qué la conseguiste.
- **Pantalla: Auto / Color / Blanco y negro**: el modo automático
  detecta si tu lector es a color; también puedes forzarlo a mano.

> 💡 **Truco de refresco**: si alguna vez la pantalla se ve con
> residuos o fantasmas de la imagen anterior, alterna una vez entre
> **Blanco y negro** y **Color** con el selector de pantalla: eso
> refresca la pantalla y se ve limpia otra vez.

## Características

- **440 puzzles** con solución única: 6×6 a 10×10 (80 cada uno) y
  11×11 (40).
- Gatitos con fondo transparente sobre regiones de colores pastel
  con patrones de líneas: se distinguen igual de bien en e-ink en
  blanco y negro que en pantallas a color (Kaleido). En modo blanco
  y negro los gatitos se ven en escala de grises.
- Temporizador por puzzle, estadísticas con % completado y 25
  medallas secretas.
- **Puzzle del día** con racha de días seguidos.
- Guardado automático de tu partida, estadísticas y opciones.
- Sin animaciones y sin parpadeos al tocar, pensado para e-ink.

![Estadísticas](previews/preview-stats.png)
![Medallas](previews/preview-medallas.png)
![Victoria](previews/preview-victory.png)

## Instalación

### Desde una tienda de plugins de KOReader (recomendado)

MiauDoku se descubre en las tiendas comunitarias a través del topic
`koreader-plugin` de GitHub:

- **Storefront**: abre **Herramientas → Storefront**, busca
  **MiauDoku** e instálalo.
- **AppStore**: abre **Herramientas → App Store**, busca
  **MiauDoku** e instálalo.

Las actualizaciones te llegarán por el mismo sitio. Si una tienda
todavía no lo muestra, refresca su catálogo: puede tardar un poco en
indexar un repositorio nuevo.

### Manual

1. Descarga `miaudoku.koplugin.zip` de la última
   [release](../../releases) y descomprímelo.
2. Copia la carpeta `miaudoku.koplugin` dentro de la carpeta
   `koreader/plugins/` de tu lector (en PocketBook suele ser
   `applications/koreader/plugins/`).
3. Sal de KOReader del todo, vuelve a entrar y abre **MiauDoku**
   desde el menú de herramientas.

Tu partida y tus estadísticas se guardan en
`koreader/settings/miaudoku.lua`, así que actualizar el plugin no las borra.

## Donaciones ☕

MiauDoku es gratis y de código abierto. Si te gusta y quieres invitarme
a un café, puedes hacerlo en Ko-fi:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/P5P6YPR4G)

## Licencia

[AGPL-3.0](LICENSE), la misma que KOReader.

---

# MiauDoku for KOReader 🐱 (English)

> **Alpha version** — tested on a PocketBook Verse Pro Color.
> We are looking for testers on other readers (Kobo, Kindle running
> KOReader, other PocketBooks, Android…). If something looks wrong
> on your device, please open an issue in this repository.

A cute logic puzzle for your e-reader running [KOReader](https://koreader.rocks/):
place **one cat in every row, column and coloured region**, with no two
cats touching, not even diagonally. Every puzzle has a **unique solution**.

![Board](previews/preview-board.png)

## How to play

1. The board is divided into coloured regions (with line patterns, so
   they also read well in black & white).
2. Place **exactly one cat in every row**, **one in every column**
   and **one in every region**.
3. Cats **may not touch each other**, not even diagonally.
4. Tap a cell to mark it with **×** (no cat can go there), tap again
   to place a **cat**, and once more to clear it.
5. Cats that conflict (same row, column, region, or touching) get a
   red frame.
6. Place every cat correctly to solve the puzzle — no guessing needed.

### Buttons and helpers

- **Levels**: Easy 6×6 up to Legend 11×11 (the in-game UI is in Spanish).
- **Pista** (hint), **Reiniciar** (restart), **Nuevo** (new random
  puzzle, never repeats completed ones).
- **¿Mal puesto?** ("wrong cat?") flags a misplaced cat with a small
  corner × without giving away the solution.
- **Ver aciertos** shows a small ✓ on every correctly placed cat.
- **× automáticas** auto-marks cells where no other cat can go;
  your manual × marks are never removed.
- **Del día** is the daily puzzle with a day streak; **Puzzles** lets
  you pick a puzzle by number; **Datos** shows statistics; **Medallas**
  shows 25 secret achievements that are only revealed when earned.
- **Pantalla: Auto / Color / Blanco y negro** picks the display mode;
  Auto detects colour screens, or force it manually.

> 💡 **Refresh tip**: if the screen ever shows ghosting or leftovers
> from the previous image, switch once between **Blanco y negro** and
> **Color** with the display selector — that refreshes the screen
> cleanly.

## Features

- **440 puzzles** with a unique solution: 6×6 to 10×10 (80 each) and
  11×11 (40).
- Transparent cat sprites over pastel regions with line patterns,
  readable on both black & white and Kaleido colour e-ink; cats turn
  greyscale in black & white mode.
- Per-puzzle timer, statistics with completion %, 25 secret medals,
  daily puzzle with streak, puzzle picker, and automatic saving.
- No animations and no flicker on tap, made for e-ink.

**Install:** search for **MiauDoku** in the KOReader **Storefront** or
**AppStore** plugin (Tools menu), or download `miaudoku.koplugin.zip`
from [Releases](../../releases), unzip it and copy `miaudoku.koplugin`
into `koreader/plugins/`, then restart KOReader. If a store does not
show it yet, refresh its catalog — new repositories can take a while
to be indexed.

**Donations:** MiauDoku is free and open source. If you enjoy it, you can
buy me a coffee on Ko-fi: [![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/P5P6YPR4G)

**License:** [AGPL-3.0](LICENSE), same as KOReader.
