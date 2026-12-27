<img src="icono.png" width="96" alt="Nexora Drop logo">

# Nexora Drop

**English** | [Español](#español)

Send photos, videos and files between your iPhone and your Windows PC over your home network. No cloud, no account, no cable.

**[Download nexora-drop-setup.exe](https://github.com/JaviM01/nexora-drop/releases/latest/download/nexora-drop-setup.exe)** (under 1 MB, for 64-bit Windows 10 and 11)

![Nexora Drop on the PC](drop-en.png)

- **Phone to PC:** from the iPhone share menu or from a web page. Files land in Downloads > Nexora Drop.
- **PC to phone:** drag files into the window and download them on your phone.
- **Nothing to install on the phone:** scan a QR code and you're connected.
- **Original files:** Nexora Drop doesn't compress or convert anything.
- **Only your phones:** each one gets its own key, and you can disconnect it at any time.
- **Stays out of the way:** close the window and it keeps receiving next to the clock.
- English and Spanish. Updates itself. Written in Rust, with no browser inside.

<img src="phone-en.png" width="300" alt="The page on the phone">

### Getting started

1. Open Nexora Drop. If Windows asks about the firewall, allow access on **private networks**.
2. Connect your phone to the same network, scan the QR code and open the link.
3. To get "Send to PC" in the iPhone share menu, follow the steps on that page. You build a small shortcut in the Shortcuts app, once.

### Good to know

- It isn't AirDrop and your PC won't show up there: Apple doesn't offer AirDrop for Windows.
- It's made for iPhone. The page should also open in the browser of other phones, but that hasn't been tested yet.
- Files travel unencrypted inside your network. Use it at home, not on public Wi-Fi.
- To send a folder, zip it first.

### If Windows shows a warning when installing

You may see "Windows protected your PC", because the app does not have a paid certificate. Click **More info**, then **Run anyway**.

### What data it sends

No telemetry and no account. Your files go straight from one device to the other. It only connects to GitHub, once a day at most, to check for a new version.

---

## Español

Pasa fotos, vídeos y archivos entre tu iPhone y tu PC con Windows por la red de casa. Sin nube, sin cuentas y sin cable.

**[Descargar nexora-drop-setup.exe](https://github.com/JaviM01/nexora-drop/releases/latest/download/nexora-drop-setup.exe)** (menos de 1 MB, para Windows 10 y 11 de 64 bits)

![Nexora Drop en el PC](drop-es.png)

- **Del móvil al PC:** desde el menú Compartir del iPhone o desde una página web. Llega a Descargas > Nexora Drop.
- **Del PC al móvil:** arrastra archivos a la ventana y descárgalos en el móvil.
- **Nada que instalar en el móvil:** escaneas un código QR y ya está conectado.
- **Archivos originales:** Nexora Drop no comprime ni convierte nada.
- **Solo tus móviles:** cada uno tiene su propia clave y lo desconectas cuando quieras.
- **No molesta:** cierras la ventana y sigue recibiendo junto al reloj.
- En español y en inglés. Se actualiza sola. Escrita en Rust, sin navegador dentro.

<img src="phone-es.png" width="300" alt="La página en el móvil">

### Para empezar

1. Abre Nexora Drop. Si Windows pregunta por el firewall, permite el acceso en **redes privadas**.
2. Conecta el móvil a la misma red, escanea el código QR y abre el enlace.
3. Para tener «Enviar al PC» en el menú Compartir del iPhone, sigue los pasos de esa página. Se crea un pequeño atajo en la app Atajos, una sola vez.

### Conviene saber

- No es AirDrop y tu PC no saldrá ahí: Apple no ofrece AirDrop para Windows.
- Está pensada para iPhone. La página debería abrirse también en el navegador de otros móviles, pero aún no se ha probado.
- Los archivos viajan sin cifrar dentro de tu red. Úsala en casa, no en un wifi público.
- Para enviar una carpeta, comprímela antes en un ZIP.

### Si Windows muestra un aviso al instalar

Puede salir «Windows protegió su PC», porque la aplicación no tiene un certificado de pago. Pulsa **Más información** y luego **Ejecutar de todas formas**.

### Qué datos envía

Ni telemetría ni cuentas. Tus archivos van directos de un aparato al otro. Solo se conecta a GitHub, como mucho una vez al día, para mirar si hay versión nueva.
