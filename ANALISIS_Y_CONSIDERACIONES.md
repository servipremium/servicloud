# ServiCloud Free 1.0.1 — Verificación final, seguridad, caché y consideraciones

Documento de revisión previo a la publicación en GitHub (código fuente).
Ámbito: **solo la edición Free**. La edición Pro no se ha modificado.

---

## 1. Verificación realizada

### 1.1. Revisión completa del código publicado

Se ha inspeccionado la totalidad del árbol que se publica:

- **Java** (`MainActivity`, `PythonBridge`, `ServerService`, `StatusNotification`,
  `StoppedDismissReceiver`, `ConsoleSink`, `LogSink`, `App`): puente JS, permisos,
  servicio en primer plano, notificaciones y llamadas al intérprete Python.
- **Python** (`server_free.py`, `bootstrap.py`, `console.py`): servidor HTTP,
  rutas de la API, autenticación, límites, consola local y configuración.
- **HTML/JS** (`assets/index.html` — consola local — y `assets/servicloud_free.html`
  — interfaz invitada —).
- **Gradle y manifiesto**: dependencias, permisos, exportaciones y ajustes de
  seguridad de la aplicación.

Resultados de las búsquedas de higiene:

- **Sin secretos** en el código: no hay claves API, tokens, contraseñas ni
  claves privadas embebidas. La contraseña de acceso del usuario nunca se guarda
  en texto claro (solo su hash PBKDF2, en el almacenamiento privado de la app).
- **Sin rutas absolutas** del entorno de desarrollo (`/home/...`) en las fuentes.
- **Sin referencias a servicios externos**: ningún CDN, analítica, túnel ni
  Cloudflare; las únicas URLs son `http://127.0.0.1:8080` (local) y las calculadas
  desde `window.location.origin` (la propia LAN). Nada que eliminar.
- **Sin ejecución de shell del sistema**: el único `subprocess` es de argumentos
  fijos (`['ifconfig']`, inexistente en Android, con respaldo Java). La consola
  local despacha únicamente comandos de una tabla fija (`COMMANDS` en `console.py`)
  tras `shlex.split`, sin pasar por shell alguna.
- Las descargas se sirven como `as_attachment=True`.

### 1.2. Caché

Estado inicial y correcciones:

| Capa | Estado |
|---|---|
| Respuestas HTTP del servidor | Ya enviaban `Cache-Control: no-store, no-cache, must-revalidate, …, max-age=0`, `Pragma: no-cache` y `Expires: -1`. ✅ |
| Cabeceras añadidas en esta revisión | `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy: no-referrer`. ✅ |
| WebView de administración | Usaba la caché por defecto del WebView. **Corregido:** `LOAD_NO_CACHE` (la consola siempre carga la interfaz empaquetada actual). ✅ |
| Descargas en dispositivos invitados | La API responde `no-store`, pero un navegador invitado puede guardar lo descargado si el usuario elige «guardar». Es el comportamiento esperado de una descarga, no caché del servidor. ⚠️ (informativo) |

### 1.3. Blindaje aplicado (solo Free, sin alterar funcionalidades)

1. **Archivos internos protegidos frente a la API web.** Antes, un invitado con
   los permisos por defecto podía descargar, sobrescribir o borrar
   `.spm_limit.json` (configuración y límites), `.spm_history.json` (historial)
   e `index.html` (la propia interfaz servida) mediante `download/upload/delete/
   rename/mkdir`. Ahora esos nombres (y cualquier *dotfile*) se rechazan en las
   cinco operaciones. La interfaz y la configuración ya no pueden ser sustituidas
   por un invitado; el mecanismo «Restaurar interfaz» de la app local no se ve
   afectado.
2. **Protección anti DNS-rebinding (validación de `Host`).** El servidor escucha
   en la LAN; sin esta medida, cualquier dominio público que resolviera a la IP
   local sería aceptado (un navegador malicioso podría intentar hablar con el
   servidor en nombre de un invitado o del administrador). Ahora solo se aceptan
   `Host: localhost`, IPs loopback/privadas/enlace-local, IPs de las propias
   interfaces o el nombre configurado del servidor; el resto recibe `403`.
3. **XSS almacenado vía nombres de archivo.** La lista de archivos escapaba el
   texto visible, pero insertaba la ruta en atributos `onclick="…('ruta')"`
   escapando solo la comilla simple: un nombre con `">` podía romper el atributo.
   Nuevo `escapeAttrJs()` (escape HTML + escape de cadena JS) aplicado a rutas,
   nombres y metadatos interpolados en atributos, a `item.info` como texto y al
   modal de bloqueo de dispositivos. Verificado con la lógica en Node y sintaxis
   JS válida (`node --check` en ambos bloques).
4. **Contraseña más fuerte.** PBKDF2 pasa de 100.000 a **600.000 iteraciones**
   (coste recomendado actual). Los hashes antiguos verifican igual: la
   verificación usa las iteraciones guardadas en el propio hash (probado).
