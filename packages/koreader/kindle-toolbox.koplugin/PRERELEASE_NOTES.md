# v0.8.1 · 2026-12-16

## Arreglo al reabrir Flashcards

La 0.8.1 corrige un error concreto: al salir de **Flashcards**, agregar una
palabra y volver a entrar, el plugin podía mostrar *"no se pudo iniciar el
servidor… address already in use"*.

El servidor cerraba el socket TCP al detenerse y, en el Kindle, el puerto
seguía tomado un instante; al reabrir se pedía de nuevo y el sistema lo
rechazaba. Ahora el socket **se conserva y se reutiliza** entre *detener* y
*reabrir*, así no hay que volver a pedir el puerto. Si el socket ya no existe
(por ejemplo, porque KOReader lo cerró al suspender), se crea uno nuevo, y si
el primer intento falla se reintenta hasta tres veces, con 2 segundos entre
intento e intento.

### Qué cambia

- Reabrir Flashcards después de agregar una palabra ya no falla con
  `address already in use`.
- El socket se cierra de verdad solo cuando se descarta la instancia por un
  error, no en cada detención.
- El auto-apagado a los 30 minutos sigue funcionando: se saca el servidor del
  bucle de KOReader y se cierran los puertos del firewall, pero el socket queda
  listo para reabrir sin conflictos.

### Instalación

1. Descomprimí `toolbox-0.8.1.zip` en `koreader/plugins/` (reemplazando lo
   anterior) y reiniciá KOReader.
2. Instalá `toolbox-app-0.8.1.apk` en el teléfono.
3. Abrí **Flashcards** en el lector y la app: el PIN de siempre alcanza.

> La app 0.8.1 es la 0.8.0 con la versión actualizada; la API no cambió. Sirve
> igual con un plugin 0.8.0 o posterior. La descarga de definiciones sigue
> necesitando **plugin 0.8.0 o posterior**.

### Beta

- El arreglo está verificado con pruebas Lua del ciclo abrir → detener →
  reabrir, pero **todavía falta confirmarlo en el Kindle real**. Se publica
  como beta.
- El resto de la 0.8.0 (copia local, cola de respuestas, sincronización y
  definiciones sin conexión) no cambia.

Notas completas en [`CHANGELOG.md`](../blob/main/CHANGELOG.md).

# v0.8.0 · 2026-12-15

## Repasar sin el Kindle

La 0.8.0 hace que el lector deje de ser necesario para el repaso diario. La app
guarda en el teléfono una copia de las palabras, los mazos, el progreso y las
definiciones; desde ahí se puede repasar con el Kindle apagado y sin red. La
conexión queda solo para **sincronizar** palabras nuevas y respuestas.

### Qué se puede hacer ahora

- **Repasar en modo avión.** Las palabras con su contexto, los mazos, *Mis
  errores* y las definiciones ya bajadas funcionan sin el lector encendido.
- **Las respuestas no se pierden.** Cada repaso se guarda primero en el
  teléfono. Si el Kindle está encendido viaja en el momento; si no, queda en
  una cola y se manda en la próxima sincronización.
- **Entrar sin conexión** desde la pantalla del PIN, o directo al inicio si ya
  hay datos guardados. Si el lector no responde, la app sigue sin conexión.
- **Sincronizar** desde Ajustes o al abrir la app, con estado, última vez y
  respuestas pendientes a la vista.
- **Descargar definiciones** en lotes desde Ajustes, empezando por las que
  vencen antes, con la opción de detener y retomar.
- La pantalla de fin avisa cuántas respuestas quedaron esperando al Kindle.

### Instalación

1. Descomprimí `toolbox-0.8.0.zip` en `koreader/plugins/` (reemplazando lo
   anterior) y reiniciá KOReader.
2. Instalá `toolbox-app-0.8.0.apk` en el teléfono.
3. Abrí **Flashcards** en el lector y la app: el PIN de siempre alcanza. La
   primera sincronización deja todo listo para repasar sin conexión.

> La descarga de definiciones necesita **plugin 0.8.0**. Las palabras, los mazos
> y el progreso se siguen sincronizando con un plugin 0.7.0.

### API

Se suma `POST /api/definiciones`: definiciones en lote (hasta 50 por pedido)
para bajarlas al teléfono. El cliente pide solo las palabras que no tiene y
repite con las que quedan. Todo está documentado en
[`docs/API.md`](../blob/main/docs/API.md).

### Beta

