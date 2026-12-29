# v0.1.0 · 2026-10-17

# AI Lookup v0.1.0

Primera versión del plugin **AI Lookup** para KOReader: al seleccionar una
palabra o frase mientras lees, consulta a una IA gratuita su significado
general y su significado dentro del contexto (el párrafo donde aparece), y
muestra la respuesta en un visor desplazable.

## Características

- Botón **AI Lookup** en el menú de resaltado de KOReader.
- Envía la palabra/frase seleccionada, el contexto cercano (palabras
  anteriores y posteriores) y el título/autor del libro.
- Explica el significado general y el significado en contexto, en el idioma
  que elijas.
- Proveedor por defecto: **Groq** (gratis, sin tarjeta), modelo
  `llama-3.3-70b-versatile`. Compatible con cualquier API estilo OpenAI
  (Gemini, OpenRouter, etc.).
- Ajustes en **Buscar → AI Lookup settings**: API key, modelo, endpoint,
  idioma y número de palabras de contexto.
- Resultado en un visor con botón **Copy**.
- Multiplataforma: **Kindle, Kobo, PocketBook y Android**.

## Instalación

Con git, desde la carpeta `plugins` de KOReader:

    git clone https://github.com/jpestanasalinas/ai_lookup.koplugin.git

O descarga `ai_lookup.koplugin.zip` de esta release, extráelo en `plugins/` y
reinicia KOReader.

## Requisitos

- Una API key gratuita de Groq: https://console.groq.com/keys

## Notas

- En Android la consulta se hace en primer plano para evitar un problema
  conocido de `fork()` en KOReader.