5. **Sesiones con caducidad.** Los tokens de acceso vivían hasta reiniciar el
   proceso; ahora caducan a las **24 h** (también `Max-Age=86400` en la cookie) y
   los caducados se purgan al comprobarlos.
6. **Puente JavaScript acotado a la consola local.** El objeto `Android`
   (start/stop, carpeta, contraseña, nombre…) estaba registrado en el WebView
   para cualquier página. Ahora se retira (`removeJavascriptInterface`) en cuanto
   se carga una página que no sea la consola empaquetada
   (`file:///android_asset/…`): una página servida (o comprometida) ya no puede
   invocar el puente privilegiado. La interfaz invitada servida nunca lo usó.
7. **Copia de seguridad de la app desactivada:** `android:allowBackup="false"`,
   para que la configuración privada (incluido el hash de la contraseña) no salga
   a copias en la nube del sistema.
8. **Dependencias Python fijadas** a las versiones exactas ya verificadas en el
   APK publicado: `flask==3.1.3` y `werkzeug==3.1.9` (antes flotantes).

Lo que **no** se ha cambiado: funcionalidades, estructura, API, textos visibles
salvo los escapes, ni el comportamiento del límite de dispositivos (Free: 1–3,
tope duro 3 en servidor).

### 1.4. Pruebas ejecutadas

- **Sintaxis:** Python AST válido; JS de ambos HTML válido (`node --check`).
- **Prueba funcional del servidor blindado** (Flask real, cliente de pruebas,
  37 comprobaciones): cabeceras de caché/seguridad; `Host` público rechazado
  (403) frente a privado/local/nombre aceptado; descarga/borrado/renombrado/
  subida de `.spm_*` e `index.html` rechazados con el archivo intacto; subida y
  descarga normales correctas; *path traversal* sigue bloqueado; hash nuevo de
  600.000 iteraciones y verificación de hashes viejos de 100.000; login correcto,
  cookie con `Max-Age`, token caducado → 401; freno de fuerza bruta (429 tras 5
  fallos/minuto); administrador local sin contraseña sigue funcionando. **37/37 OK.**
- **Compilación Android:** `assembleDebug` correcto con el blindaje; verificado
  dentro del APK (badging `v1.0.1`, `allowBackup=false` en el manifiesto
  empaquetado, `server_free.py` con los nuevos controles, HTML con `escapeAttrJs`,
  dex con `onPageStarted`/`removeJavascriptInterface`/`setCacheMode`, y las
  versiones fijadas de Flask/Werkzeug en `requirements-common.imy`).
- **Regresión:** las pruebas previas de la versión (límite de dispositivos,
  notificaciones, ambos APK) se mantienen; la edición Pro está intacta (sin
  cambios en esta tarea).

---

## 2. Riesgos residuales y recomendaciones

1. **HTTP en claro dentro de la LAN (principal).** El servidor habla HTTP, así que
   la contraseña de acceso viaja sin cifrar entre el invitado y el teléfono: en
   una Wi‑Fi compartida o comprometida podría ser interceptada. Mitigaciones
   actuales: úsalo solo en redes de confianza, activa la contraseña y restringe
   los permisos de invitados. A futuro, HTTPS con certificado local sería la
   mejora mayor, pero complica mucho la experiencia (certificados en cada
   dispositivo invitado); no se ha aplicado para no alterar el funcionamiento.
2. **`flask-limiter` no se incluye en el APK.** El código lo importa si está
   disponible y, si no, registra un sustituto sin límites (con aviso en consola):
   en el APK los `@limiter.limit(...)` por ruta quedan inertes. El freno contra
   fuerza bruta del login es **independiente** (manual: 5 fallos → 429 durante
   60 s) y sí funciona. Para activarlo en una futura versión: añadir
   `flask-limiter` fijado a `app/build.gradle` **y subir** el límite por defecto
   actual (`300 per hour`): la interfaz sondea la API cada 4–15 s (listados,
   permisos, `whoami`, alertas…), más de ~2.500 peticiones/hora por pestaña, por
   lo que 300/h rompería el uso normal. Los límites por ruta (login 10/min,
   mkdir/delete/rename 30/min, upload 60/min, ajustes 20/min) sí serían útiles.
3. **Ajustes del WebView conservados por funcionalidad.** La consola sigue usando
   `setAllowFileAccess`, `setAllowContentAccess` y modo de contenido mixto
   permisivo porque carga recursos locales y habla con el servidor HTTP de la
   LAN. El riesgo queda acotado por el cambio 1.3.6 (sin puente fuera de la
   consola empaquetada). Si se toca `MainActivity`, mantener esa puerta.