- **Sin probar en hardware todavía.** La copia local, la cola y la
  sincronización están cubiertas por pruebas JVM y `lintDebug` queda limpio,
  pero falta la prueba en un teléfono y un Kindle reales.
- El write-back al Vocabulary Builder sigue siendo la parte más delicada del
  proyecto: respaldo previo, verificación de esquema y bloqueo del caso
  concurrente, como en la 0.6.x y la 0.7.0.

Notas completas en [`CHANGELOG.md`](../blob/main/CHANGELOG.md).

# v0.7.0 · 2026-12-15

## Mazos, tandas y repaso hacia atrás

La 0.7.0 convierte el repaso en algo que se puede organizar: mazos guardados,
listas ordenadas, tandas con evaluación en el medio y la posibilidad de volver
a una tarjeta anterior y responderla otra vez.

### Qué se puede hacer ahora

- **Volver a tarjetas anteriores.** Durante el repaso, **← Anterior** vuelve a
  la tarjeta previa. Si la respondés de nuevo, se registra como otro repaso y
  los números de la ronda se recalculan.
- **Engranaje de ajustes** en el inicio: tamaño de tanda, mazos y listas.
- **Ver todas las palabras**, paginadas, con orden por **vencimiento,
  alfabético, libro o fecha**, y filtro por libro.
- **Mazos fijos**: *Todas las palabras* y *Mis errores* (las que fallaste en el
  último repaso). Se arman solos y no se editan.
- **Mazos guardados**: crear con las falladas, con las palabras de un libro,
  con todo el vocabulario o con una lista; renombrar, cambiar el tamaño de
  tanda y eliminar. Un mazo guarda una foto de palabras: no cambia solo en
  medio de una ronda.
- **Tandas**: si el mazo tiene más palabras que el tamaño elegido (10, 20, 50 o
  sin repartir), al terminar cada tanda ves la evaluación y podés seguir o
  **repetir solo las falladas**.
- **Guardar las falladas en un mazo** desde la pantalla final, con un toque.

### Instalación

1. Descomprimí `toolbox-0.7.0.zip` en `koreader/plugins/` (reemplazando lo
   anterior) y reiniciá KOReader.
2. Instalá `toolbox-app-0.7.0.apk` en el teléfono.
3. Abrí **Flashcards** en el lector y la app: el PIN de siempre alcanza.

> Las funciones nuevas necesitan **plugin 0.7.0 y app 0.7.0**. La app 0.7.0
> tolera un plugin 0.6.x y cae al mazo clásico; la web sigue con el repaso
> simple.

### API

Se suman `GET /api/mazos`, `POST /api/mazos`, `GET/PATCH/DELETE
/api/mazos/:id` y `GET /api/palabras` (paginado). `GET /api/mazo` acepta `mazo`
y `orden` y devuelve `nombre` y `faltantes`. `POST /api/progreso` guarda
`ultimaSabia`, que es lo que arma *Mis errores*. Todo está documentado en
[`docs/API.md`](../blob/main/docs/API.md).

### Beta

- **Sin probar en hardware todavía.** Los mazos, las tandas y el volver atrás
  están cubiertos por pruebas de los módulos Lua y 37 pruebas JVM, y
  `lintDebug` queda limpio, pero falta la prueba en un Kindle real.
- El write-back al Vocabulary Builder sigue siendo la parte más delicada del
  proyecto: respaldo previo, verificación de esquema y bloqueo del caso
  concurrente, como en la 0.6.x.

Notas completas en [`CHANGELOG.md`](../blob/main/CHANGELOG.md).

# v0.6.1 · 2026-12-14

## Arreglo: el menú Toolbox ya no cierra KOReader

Si tocabas cualquier entrada del menú **Toolbox** en KOReader 2025/2026, el
lector se cerraba de golpe y volvía a la pantalla de inicio. En `crash.log`
quedaba así:

```
./luajit: plugins/toolbox.koplugin/main.lua:120:
    attempt to call method 'model' (a string value)
stack traceback:
    plugins/toolbox.koplugin/main.lua:120: in function 'acercaDe'
    plugins/toolbox.koplugin/main.lua:81: in function 'callback'
```

### Qué pasaba

KOReader cambió la forma de preguntar el modelo del equipo:

| Versión | Cómo se leía |
| --- | --- |
| Antiguas | `Device:getModel()` (método) |
| Intermedias | `Device:model()` (método) |
| 2025/2026 | `Device.model` (**campo de texto**) |

