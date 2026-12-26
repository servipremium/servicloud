# ServiCloud Free

[![Versión](https://img.shields.io/badge/versión-v1.0.1-1565d8?style=flat-square)](RELEASES.md)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20(ARM64)-3ddc84?style=flat-square)](https://developer.android.com)
[![Licencia](https://img.shields.io/badge/licencia-gratis%2C%20no%20código%20abierto-lightgrey?style=flat-square)](LICENCE.md)
[![Descargar](https://img.shields.io/badge/descargar-última%20versión-brightgreen?style=flat-square)](https://github.com/servipremium/servicloud/releases/latest)

*Tu nube privada en casa: comparte archivos entre tus dispositivos por Wi‑Fi, sin cuentas, sin servidor externo y sin Internet.*

<p align="center">
  <img src="screenshot-1.jpg" width="300" alt="Consola de ServiCloud Free en el teléfono (administrador)">
  <img src="screenshot-2.jpg" width="300" alt="Interfaz web de ServiCloud Free para invitados">
</p>

> Capturas reales de la aplicación: consola del teléfono (administrador) e interfaz web del invitado.

---

### Description:

**ServiCloud Free** convierte tu teléfono Android en un servidor de archivos local. Desde la app arrancas el servidor y el resto de dispositivos de tu red (móvil, tablet, portátil…) se conecta desde el navegador para explorar, subir y descargar archivos, sin instalar nada en ellos y sin que nada salga de tu red Wi‑Fi.

El teléfono que ejecuta la app es el **Administrador**; los demás dispositivos son **Invitados**, con permisos que tú controlas (abrir, descargar, subir, crear carpetas, renombrar y eliminar).

### Nota bene:

- ServiCloud Free está pensada para **redes locales de confianza** (tu Wi‑Fi de casa o un hotspot). El tráfico usa HTTP dentro de la red local: no la expongas a Internet ni a Wi‑Fi desconocidas.
- **No necesitas Internet** para que funcione: basta la misma red local (o el hotspot del propio teléfono) para el administrador y los invitados.
- El **Administrador es siempre el teléfono donde corre la app**: ningún dispositivo de la red puede hacerse pasar por administrador.
- Si no activas la **contraseña de acceso**, cualquier dispositivo de la red podrá entrar con los permisos de invitado que tengas configurados. Actívala y revisa esos permisos.
- En la edición Free pueden estar conectados a la vez hasta **3 invitados** (además de ti). El límite se elige en la app y lo impone el servidor.

### Features:

- Interfaz web ligera para invitados: explorar, buscar, subir, descargar, renombrar y eliminar archivos desde el navegador
- Consola local en el teléfono con comandos (`status`, `ls`, `devices`, `ip`, `name`, `df`, `help`…)
- Ajustes solo desde la app: nombre del servidor, carpeta compartida, contraseña de acceso, límite de espacio, límite de dispositivos (1–3) y permisos de invitados
- Notificación persistente del estado: «Servidor Activo» en primer plano y «Servidor Detenido» deslizable para descartarla
- Historial de actividad y lista de dispositivos conectados
- Sin cuentas, sin nube de terceros y sin rastreo: todo queda en tu red local
- Gratuita para uso personal (ver [`LICENCE.md`](LICENCE.md)). Para uso empresarial o corporativo, puedes adquirir **ServiCloud Pro**, sin límites de dispositivos y seguridad extra. Consulta [servipremium.github.io](https://www.servipremium.github.io/).

### System requirements:

- Android 7.0 (API 24) o superior
- Dispositivo **ARM64** (`arm64-v8a`)

- La misma Wi‑Fi (o hotspot) para el administrador y los invitados
- Permiso de almacenamiento para la carpeta que elijas compartir

### Download:

Descarga la app desde la página de [Releases](https://github.com/servipremium/servicloud/releases) de este repositorio. La última versión es la **v1.0.1**; el enlace directo a la descarga está en la tabla siguiente:

| Versión | Archivo | Tamaño | Descarga |
|---|---|---|---|
| **v1.0.1** (actual) | `ServiCloudFree-v1.0.1.apk` | 22,1 MB | [⬇ Descargar APK](https://github.com/servipremium/servicloud/releases/download/v1.0.1/ServiCloudFree-v1.0.1.apk) |

En cada release encontrarás también el SHA‑256 del archivo para comprobar que la descarga está completa. En [`RELEASES.md`](RELEASES.md) encontrarás cómo funciona esta versión y sus características.

### Installation:

1. Descarga `ServiCloudFree-v1.0.1.apk` desde Releases.
2. En el teléfono, permite la instalación desde el navegador o gestor de archivos con el que lo descargaste (Android te lo preguntará).
3. Abre la app y concede el acceso al almacenamiento cuando se solicite.
4. Elige la carpeta a compartir (menú ☰) y pulsa **Iniciar servidor**.
5. Los invitados abren en su navegador la dirección mostrada (`http://IP-del-teléfono:8080`) y entran como invitados.

### Uninstall:

1. Detén el servidor desde la app antes de desinstalar.
2. Desinstala la app normalmente desde Ajustes → Aplicaciones.
3. **Ten en cuenta:** los archivos de la carpeta compartida son tuyos y la app no los borra al desinstalar. Bórralos tú si ya no los necesitas.

### Seguridad (resumen):

- No exponer a Internet el servidor local, para evitar vulnerabilidades y que otra persona no autorizada acceda a tus datos.
- Establecer una contraseña de acceso para los Invitados.
- Desde el cliente web puedes monitorizar los usuarios conectados y el historial, así como bloquear usuarios no deseados.

### Support:

Reporta errores o sugerencias creando un *issue* en este repositorio, o por correo a [**servipremium23@gmail.com**](mailto:servipremium23@gmail.com) indicando el modelo del teléfono, la versión de ServiCloud Free y los pasos para reproducir el problema. Disponible en redes sociales como @servipremium.

---

© 2026 ServiPremium Studios — Todos los derechos reservados.

ServiCloud Free es gratuita para uso personal. Consulta [`LICENCE.md`](LICENCE.md). Prohibido modificar o distribuir cualquier parte del proyecto sin autorización requerida.
