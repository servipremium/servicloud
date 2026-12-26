# Releases — ServiCloud Free

Esta es la página de la versión actual de **ServiCloud Free**. Descarga el
APK desde la columna «Descarga» (también está disponible en la pestaña
[Releases](releases) del repositorio).

| Versión | Fecha | Tipo | Archivo | Tamaño | SHA‑256 | Descarga |
|---|---|---|---|---|---|---|
| **v1.0.1** | 25 dic 2026 | Actual | `ServiCloudFree-v1.0.1.apk` | 22,1 MB | `61f1a0f0…df3345` | [⬇ APK](releases/download/v1.0.1/ServiCloudFree-v1.0.1.apk) |

> **Cómo comprobar que la descarga está completa:** en el teléfono puedes
> usar cualquier app de «SHA256» sobre el archivo descargado; en un
> ordenador, `sha256sum ServiCloudFree-v1.0.1.apk`. Debe coincidir con el
> de la tabla. Si no coincide, borra el archivo y descárgalo de nuevo.

---

## v1.0.1 — 25 de diciembre de 2026 (actual)

> Tu nube privada en casa: comparte los archivos de tu teléfono con los
> demás dispositivos de tu red, sin cuentas y sin Internet.

### Qué es

**ServiCloud Free** convierte tu teléfono Android en un servidor de
archivos para tu red local. Desde la app arrancas el servidor y el resto
de dispositivos (móvil, tablet, portátil…) se conecta desde el navegador
para ver y compartir archivos. No necesitan instalar nada.

El teléfono con la app es el **Administrador**. Los demás dispositivos
entran como **Invitados**, con los permisos que tú elijas.

### Cómo funciona

1. Instala la app en tu teléfono y ábrela.
2. Elige la carpeta que quieres compartir y pulsa **Iniciar servidor**.
3. La app te mostrará la dirección que deben abrir los invitados en su
   navegador.
4. Cada invitado abre esa dirección y entra con los permisos que le hayas
   dado.
5. Cuando termines, detén el servidor desde la app.

Solo hace falta que estéis en la misma Wi-Fi, o que los invitados se
conecten al hotspot de tu teléfono. No necesitas Internet.

### Qué puedes hacer

- Explorar las carpetas y buscar archivos por su nombre
- Descargar archivos, y también carpetas completas con todo su contenido
  dentro, guardadas en un solo archivo
- Subir archivos, crear carpetas, renombrar y eliminar, según los permisos
  de cada invitado
- Ver qué dispositivos están conectados y consultar el historial de
  actividad
- Consultar el estado del servidor desde la consola de la app en tu
  teléfono

### Tú mandas desde la app

- Eliges el nombre del servidor y la carpeta compartida
- Puedes poner una contraseña de acceso para los invitados (muy
  recomendable)
- Decides el espacio máximo que los invitados pueden usar
- Eliges cuántos invitados pueden estar conectados a la vez: 1, 2 o 3,
  además de ti
- Eliges qué puede hacer cada invitado: abrir, descargar, subir, crear
  carpetas, renombrar y eliminar
- Los ajustes se cambian solo desde la app en tu teléfono; un invitado no
  puede cambiarlos desde su navegador
- Mientras el servidor está encendido, la dirección de acceso se mantiene
  fija. Si cambias de red, apaga el servidor y vuelve a iniciarlo para
  usar la dirección de la red actual

### Avisos en tu teléfono

- Con el servidor en marcha verás el aviso «Servidor Activo»
- Al detenerlo verás «Servidor Detenido»; puedes deslizarlo para quitarlo
  de la pantalla hasta la próxima vez que inicies el servidor

### Para tenerlo en cuenta

- Está pensada para redes locales de confianza (tu Wi-Fi de casa o tu
  hotspot). No la expongas a Internet.
- Activa la contraseña de acceso y revisa los permisos de los invitados.
- Tus archivos no se borran al desinstalar la app: la carpeta que compartes
  sigue siendo tuya.

**Descarga:** `ServiCloudFree-v1.0.1.apk` (22,1 MB, ARM64) · SHA‑256
`61f1a0f039970678289ab7c0ea881176242061695ee08dd175d9fccae0df3345`

---

## Notas

- Descarga siempre el archivo `.apk`: los enlaces «Source code (zip/tar.gz)»
  que genera GitHub no son la aplicación.
- Requisitos: Android 7.0 o superior y dispositivo ARM64. Todos deben
  estar en la misma red local; no se necesita Internet.
