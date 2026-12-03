# Intercambio Navideño (versión GitHub Pages)

Archivos: `index.html` (la app), `firebase-config.js` (tus claves), `firestore.rules` (reglas de seguridad).
Nadie de la familia necesita cuenta: entran con nombre y PIN. Solo tú entras como organizador con correo y contraseña.

## 1. Crear el proyecto de Firebase (gratis)
1. Entra a https://console.firebase.google.com y crea un proyecto (puedes desactivar Analytics).
2. En **Compilación > Firestore Database** pulsa *Crear base de datos*, modo producción, región cercana (por ejemplo `us-central`).

## 2. Registrar la app web
En **Configuración del proyecto > Tus apps > Web (`</>`)** registra una app. Copia `apiKey`, `authDomain`, `projectId` y `appId`.

## 3. Pegar las claves
Abre `firebase-config.js` y reemplaza los `PEGA_AQUI`. Estas claves no son secretas; la seguridad la dan las reglas del paso 5.

## 4. Crear tu usuario organizador
1. En **Compilación > Authentication > Comenzar**, activa el método *Correo electrónico/contraseña*.
2. En la pestaña *Users* pulsa *Agregar usuario* con tu correo y una contraseña.
3. Copia el **UID** de ese usuario y pégalo en `ADMIN_UID` (en `firebase-config.js`).

## 5. Publicar las reglas
En **Firestore > Reglas** pega el contenido de `firestore.rules`, cambia `PEGA_AQUI_TU_UID` por tu UID y pulsa *Publicar*.

## 6. Subir a GitHub
1. Crea un repositorio nuevo y sube los 3 archivos (más este).
2. En **Settings > Pages**, elige *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
3. En un minuto tendrás un enlace tipo `https://tu-usuario.github.io/nombre-del-repo/`. Compártelo con la familia.
Cada cambio que subas al repositorio se actualiza solo en línea.

## Cómo se usa
- Familia: entra con nombre y PIN de 4 números, escribe 3 opciones (entre $400 y $500) y, tras el sorteo, descubre a quién le regala.
- Tú: al final de la página pulsa *Soy el organizador*, inicia sesión y verás el panel para hacer o reiniciar el sorteo y quitar personas.
- Música: el botón de abajo a la derecha activa una versión sintetizada de Jingle Bells (el navegador exige que se active con un toque).

## Límites de privacidad
La privacidad es de nivel familiar, no de banco. Las reglas permiten que cualquiera con el enlace lea la lista y el resultado del sorteo, y la app solo muestra a cada quien lo suyo. Alguien con conocimientos técnicos podría ver quién le regala a quién abriendo las herramientas del navegador. El PIN evita que un familiar entre por error con tu nombre, pero no protege contra alguien que lo intente a propósito.
