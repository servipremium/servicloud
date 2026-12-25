# Releases — ServiCloud Free

Todas las versiones publicadas de **ServiCloud Free**. Descarga el APK de la
versión que quieras desde la columna «Descarga» (también disponible en la
pestaña [Releases](releases) del repositorio).

| Versión | Fecha | Tipo | Archivo | Tamaño | SHA‑256 | Descarga |
|---|---|---|---|---|---|---|
| **v1.0.1** | 25 dic 2026 | Actual | `ServiCloudFree-v1.0.1.apk` | 22,1 MB | `3ffdc783…924464` | [⬇ APK](releases/download/v1.0.1/ServiCloudFree-v1.0.1.apk) |
| v1.0.0 | 24 dic 2026 | Primera versión estable | `ServiCloudFree-v1.0.0.apk` | 22,1 MB | `3fe8d9f7…205a` | [⬇ APK](releases/download/v1.0.0/ServiCloudFree-v1.0.0.apk) |

> **Cómo comprobar el SHA‑256:** en el teléfono puedes usar cualquier app de
> «SHA256» sobre el archivo descargado; en un ordenador, `sha256sum
> ServiCloudFree-v1.0.1.apk`. Debe coincidir con el de la fila. Si no
> coincide, borra el archivo y descárgalo de nuevo.

---

## v1.0.1 — 25 de diciembre de 2026 (actual)

> Versión de mantenimiento y seguridad previa a la publicación en GitHub.
> Sin cambios de funcionamiento para el usuario.

**Seguridad (blindaje):**

- Validación de la cabecera `Host` contra DNS-rebinding: solo se aceptan
  `localhost`, IPs de la red local/propias o el nombre de tu servidor
- Corrección de escape en la lista de archivos: un nombre de archivo con
  comillas o caracteres especiales ya no puede romper los botones de la
  interfaz (XSS almacenado)
- Contraseña de acceso reforzada: PBKDF2 con 600.000 iteraciones (las
  contraseñas anteriores siguen funcionando)
- Las sesiones iniciadas caducan a las 24 horas
- El puente con Android solo permanece activo en la consola del teléfono;
  al abrir la interfaz web se retira automáticamente
- `allowBackup=false`: la configuración privada (incluido el hash de la
  contraseña) ya no entra en copias de seguridad de Android
- Cabeceras de seguridad en todas las respuestas (`nosniff`,
  `X-Frame-Options`, `Referrer-Policy`) y WebView sin caché en la consola,
  junto al `no-store` que el servidor ya enviaba

**Novedades heredadas de la línea 1.0.1:**

- Límite de dispositivos conectados desde el panel lateral de la app,
  debajo del límite de espacio: en la Free se elige entre **1, 2 o 3
  invitados** (además del administrador) y el servidor impone el tope
- La notificación «Servidor Detenido» puede deslizarse para descartarla;
  no vuelve a aparecer hasta reactivar el servidor

**Correcciones:**

- Verificadas 37 comprobaciones del servidor y compilación completa del APK
  con el blindaje; la Pro queda fuera de esta publicación

**Assets:** `ServiCloudFree-v1.0.1.apk` (22,1 MB, ARM64) · SHA‑256
`3ffdc78355cad42c8b784a909641ad1e6bb20c3c729c2c8f2daeecbad9924464`

---

## v1.0.0 — 24 de diciembre de 2026

> Primera versión estable de ServiCloud Free.

**Novedades:**

- Servidor de archivos local en el teléfono (puerto 8080): interfaz web para
  invitados sin instalar nada en sus dispositivos
- Consola local con comandos de administración (`status`, `ls`, `devices`,
  `ip`, `name`, …)
- Roles **Administrador** (el teléfono) e **Invitado** (el resto de la red)
  con permisos configurables desde la app: abrir, descargar, subir, crear
  carpetas, renombrar y eliminar
- Ajustes centralizados en la app —fuera de la web—: nombre del servidor,
  carpeta compartida, contraseña de acceso, límite de espacio y permisos de
  invitados
- Notificaciones de estado en la barra del teléfono: «Servidor Activo»
  mientras el servidor funciona y «Servidor Detenido» al detenerlo
- Historial de actividad y registro de dispositivos conectados

**Correcciones incluidas en esta versión estable:**

- Los ajustes de límite de espacio y permisos de invitados funcionan desde
  el panel lateral de la app (antes residían en la web y no se aplicaban)
- La interfaz web ya no contiene la sección de Configuración: solo el
  administrador, desde el teléfono, puede cambiar los ajustes
- El nombre mostrado en la web y en las notificaciones es siempre el
  configurado en «Nombre del servidor» (por decisión propia: `MY SERVER`)

**Assets:** `ServiCloudFree-v1.0.0.apk` (22,1 MB, ARM64) · SHA‑256
`3fe8d9f77455e89b3be30ca8fead08f5645dcb854019d222ec79300c8450205a`

---

## Convenciones

- **Novedades:** funciones nuevas · **Correcciones:** errores resueltos ·
  **Seguridad:** blindaje sin cambio de uso
- El APK de cada versión se publica como *asset* de su release en GitHub;
  los enlaces «Source code (zip/tar.gz)» que genera GitHub no son la app:
  descarga siempre el archivo `.apk`
- Requisitos: Android 7.0+ y dispositivo ARM64. Sin Internet: la app y los
  invitados solo necesitan la misma red local