4. **Permisos de almacenamiento amplios.** La app pide almacenamiento total
   (`MANAGE_EXTERNAL_STORAGE`) y legado, necesario para la carpeta elegida por el
   usuario y para servirla. Consecuencia práctica: **Google Play probablemente
   rechazaría la app** por este permiso; la publicación en GitHub (instalación
   directa del APK) no tiene ese problema. Tenlo en cuenta si algún día se quiere
   publicar en Play (habría que migrar al selector de documentos y cambiar el
   modelo de carpeta).
5. **Solo ARM64.** `abiFilters 'arm64-v8a'`: los teléfonos con otra arquitectura
   no podrán instalar el APK. Es lo habitual hoy, pero conviene saberlo al
   publicarlo. Añadir `armeabi-v7a`/`x86_64` requeriría recompilar Chaquopy para
   esas ABIs.
6. **Firma de las releases.** El APK publicado en Releases estará firmado con la
   clave de *debug* (compilación local). Es válido para instalar, pero el aviso
   del sistema lo tratará como de depuración; para builds de producción se recomienda firmar con
   una clave propia y **no subir nunca** el keystore ni sus contraseñas al
   repositorio (ya cubierto por `.gitignore`). Conservar la clave: sin ella no
   podrá actualizarse la app instalada manteniendo la firma.
7. **La «contraseña» es opcional pero recomendable.** Sin contraseña, cualquier
   dispositivo de la red puede entrar con los permisos de invitado por defecto
   (que incluyen subir y borrar). El administrador siempre se identifica por ser
   el propio proceso (loopback): ningún invitado puede hacerse pasar por
   administrador a través de la red; la validación de `Host` refuerza además el
   acceso desde dominios ajenos.
8. **Límite de dispositivos por IP.** El conteo es por dirección IP con ventana
   de actividad de 120 s: dos dispositivos tras el mismo NAT/red compartida
   contarían como uno, y cambiar de IP reinicia el conteo. Es una limitación del
   modelo LAN, aceptable para la Free (1–3 invitados). El hueco se libera al
   dejar de haber actividad, y un ya-conectado nunca es expulsado.
9. **Archivos subidos sin escaneo.** Por diseño es un servidor de archivos: se
   acepta cualquier tipo de archivo que los permisos permitan. Los nombres
   peligrosos ya están controlados, pero escanea en tu equipo lo que descargues
   de terceros antes de abrirlo.
10. **Registros en la carpeta compartida.** El historial (`.spm_history.json`) y la
    configuración de límites (`.spm_limit.json`) viven junto a los archivos
    compartidos; la API ya no permite leerlos ni tocarlos, pero quien tenga acceso
    físico a esa carpeta (p. ej., explorador del teléfono) puede verlos. Contienen
    IPs y acciones, no contraseñas (solo el hash, que reside en el almacenamiento
    privado de la app).
11. **Privacidad de las copias.** Con `allowBackup=false` la app no entra en la
    copia automática de Android: al reinstalar habrá que reconfigurar nombre,
    carpeta y contraseña. Es el precio de no exfiltrar el hash de acceso.
12. **El código Python va en claro en el APK** (`.py` dentro de `app.imy`): es
    coherente con publicar el código fuente; no guardes secretos en el código.
13. **Actualizaciones de dependencias.** AGP 8.5.2 / Chaquopy 17.2.0 y las
    versiones fijadas de Flask/Werkzeug son las verificadas en esta compilación.
    Revisarlas periódicamente (p. ej., avisos de seguridad de Werkzeug).

---

## 3. Higiene del repositorio al publicar en GitHub

- `.gitignore` ya excluye: artefactos de compilación, `local.properties`, APKs,
  keystores (`*.jks`, `*.keystore`, `keystore.properties`), cachés de Python y las
  carpetas de datos (`.spm_*`, `servicloud_config.json`). **Verifica con
  `git status` antes del primer `push`** que no entra ningún archivo de esos.
- Publica el APK en **Releases** (adjunto), no en el árbol: el repositorio queda
  ligero y versionado por etiquetas (`v1.0.1`).
- GitHub clasificará la licencia como «Other»/sin clasificar: es lo esperado con
  una licencia propietaria a medida (`LICENCE.md`); no elijas una licencia OSI
  por error, porque eso abriría el código.
- **Prueba final en dispositivo real tras instalar la build blindada:**
  abrir la consola (puente presente), abrir la web invitada desde otro
  dispositivo (sin puente: nada cambia para el invitado), intentar descargar
  `/.spm_limit.json` e `/index.html` (deben dar archivo interno protegido),
  entrar con `Host` de dominio desde el PC del navegador (debe dar 403) y usar la
  IP/nombre del servidor (debe funcionar). Nada de esto se pudo ejercitar aquí
  en hardware real de extremo a extremo.

---

*Verificado sobre el código de la Free 1.0.1 con el blindaje descrito. La edición
Pro no se ha modificado en esta tarea.*
