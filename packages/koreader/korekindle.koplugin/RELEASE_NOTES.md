# v1.0.0 · 2025-12-20

## Características
- Integración en Menú: Añade un botón de acceso directo en el menú de "Herramientas" de KOReader.
- Arquitectura "Exit & Launch": KOrekindle cierra KOReader limpiamente antes de lanzar el navegador. Esto asegura máxima estabilidad y libera toda la memoria RAM para el navegador.
- Estabilidad (Retorno Manual): Este plugin prioriza la estabilidad del sistema. Al cerrar el navegador, el usuario vuelve al menú nativo de Kindle para reabrir KOReader manualmente. Esto garantiza que KOReader cargue todos sus módulos correctamente (especialmente el gestor de energía y screensavers) sin conflictos.
- Gestión de Sesión: Fuerza una limpieza de sesión del navegador para evitar que este se abra en pestañas antiguas (como Google u otro sitio web) en lugar de Rekindle.
