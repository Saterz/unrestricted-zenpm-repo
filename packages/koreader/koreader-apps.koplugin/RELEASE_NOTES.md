# v2.2.0 · 2026-12-16

## Español

KApps incluye ahora un asistente para Linux. Puedes enviar métricas a K-Dashboard, intercambiar texto de hasta 32 KiB con K-Clipboard y controlar el PC desde K-Remote. El script de PowerShell para Windows se conserva.

### Elige un paquete

- **Launcher** incluye el lanzador 2.2 y la tienda para instalar aplicaciones por wifi.
- **Full** incluye el lanzador, las 27 aplicaciones y las herramientas de PC.
- **PC** contiene solo las herramientas de Linux y Windows con sus instrucciones. Úsalo si ya tienes las aplicaciones en el Kindle.

Cierra KOReader, haz una copia de seguridad y copia la carpeta `koreader` del ZIP elegido a la raíz del Kindle. Combina las carpetas sin borrar el resto de los plugins. Reinicia KOReader. Deja la carpeta `PC` en el ordenador.

En Linux, activa el SSH de KOReader y verifica antes la clave del servidor. Desde la carpeta descomprimida, sustituye `IP_KINDLE` por la dirección del lector.

```bash
cd PC
chmod +x kapps-pc.sh
./kapps-pc.sh --mode dashboard --kindle IP_KINDLE --once
```

Necesitas Bash, el cliente OpenSSH, util-linux y Python 3 para Dashboard. Para portapapeles y atajos usa xclip o xsel y xdotool en X11, o wl-clipboard y wtype en Wayland. El compositor debe admitir teclados virtuales. [Guía en español](https://github.com/kindle-kapps/koreader-apps/blob/v2.2.0/README.es.md).

## English

The Linux companion supports K-Dashboard metrics, K-Clipboard text exchange up to 32 KiB and K-Remote shortcuts. The Windows PowerShell companion is unchanged.

- **Launcher** installs the 2.2 launcher and Wi-Fi store.
- **Full** includes the launcher, all 27 apps and both PC tools.
- **PC** contains both desktop scripts and instructions for existing installations.

Back up your reader, exit KOReader and merge the ZIP’s `koreader` folder into the Kindle root. Restart KOReader. Keep `PC` on your computer. Enable KOReader SSH and verify its host key before running the example above with the reader address in place of `IP_KINDLE`.

Linux requires Bash, OpenSSH client, util-linux and Python 3 for Dashboard. Use xclip or xsel with xdotool on X11, or wl-clipboard and wtype on Wayland with virtual keyboard support. [English guide](https://github.com/kindle-kapps/koreader-apps/blob/v2.2.0/README.md).

[CI](https://github.com/kindle-kapps/koreader-apps/actions/runs/49887830971) · LuaJIT, ShellCheck, Ubuntu 24.04, local SSH and Xvfb. No physical Kindle or native Wayland session was tested. / Sin pruebas en un Kindle físico ni en una sesión Wayland real.

SHA-256 · `SHA256SUMS.txt`
