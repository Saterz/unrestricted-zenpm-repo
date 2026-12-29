# v0.7.1 · 2026-12-23

### Cambiado
- El README está ahora en inglés, con la versión en español en `README.es.md`.

### Corregido
- Con KOReader v2026.07 y v2026.07.1, el plugin comprueba ahora el certificado del servidor al enviar la API key y al descargar actualizaciones. Las versiones posteriores ya lo hacían; en las que no traen archivo de certificados (como v2026.03 y anteriores) sigue sin comprobarse.

Si aparece «certificate verify failed», revisa la fecha y la hora del dispositivo.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

# v0.7.0 · 2026-12-23

### Añadido
- Botón **AI Lookup** también en la ventana del diccionario (KOReader v2026.07 o posterior).
- Las respuestas se guardan: repetir una consulta las muestra al momento, sin conexión. Puedes volver a preguntar con **Ask again** o borrarlas desde el menú.

### Cambiado
- Los errores de la API (clave rechazada, modelo no encontrado, límite de uso, proveedor caído) se explican con un mensaje comprensible.
- La descarga de actualizaciones tiene ahora un tiempo máximo total de 120 segundos.
- Las peticiones HTTP se han reunido en un módulo común.

### Corregido
- Restaurar los ajustes por defecto ya no falla, y ahora pide confirmación.
- La actualización conserva el plugin y `configuration.lua` si algo sale mal o se cancela.
- El contexto recortado ya no pierde la selección ni parte caracteres.
- Las respuestas de la API con valores `null` ya no provocan errores.
- Se ignoran los espacios sobrantes en los ajustes (p. ej. al pegar la API key).
- Se avisa cuando `configuration.lua` tiene errores.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

# v0.6.0 · 2026-12-23

### Cambiado
- El estilo **Dictionary** muestra una entrada como la de un diccionario impreso, en una ventana propia: lema, etimología, acepciones numeradas, sinónimos, antónimos y sentido en el pasaje.
- El tamaño de letra es el de los diccionarios de KOReader.
- Con **Output format: Plain text** la misma entrada se muestra sin formato en el visor de texto.

El estilo **Explanation** no cambia.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

# v0.5.1 · 2026-11-15

### Añadido
- Opción **Output format** (\Formatted\ / \Plain text\) en ajustes y \output_format\ en \configuration.lua\ para dispositivos cuyo visor muestra etiquetas HTML en crudo (p. ej. Kindle Paperwhite 5).

Resuelve #4.

# v0.5.0 · 2026-10-19

## AI Lookup v0.5.0

Nuevo estilo de respuesta tipo diccionario, con formato nativo de KOReader.

### Anadido
- **Answer style** en los ajustes: Dictionary (por defecto) o Explanation (comportamiento anterior).
- Respuestas en estilo diccionario con seis campos: definicion, categoria gramatical, etimologia, ejemplo, sinonimos y sentido en este contexto.
- Formato nativo: termino y etiquetas en **negrita**, ejemplo en *cursiva* y listas con vinetas (sin asteriscos ni Markdown visible).
- Etiquetas de los campos traducidas al idioma de respuesta (los 31 idiomas del selector).

### Notas
- El boton Copy copia el texto ya limpio, sin marcas de formato.
- Se mantiene el modo Explicacion para quien prefiera el estilo anterior.

Resuelve #5.
