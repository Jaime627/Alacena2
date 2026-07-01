# Cómo hacer que todos los integrantes puedan editar la misma alacena

Por defecto, cada persona que instala la app tiene **su propia copia** del inventario guardada en su teléfono — nadie ve los cambios de los demás. Para que todos vean y editen **el mismo** inventario en tiempo real, necesitas conectar la app a una base de datos compartida gratuita (Firebase Firestore). Toma unos 5 minutos, no pide tarjeta de crédito, y solo lo hace **una persona** (la que administra la Alacena).

## Paso 1 — Crear el proyecto gratuito

1. Ve a **https://console.firebase.google.com** e inicia sesión con una cuenta de Google.
2. Haz clic en **"Crear un proyecto"**, ponle un nombre (ej. "mi-alacena") y continúa con las opciones por defecto.
3. Dentro del proyecto, en el menú lateral ve a **Compilación → Firestore Database** y haz clic en **"Crear base de datos"**.
4. Elige **"Iniciar en modo de prueba"** y selecciona la región más cercana a ti.

## Paso 2 — Obtener la configuración

1. En el panel principal del proyecto, haz clic en el ícono **⚙️ → Configuración del proyecto**.
2. Baja hasta "Tus apps" y haz clic en el ícono **`</>`** (Web) para registrar una app web.
3. Ponle un nombre (ej. "Alacena Web") y crea la app. Firebase te mostrará un bloque de código como este:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "mi-alacena-xxxx.firebaseapp.com",
  projectId: "mi-alacena-xxxx",
  storageBucket: "mi-alacena-xxxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

Copia esos 6 valores.

## Paso 3 — Pegarlos en la app

1. Abre el archivo **`index.html`** con un editor de texto (Bloc de notas, TextEdit, VS Code, etc.).
2. Busca el bloque `FIREBASE_CONFIG` cerca del inicio del `<script>` (busca "PEGA_AQUI").
3. Reemplaza cada valor `"PEGA_AQUI..."` con el valor correspondiente que copiaste en el paso 2.
4. Guarda el archivo.

## Paso 4 — Ajustar los permisos (importante)

Por defecto, el "modo de prueba" de Firestore deja de funcionar automáticamente después de 30 días. Para que la app siga funcionando después, en la consola de Firebase ve a **Firestore Database → Reglas** y reemplaza el contenido por:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /alacena/{document=**} {
      allow read, write: if true;
    }
  }
}
```

Haz clic en **"Publicar"**.

> ⚠️ Esto deja la base de datos abierta a cualquiera que tenga la configuración (que queda visible en el código de la app). Es un nivel de seguridad razonable para una alacena familiar privada que no vas a publicar en internet, pero no la uses para datos sensibles. Si más adelante quieres restringir el acceso solo a tu familia, se puede agregar un inicio de sesión (Firebase Authentication) — pídeme ayuda si llegas a necesitarlo.

## Paso 5 — Volver a publicar y compartir

1. Sube de nuevo los archivos (`index.html`, `manifest.json`, `sw.js`, los íconos) a tu hosting (Netlify, GitHub Pages, etc.), reemplazando los anteriores.
2. Si algún integrante ya había instalado la app antes de este cambio, pídele que **elimine la app de su pantalla de inicio y la vuelva a instalar** desde la misma URL, para asegurarse de que reciba la versión con sincronización activada (el modo sin conexión guarda una copia en caché).
3. Comparte la URL con cada integrante para que la abra en Safari (iPhone) o Chrome (Android) y toque **"Añadir a pantalla de inicio"**.

Listo — a partir de ahí, cualquier producto que alguien agregue, edite o marque como agotado se actualizará automáticamente en el teléfono de todos los demás integrantes, y cualquiera puede agregar o quitar integrantes desde Ajustes.

## Cómo saber si está funcionando

Abre la app y ve a **Ajustes → Sincronización compartida**. Si dice *"Activa"*, todo quedó bien conectado. Si dice *"No configurada"*, revisa que hayas pegado bien los 6 valores en el Paso 3.
