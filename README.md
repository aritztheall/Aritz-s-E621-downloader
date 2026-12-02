[README.md](https://github.com/user-attachments/files/35558455/README.md)

# Aritz's secret :3
(any issues or doubts, DM aritz_theal on discord)

(algun problema o duda, MD a aritz_theal en discord)

[English](#english) | [Español](#español)

---

## English

A personal Windows app that downloads images and videos from **e621** using just a search link (an artist, a tag...).

> ⚠️ **18+ only.** e621 hosts adult content. This app is an unofficial tool and is not affiliated with e621.

### Requirements

- **Windows 11**
- An internet connection
- An **antivirus exception** for the app's folder (see [Antivirus warning](#antivirus-warning))
- *Optional:* an e621 account and API key, only needed if you want the app to apply your e621 blacklist

### Installation

1. Go to the [Releases page](../../releases/latest) and download the latest `.zip`.
2. Extract the `.exe` into **its own folder**, for example `Documents\Aritz's secret`.
   Do **not** put it in `Program Files`: the app saves its files next to the `.exe`, and Windows blocks writing there.
3. Add the antivirus exception (below).
4. Open the `.exe`.

### Antivirus warning

The app is built with PyInstaller and is not digitally signed, so some antivirus programs (including Windows Security and SmartScreen) may wrongly flag it as suspicious. This is a **false positive**, but if the antivirus blocks or quarantines the file, the app may not open or the downloads may not work.

**Recommended: add an exclusion for the app's folder** instead of turning your antivirus off completely:

1. Open **Windows Security** > **Virus & threat protection**.
2. Under *Virus & threat protection settings*, click **Manage settings**.
3. Scroll to **Exclusions** > **Add or remove exclusions**.
4. Click **Add an exclusion** > **Folder**, and choose the folder where you put the `.exe`.

Also:

- If Windows shows a blue **"Windows protected your PC"** screen, click **More info** > **Run anyway**.
- If the antivirus already removed the file, open **Protection history** in Windows Security, restore it, and then add the exclusion.
- If you use another antivirus, look for its "exclusions" or "exceptions" option.
- Only download the app from this repository's Releases page.

### How to use

1. Open the app.
2. In **New download**, paste the link of an e621 search (for example, an artist's tag), choose a folder name and click **Download**.
3. In **My folders**, select folders and click **Download / update** to get only the new posts.
4. *Optional:* in the **Login** tab, add your own e621 user name and API key.

Hover over any button to see what it does. You can change the language in **Settings**.

### Notes

- Your downloads, settings and login are saved **next to the `.exe`**.
- `e621_login.txt` contains your API key. **Never share it.**
- The app checks this repository for new versions when it opens and shows a notice with a button to the download page. It never installs anything by itself. You can turn this off in **Settings > Updates**.
- Please use it respecting e621's rules and its request not to overload the site.

---

## Español

Una aplicación personal para Windows que descarga imágenes y vídeos de **e621** usando solo el enlace de una búsqueda (un artista, una etiqueta...).

> ⚠️ **Solo para mayores de 18 años.** e621 tiene contenido para adultos. Esta aplicación es una herramienta no oficial y no está afiliada a e621.

### Requisitos

- **Windows 11**
- Conexión a internet
- Una **excepción en el antivirus** para la carpeta de la app (mira [Aviso del antivirus](#aviso-del-antivirus))
- *Opcional:* una cuenta de e621 y su clave API, solo si quieres que la app aplique tu blacklist de e621

### Instalación

1. Entra en la [página de Releases](../../releases/latest) y descarga el último `.zip`.
2. Saca el `.exe` a **su propia carpeta**, por ejemplo `Documentos\Aritz's secret`.
   **No** lo pongas en `Program Files`: la app guarda sus archivos junto al `.exe` y Windows no deja escribir ahí.
3. Añade la excepción del antivirus (abajo).
4. Abre el `.exe`.

### Aviso del antivirus

La app se crea con PyInstaller y no tiene firma digital, así que algunos antivirus (incluidos Seguridad de Windows y SmartScreen) pueden marcarla por error como sospechosa. Es un **falso positivo**, pero si el antivirus bloquea o pone en cuarentena el archivo, puede que la app no abra o que las descargas no funcionen.

**Recomendado: añade una exclusión para la carpeta de la app** en lugar de apagar el antivirus por completo:

1. Abre **Seguridad de Windows** > **Protección antivirus y contra amenazas**.
2. En *Configuración de Protección antivirus y contra amenazas*, pulsa **Administrar la configuración**.
3. Baja hasta **Exclusiones** > **Agregar o quitar exclusiones**.
4. Pulsa **Agregar una exclusión** > **Carpeta** y elige la carpeta donde pusiste el `.exe`.

Además:

- Si Windows muestra una pantalla azul que dice **"Windows protegió su PC"**, pulsa **Más información** > **Ejecutar de todos modos**.
- Si el antivirus ya eliminó el archivo, abre el **Historial de protección** en Seguridad de Windows, restáuralo y después añade la exclusión.
- Si usas otro antivirus, busca su opción de "exclusiones" o "excepciones".
- Descarga la app solo desde la página de Releases de este repositorio.

### Cómo usarla

1. Abre la app.
2. En **Nueva descarga**, pega el enlace de una búsqueda de e621 (por ejemplo, la etiqueta de un artista), elige un nombre de carpeta y pulsa **Descargar**.
3. En **Mis carpetas**, selecciona carpetas y pulsa **Descargar / actualizar** para bajar solo lo nuevo.
4. *Opcional:* en la pestaña **Cuenta**, pon tu propio usuario y clave API de e621.

Pasa el ratón por encima de cualquier botón para ver qué hace. Puedes cambiar el idioma en **Ajustes**.

### Notas

- Tus descargas, ajustes y datos de cuenta se guardan **junto al `.exe`**.
- `e621_login.txt` contiene tu clave API. **No lo compartas nunca.**
- La app mira en este repositorio si hay versiones nuevas cuando se abre y muestra un aviso con un botón a la página de descarga. Nunca instala nada por sí sola. Puedes desactivarlo en **Ajustes > Actualizaciones**.
- Úsala respetando las normas de e621 y su petición de no sobrecargar el sitio.
