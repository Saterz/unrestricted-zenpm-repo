# KOrekindle

Permite un acceso directo en el menú superior de KOReader al sitio [Rekindle](https://rekindle.ink/) utilizando el navegador nativo del sistema Kindle. **KOrekindle** es un plugin para [KOReader](https://github.com/koreader/koreader) diseñado específicamente para dispositivos Kindle. 

## Características

* **Integración en Menú:** Añade un botón de acceso directo en el menú de "Herramientas" de KOReader.
* **Arquitectura "Exit & Launch":** KOrekindle cierra KOReader limpiamente antes de lanzar el navegador. Esto asegura máxima estabilidad y libera toda la memoria RAM para el navegador.
* **Estabilidad (Retorno Manual):** Este plugin prioriza la estabilidad del sistema. Al cerrar el navegador, el usuario vuelve al menú nativo de Kindle para reabrir KOReader manualmente. Esto garantiza que KOReader cargue todos sus módulos correctamente (especialmente el gestor de energía y screensavers) sin conflictos.
* **Gestión de Sesión:** Fuerza una limpieza de sesión del navegador para evitar que este se abra en pestañas antiguas (como Google u otro sitio web) en lugar de Rekindle.

## Requerimientos y Compatibilidad

- ⚠️ **IMPORTANTE:** Este plugin utiliza comandos de sistema propietarios de Amazon (`lipc-set-prop`, `lipc-get-prop`).
* **Dispositivos soportados:** Funciona **exclusivamente en e-readers Kindle** (con Jailbreak y KOReader instalado).
* **Dispositivos NO soportados:** Kobo, PocketBook, Onyx Boox, reMarkable o dispositivos Android genéricos.
* **Testeo:** Este plugin ha sido desarrollado y probado específicamente en un **Kindle Paperwhite 4 (10th Gen / PW10)**. Debería funcionar en modelos cercanos (PW11, Basic, Oasis) que corran versiones recientes de firmware, pero no está garantizado.

## Instalación

1. Descarga la carpeta `korekindle.koplugin` de este repositorio.
2. Conecta tu Kindle al PC vía USB.
3. Navega a la carpeta de instalación de KOReader: `koreader/plugins/`.
4. Copia la carpeta `korekindle.koplugin` ahí dentro.
5. Expulsa el Kindle de forma segura y **reinicia KOReader**.

## Uso

1. Asegúrate de que el **WiFi esté encendido** y conectado en tu Kindle.
2. Abre el menú superior de KOReader.
3. Ve a la pestaña de **Herramientas**.
4. Pulsa en **"Rekindle"**.
5. **Espera unos segundos:**
    * KOReader se cerrará completamente y verás la interfaz del sistema Kindle brevemente.
    * El navegador nativo se abrirá automáticamente cargando `rekindle.ink`.
6.  Disfruta de tu lectura.
7.  Cuando termines, simplemente **cierra el navegador** (pulsa la "X" en la esquina superior derecha de la barra del navegador).
8.  Volverás al menú principal de Kindle. Desde allí, **abre KOReader nuevamente** (o KUAL) como lo haces habitualmente.

---

## Versión Experimental (Auto-Retorno)

También se adjunta una versión alternativa (main_experimental.lua) que incluye la funcionalidad de **retorno automático** a KOReader al cerrar el navegador Kindle.
Esta versión presentó el bug posteriormente descrito en dispositivo de prueba, pero puede que en el tuyo no presente este bug, así que pruébalo. Para probarlo:
- Cambia el nombre de `main.lua` a cualquier otro (no te recomiendo borrarlo, por si acaso).
- Cambia el nombre de `main_experimental.lua` a `main.lua`.

**Bug conocido en la versión experimental:**
Aunque cumple perfectamente su función principal, esta versión presenta un conflicto, por lo menos en el dispositivo de prueba (un Kindle PW10):
- Al volver automáticamente a KOReader y apagar/bloquear el dispositivo, **se muestran los screensavers nativos de Kindle** en lugar de las portadas de libros o screensavers de KOReader .
- Al encender el dispositivo, **se muestra brevemente el menú principal del sistema Kindle** e, ipso facto, se muestra el explorador de archivos de KOReader (o lo que hayas configurado que sea mostrado al iniciar KOReader).

⚠️⚠️⚠️ **Si eres desarrollador y conoces una solución para realizar un "Cold Boot" de KOReader desde un script que solucione el problema del screensaver, ¡siéntete libre de compartir la solución o hacer un Pull Request!**

---
## Créditos
* Desarrollado con la asistencia técnica y refactorización de código de **Gemini 3 Pro**.
## Advertencia
Este software se proporciona "tal cual", sin garantía de ningún tipo. El uso de Jailbreak y plugins de terceros es bajo tu propia responsabilidad.
