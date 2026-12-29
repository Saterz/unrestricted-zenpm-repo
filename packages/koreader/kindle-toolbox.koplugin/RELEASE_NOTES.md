# v0.4.0 · 2026-12-13

El repaso deja de ser un espejo: **lo que marcás en el celular ahora se guarda en el Kindle**.

## Instalación

1. Descargá `toolbox-0.4.0.zip`.
2. Descomprimilo dentro de `koreader/plugins/` (reemplaza la versión anterior).
3. Reiniciá KOReader.

## Qué cambia

Antes, responder una tarjeta en el celular solo dejaba una marca en `toolbox/progreso.json`. KOReader no se enteraba: la palabra seguía pendiente en el lector y el algoritmo de repetición espaciada nunca corría.

Ahora cada respuesta hace un `UPDATE` en `vocabulary_builder.sqlite3`, con el **mismo algoritmo de intervalos** que usa KOReader:

| Racha tras responder | Próximo repaso |
|---|---|
| 0 | +5 min |
| 1 | +30 min |
| 2 | +12 h |
| 3 | +24 h |
| 4 | +48 h |
| 5 | +96 h |
| 6 | +7 días |
| 7 | +15 días |
| ≥ 8 | +30 días × 2^(racha−8), techo de 6 doblajes |

Acertar sube la racha; fallar la vuelve a cero. Las estrellitas del Vocabulary Builder se mueven desde el celular.

## Las tres guardas

Sabemos que escribir en la base de otro plugin es delicado, así que no lo hacemos a ciegas:

1. **Respaldo previo obligatorio.** Copia consistente con `VACUUM INTO` en `toolbox/respaldos/`, una por día, se conservan 5. Si no se puede respaldar, no se escribe.
2. **Versión de esquema.** Si `PRAGMA user_version` no es `20240905`, no se escribe: no adivinamos columnas.
3. **Concurrencia.** Si el diálogo del Vocabulary Builder está abierto en el lector, no se escribe. KOReader acumula cambios en memoria y los vuelca al cerrar; escribir en ese momento es pedir que te pise.

Se puede desactivar en cualquier momento desde el panel del Kindle: **Activar/desactivar escritura**.

## Si algo sale mal

Con KOReader cerrado, copiá el último archivo de `toolbox/respaldos/` encima de `vocabulary_builder.sqlite3`. Las instrucciones están en el README.

## Honestidad obligatoria

Esta es la función más delicada del proyecto y **todavía no se probó en un dispositivo real**. El SQL se validó contra una base con el esquema exacto de KOReader (incluido el caso de palabras con apóstrofo), y los intervalos se compararon contra `gotOrForgot` para rachas de 0 a 40, pero falta la prueba de fuego en hardware. Si la vas a usar con un historial que te importa, dejá el interruptor apagado hasta que alguien reporte que anda.

## Compatibilidad de la API

`POST /api/progreso` ahora devuelve `kindle`, `racha`, `repasos` y `proximo`; si falló, `motivo`. `sabia` tiene que ser un booleano JSON. Ver [docs/API.md](https://github.com/antuanetho/kindle-toolbox/blob/main/docs/API.md).

# v0.3.0 · 2026-12-13

Primera versión con **definiciones**: las tarjetas ya no muestran solo la palabra y su contexto, sino el significado del diccionario que tenés instalado en KOReader.

## Instalación

1. Descargá `toolbox-0.3.0.zip` de los archivos de abajo.
2. Descomprimilo dentro de `koreader/plugins/`.
3. Reiniciá KOReader.

Aparece en **Herramientas → Toolbox** (o *More tools*).

## Qué trae

- **Flashcards**: levanta un servidor HTTP en el lector y sirve las palabras de tu Vocabulary Builder al navegador del celular, con PIN de 6 dígitos y código QR.
- **Definiciones automáticas**: al dar vuelta una tarjeta se consulta el diccionario con el mismo binario `sdcv` que usa KOReader, así que el significado es idéntico al que ves al tocar una palabra en el libro. Después queda cacheado.
- **Reloj**, **Notas** y **Sistema**.
- **API JSON** documentada en [`docs/API.md`](https://github.com/antuanetho/kindle-toolbox/blob/main/docs/API.md), pensada para una app Android.

## Cambios de esta versión

- Nuevo endpoint `GET /api/definir?palabra=…`.
- `/api/mazo` adjunta solo definiciones ya cacheadas: nunca lanza procesos por cada palabra del mazo.
- La app web pide la definición al dar vuelta cada tarjeta, de a una.
- Opción "Vaciar caché de definiciones" en el panel del lector.

## Antes de quejarse

- Probado en **un solo modelo**: Kindle Basic 2024 (11.ª gen). Si lo probás en un Kobo, PocketBook o Android, contá cómo fue en *Issues*.
- La primera consulta de cada palabra bloquea el lector entre 100 ms y 2 s. El celular no lo nota porque está esperando la respuesta.
- El servidor se apaga solo si el equipo se suspende o KOReader se cierra. Es a propósito.
