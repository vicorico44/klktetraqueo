# Configurar Google Drive Sync

La app funciona siempre en local con `localStorage`. Google Drive es un respaldo opcional: si no hay conexión o no inicias sesión, puedes seguir usando el tracker con normalidad.

## 1. Crear el proyecto en Google Cloud Console

1. Entra en [Google Cloud Console](https://console.cloud.google.com/) con la cuenta de Google cuyo Drive quieres usar.
2. Arriba a la izquierda, abre el selector de proyectos y pulsa **Nuevo proyecto**.
3. Elige un nombre, por ejemplo `OSRS Life Tracker`, y pulsa **Crear**.
4. Selecciona el proyecto nuevo en el selector superior.

No hace falta activar facturación para usar la API de Drive en este flujo personal.

## 2. Habilitar Google Drive API

1. Ve a **APIs y servicios → Biblioteca**.
2. Busca **Google Drive API**.
3. Ábrela y pulsa **Habilitar**.

Documentación oficial: [Google Drive API](https://developers.google.com/drive/api/guides/enable-drive-api).

## 3. Configurar la pantalla de consentimiento OAuth

La interfaz de Google Cloud cambia de vez en cuando; los nombres pueden aparecer como **Google Auth Platform**, **Pantalla de consentimiento OAuth** o **Audiencia**.

1. Ve a **APIs y servicios → Pantalla de consentimiento OAuth** (o **Google Auth Platform → Empezar / Audiencia**).
2. Si es la primera vez, pulsa **Empezar** o **Configurar**.
3. En **Información de la aplicación**:
   - Nombre de la app: `OSRS Life Tracker`.
   - Correo de asistencia del usuario: usa tu propio correo.
   - Correo del desarrollador: usa tu propio correo.
4. En **Público** o **Tipo de usuario**, elige **External** (Externo).
5. En **Usuarios de prueba** (Test users), pulsa **Add users** y añade tu propia cuenta de Google. Sin este paso, Google bloqueará la autorización mientras la app esté en modo Testing.
6. En **Acceso a los datos** o **Permisos**, añade manualmente el permiso:

   ```text
   https://www.googleapis.com/auth/drive.file
   ```

   Es el único permiso que pide la app. Permite crear y acceder a los archivos que la app abre o crea, incluido `osrs_stats.json`; no da acceso general a todo el Drive.
7. Guarda los cambios. No hace falta publicar la app ni pasar la verificación: para uso personal, deja el estado en **Testing** y mantén tu cuenta añadida como test user.

En modo Testing, Google puede pedirte volver a autorizar cada cierto tiempo. Es normal; pulsa **Conectar con Google Drive** de nuevo.

## 4. Crear la credencial OAuth Client ID

1. Ve a **APIs y servicios → Credenciales**.
2. Pulsa **Crear credenciales → ID de cliente de OAuth**.
3. En **Tipo de aplicación**, elige **Aplicación web**.
4. Ponle un nombre, por ejemplo `OSRS Life Tracker web`.
5. En **Orígenes autorizados de JavaScript**, añade el origen local exacto:

   ```text
   http://localhost:8080
   ```

   Un **origen** es esquema + dominio + puerto; no incluye ruta, archivo ni barra final. Por eso se añade `http://localhost:8080`, no `http://localhost:8080/osrs_tracker.html`.

6. Si vas a publicar la app con HTTPS, añade también el origen de producción. Deja estas líneas como referencia y sustituye los marcadores por los datos reales:

   ```text
   # GitHub Pages (origen del sitio, sin ruta del proyecto):
   # https://TU-USUARIO.github.io
   # Netlify:
   # https://TU-SITIO.netlify.app
   ```

   Si usas un dominio propio, añade ese dominio. Puedes añadir varios orígenes a la misma credencial.

7. No hace falta configurar un **URI de redirección** para este flujo de Google Identity Services con token de acceso. El flujo usa la ventana emergente de Google y comprueba el origen autorizado.
8. Pulsa **Crear** y copia el **Client ID**. Tiene un formato parecido a `1234567890-abc.apps.googleusercontent.com`.

Usa solo el **Client ID**. No pegues el **Client secret** en el HTML, en este repositorio ni en el campo de la app: este flujo no lo necesita.

## 5. Servir la app en local

Abre una terminal, entra en la carpeta que contiene `osrs_tracker.html` y ejecuta:

```bash
cd /ruta/a/03_Habitos
python3 -m http.server 8080
```

Después abre:

```text
http://localhost:8080/osrs_tracker.html
```

No abras la app con `file://` para probar Google Drive ni la PWA: el flujo OAuth necesita el origen HTTP autorizado y el service worker solo se registra en `http://localhost` o HTTPS. Si lanzas el servidor desde la carpeta raíz del repositorio, la URL será `http://localhost:8080/03_Habitos/osrs_tracker.html`, pero el origen seguirá siendo `http://localhost:8080`.

Para detener el servidor, pulsa `Ctrl+C` en la terminal.

## 6. Conectar y sincronizar

1. Abre la app en `http://localhost:8080/osrs_tracker.html`.
2. En **Google Drive Sync**, pega el Client ID. Se guarda en `localStorage` para no tener que escribirlo de nuevo.
3. Pulsa **Conectar con Google Drive**, elige tu cuenta y acepta el permiso.
4. La app busca `osrs_stats.json`:
   - Si no existe, lo crea en tu Drive con el estado actual.
   - Si existe y coincide con el estado local, solo actualiza la fecha de última sincronización.
   - Si existe y es distinto, muestra un aviso con tres opciones: **Usar local**, **Usar remoto** o **Fusionar por fecha**.
5. Mientras estás conectado, cada modificación del tracker se guarda primero en local y se sube a Drive automáticamente tras unos 2,5 segundos sin cambios adicionales. **Sincronizar ahora** fuerza una comprobación y descarga inmediata.
6. **Desconectar** borra la sesión de esta pestaña (y revoca el token si Google está disponible), pero no borra los datos locales ni el archivo de Drive.

La sesión de Google se recuerda al recargar la misma pestaña mientras el token siga vigente. En una pestaña o navegador nuevo, Google exige una acción del usuario: pulsa **Conectar con Google Drive** otra vez. El token de acceso nunca se guarda en `localStorage`; solo vive en `sessionStorage` mientras dure la sesión. El Client ID sí queda en `localStorage`.

## 7. Publicar con HTTPS (GitHub Pages, Netlify…)

1. Publica la carpeta `03_Habitos` conservando juntos `osrs_tracker.html`, `manifest.json`, `sw.js` y los iconos.
2. Copia el origen HTTPS real (por ejemplo `https://usuario.github.io` o `https://tu-sitio.netlify.app`) y añádelo en **Orígenes autorizados de JavaScript** del mismo Client ID.
3. Espera unos minutos a que Google aplique el cambio y abre la URL HTTPS de la app.
4. Pega el mismo Client ID en la app publicada. El archivo `osrs_stats.json` se busca en la cuenta de Google con la que autorices esa copia.

No incluyas rutas como `/03_Habitos/` en el origen. Si publicas en GitHub Pages como sitio de proyecto, el origen es `https://TU-USUARIO.github.io`; si usas un dominio personalizado, será ese dominio.

## Qué se guarda en el JSON

El archivo de Drive y el botón **Exportar JSON** usan el mismo formato. Ejemplo de estructura, con valores meramente ilustrativos:

```json
{
  "app": "osrs-habitos-tracker",
  "version": 1,
  "exportedAt": "2026-01-01T00:00:00.000Z",
  "updatedAt": "2026-01-01T00:00:00.000Z",
  "data": {
    "version": 1,
    "createdAt": "2026-01-01T00:00:00.000Z",
    "updatedAt": "2026-01-01T00:00:00.000Z",
    "skills": {},
    "daily": {},
    "quests": [],
    "workouts": [],
    "books": [],
    "bossLog": [],
    "events": [],
    "achievements": {}
  }
}
```

`updatedAt` es un timestamp ISO. En `data`, `skills` son las habilidades, `daily` las misiones diarias, `quests` las entregas, `workouts` los entrenamientos, `books` las lecturas, `bossLog` los movimientos de empleo, `events` el historial y `achievements` los logros. **Exportar JSON** e **Importar JSON** siguen siendo el respaldo manual y funcionan sin Google.

### Qué hace «Fusionar por fecha»

- Une listas y objetos de los dos lados; los elementos que solo existen en un lado se conservan.
- Si el mismo registro está en ambos, elige la versión con la fecha más reciente. En misiones diarias, una tarea completada no se pierde porque la otra copia esté sin completar; si ambas están completadas, gana la fecha de finalización más reciente.
- En misiones, conserva hitos completados de las dos copias. En habilidades mantiene la XP mayor de cada habilidad; en logros conserva la fecha del primero. En eventos e historial descarta duplicados por identificador.
- Deduplica las misiones diarias y quests de plantilla que tengan el mismo título, habilidad y fecha, para no repetir las tarjetas iniciales.
- No puede detectar eliminaciones hechas por separado: si un elemento se borró en un dispositivo y sigue en el otro, la fusión lo conservará. Para una copia exacta, usa **Usar local** o **Usar remoto**.

## PWA y uso offline

- `manifest.json` define el nombre **OSRS Life Tracker**, el modo `standalone` y los colores oscuros.
- `sw.js` cachea el HTML, el manifest y los iconos para abrir la app sin conexión. No cachea Google Drive ni el script de identidad de Google.
- En Chrome o Edge puedes usar **Instalar aplicación** desde el menú del navegador cuando sirvas la app por `localhost` o HTTPS. En Safari de iOS puedes usar **Compartir → Añadir a pantalla de inicio**.
- El service worker necesita `http://localhost` o HTTPS; con `file://` la app sigue funcionando, pero no se instala como PWA ni se registra el worker.
- Sin conexión, el tablero abre y guarda en `localStorage`. Al recuperar la conexión, los cambios pendientes se envían a Drive si la sesión sigue autorizada.

## Problemas frecuentes

- **«Este origen no está autorizado» / `origin_mismatch`**: añade el origen exacto en Google Cloud (sin ruta ni barra final), guarda y espera unos minutos. Revisa que la URL no haya cambiado de puerto.
- **La ventana de Google no se abre**: permite ventanas emergentes para el sitio. Si el bloqueador bloquea `accounts.google.com`, desactívalo solo para esa ventana y reintenta.
- **Google deniega el acceso (403)**: comprueba que el Client ID pertenece al proyecto con Google Drive API habilitada, que añadiste tu cuenta como test user y que aceptaste el permiso `drive.file`. Si cambiaste de cuenta, desconecta y vuelve a conectar.
- **«La sesión de Google ha caducado» (401)**: el token de acceso caducó o se revocó. Pulsa **Conectar con Google Drive**.
- **No se encuentra `osrs_stats.json`**: la app lo busca o lo crea automáticamente. El permiso `drive.file` solo muestra archivos creados o abiertos por la app; no se incluyen otros archivos del Drive.
- **No se sube un cambio estando sin conexión**: es lo esperado. Mira el mensaje de estado; al volver Internet, la app reintenta. **Sincronizar ahora** también reintenta.
- **Hay un aviso de conflicto**: elige una de las tres opciones. Cerrar el diálogo sin elegir no sobrescribe nada; vuelve a pulsar **Sincronizar ahora** para retomarlo.
- **La PWA no aparece como instalable**: comprueba que estás en `localhost` o HTTPS y que `manifest.json`, `sw.js` y los tres PNG están en la misma carpeta que el HTML.
- **He borrado los datos del sitio**: el estado local se pierde. Vuelve a conectar o usa **Importar JSON** con una copia; Drive no se borra al limpiar el navegador.

## Seguridad y privacidad

- El Client ID es un identificador público, no una contraseña. Aun así, no lo acompañes de ningún client secret.
- El token de acceso se mantiene en `sessionStorage` (se pierde al cerrar la pestaña) y se envía solo a `www.googleapis.com` mediante HTTPS.
- El archivo de Drive vive en la cuenta que autoriza el usuario. Esta app no incluye credenciales, analíticas ni servidores propios.
- Antes de cambiar de dispositivo o borrar datos del navegador, descarga una copia con **Exportar JSON**.