El plugin usaba `Device:model()`. En `v2026.07.1` `model` ya es un texto
(`"KindleBasic5"`), así que llamarlo como función lanzaba el error y KOReader se
abortaba. Y como ese dato lo pide **Acerca de Toolbox**, fallaba *cualquier*
entrada del menú, no una herramienta puntual.

### Cómo se arregló

- Nuevo `toolbox/dispositivo.lua`: prueba las tres variantes y **solo llama a lo
  que de verdad es función**; si ninguna existe, devuelve `"desconocido"`.
- Lo usan *Acerca de Toolbox*, la herramienta *Sistema*, el panel de Flashcards
  y la respuesta de descubrimiento UDP.
- `hasFrontlight`, `hasKeys` e `isKindle` pasan por el mismo helper (en
  `v2026.07.1` siguen siendo funciones, pero si alguna versión las vuelve
  campos, ya no rompe), igual que el tamaño de pantalla.

### Instalación

1. Descomprimí `toolbox-0.6.1.zip` en `koreader/plugins/` (reemplazando lo
   anterior) y reiniciá KOReader.
2. La app **no cambió**: seguí usando `toolbox-app-0.6.0.apk` de la release
   0.6.0. La API, el PIN y el descubrimiento son los mismos.

> Si venías de 0.6.0 y te quedaron `reloj.lua` o `notas.lua` dentro de
> `plugins/toolbox.koplugin/toolbox/herramientas/`, el zip no los borra: eliminá
> esos dos archivos a mano. No hacen daño, pero ya no se usan.

Notas completas en [`CHANGELOG.md`](../blob/main/CHANGELOG.md). Sigue siendo
**beta**: está probado en un Kindle Basic 2024 con KOReader `v2026.07.1`.

# v0.6.0 · 2026-12-14

Toolbox 0.6.0: el PIN y nada más. La app encuentra el Kindle sola en la red, se acuerda de la sesión y el servidor del lector se apaga solo cuando no se usa.

## Qué cambia

- **Solo hace falta el PIN.** La app difunde una consulta UDP en la red local, el plugin contesta dónde está y la app se conecta. Al sexto dígito entra sola.
- **La sesión queda guardada.** Ni dirección ni PIN: reabrir la app entra directo, aunque el Kindle se haya suspendido. Si el router le dio otra IP al lector, lo vuelve a encontrar.
- **El PIN ya no cambia en cada arranque.** Queda en `toolbox/ajustes.json` y se rota desde el panel (**Cambiar PIN**).
- **Menos gasto en el Kindle.** Además de apagarse al suspender, al entrar en standby o al salir de KOReader, el servidor se apaga **a los 30 minutos sin pedidos**. El descubrimiento no agrega temporizadores ni hilos: usa el mismo bucle de KOReader.
- **Se van Reloj y Notas**; quedan Sistema y Flashcards. **Se va el código QR**: la dirección sigue visible para el navegador, pero la app ya no lo necesita.
- **Android 17**: la app pide el permiso de red local (`ACCESS_LOCAL_NETWORK`) al abrir; sin él no puede hablar con el lector.

## Instalar el plugin

1. Descargá `toolbox-0.6.0.zip`.
2. Descomprimilo dentro de `koreader/plugins/` y reiniciá KOReader (en un Kindle, `/mnt/us/koreader/plugins/`).

Si venías de 0.4.0, al abrir Flashcards una vez se genera el PIN definitivo y ya no cambia más.

## Instalar la app

1. Descargá `toolbox-app-0.6.0.apk`.
2. Abrilo en el teléfono y aceptá instalar desde esa fuente (Android 8.0 o superior).
3. En el Kindle: **Herramientas → Toolbox → Flashcards**. La app lo encuentra sola; escribí el PIN una vez.

## La letra chica

- **Beta las dos partes**: nada de esto se probó todavía en un teléfono real, y la escritura de vuelta tampoco en hardware. Si algo falla, un `adb logcat` o las últimas líneas de `koreader.log` alcanzan para ubicarlo.
- **Tradeoff del auto-apagado**: si volvés después de media hora, abrí Flashcards y tocá **Buscar de nuevo**. El PIN sigue guardado: no hay que escribirlo otra vez.
- **Redes que bloquean la difusión** (invitados, aislamiento de clientes): aparece **Escribir la dirección a mano** como salida de emergencia.
- El APK está firmado con la clave de depuración, igual que en 0.5.0.
- 24 pruebas unitarias y `lintDebug` sin avisos; CI en verde (`luacheck` y `Android`).

Qué consume el servidor mientras está encendido y por qué el diseño apunta a apagarlo está explicado en el README, sección **Consumo y batería**.
