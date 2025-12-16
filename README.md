
# Todo_List_App_Reac
# Todo List App — Documentación

Proyecto didáctico: frontend en React (Vite) y backend en Express con persistencia en MySQL.

Esta documentación describe qué contiene cada archivo/carpeta del repositorio (basado en los archivos presentes) y explica cómo desplegar el proyecto cuando el frontend se publica en Netlify y el backend + base de datos se hospeden en Railway.

---

## Resumen rápido

- Frontend: React + Vite (carpeta `src/`).
- Backend: Express (archivo `backend/server.js`).
- Base de datos: MySQL (configurada desde `backend/server.js`).
- Despliegue objetivo: Frontend en Netlify; Backend y Base de datos en Railway.

---

## Detalle por archivo y carpeta (basado en el contenido actual)

- `package.json` (raíz): dependencias y scripts del frontend. Scripts relevantes: `dev` (Vite), `build`, `preview`, `lint`.
- `vite.config.js`: configuración de Vite con plugin React y `base` establecido en `/Todo-List-React/`.
- `postcss.config.js`: registra `@tailwindcss/postcss`.
- `index.html`: HTML base que monta la app en `<div id="root">` y carga `/src/main.jsx`.

- `src/main.jsx`: punto de entrada; importa `index.css` y renderiza `App` en `#root`.
- `src/App.jsx`: componente principal. Contiene estado (`tareas`, `input`, `loading`) y funciones que consumen la API (`cargarTareas`, `agregarTarea`, `toggleCompleted`, `eliminarTarea`). Por defecto usa `API_URL = 'http://localhost:5000/api'`.
- `src/TodoItem.jsx`: componente que renderiza una tarea, checkbox y botón de borrar (usa `TrashIcon` de `@heroicons/react`).
- `src/index.css`: importa Tailwind (`@import "tailwindcss";`).
- `src/App.css`: estilos de la app y animaciones.
- `src/assets/`: contiene `react.svg` (activo como recurso estático).

- `backend/package.json`: manifiesto del backend con `express`, `cors`, `mysql2` y scripts `start`/`dev`.
- `backend/server.js`: servidor Express que:
	- Lee configuración de conexión MySQL desde variables de entorno o valores por defecto (DB_HOST, DB_USER, DB_PASSWORD, DB_NAME).
	- Crea/verifica la base `tareas` y la tabla `tareas` con campos `id_tarea`, `tarea`, `completed`, `fecha_creacion`.
	- Endpoints: `GET /api/tareas`, `POST /api/tareas`, `PUT /api/tareas/:id`, `DELETE /api/tareas/:id`, `GET /api/debug`, `GET /api/health`, `POST /api/init-db`.
	- Habilita CORS para `FRONTEND_URL` (por defecto `http://localhost:5173`) y registra logs detallados en consola.

- `.github/workflows/deploy.yml`: workflow para construir y desplegar la carpeta `dist` a `gh-pages` (se ejecuta en push sobre `develop`).
- `.env.example`: archivo de ejemplo con variables sugeridas (añadido): `PORT`, `FRONTEND_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`.

---

## Variables de entorno usadas (resumen)

- Backend (leer en `backend/server.js`):
	- `PORT` — puerto donde se levanta Express (por defecto 5000)
	- `FRONTEND_URL` — origen permitido por CORS (por defecto http://localhost:5173)
	- `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` — credenciales MySQL

- Frontend: actualmente `src/App.jsx` usa la constante `API_URL = 'http://localhost:5000/api'`. Para producción es recomendable reemplazarla por una variable de entorno de Vite (`import.meta.env.VITE_API_URL`).

---

## Despliegue: flujo recomendado (Netlify + Railway)

Nota: a continuación se describen pasos genéricos que aplican cuando el frontend se publica en Netlify y el backend + BD en Railway. Reemplaza los placeholders por las URLs y secretos reales que obtengas al desplegar.

1) Preparar el backend para Railway
- Crear un nuevo proyecto en Railway y conectar tu repositorio, o desplegar manualmente subiendo el código.
- En Railway crea un servicio tipo "Node.js" y configura las variables de entorno (en *Environment Variables*):
	- `PORT` = 5000
	- `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` = valores provistos por el add-on/servicio MySQL de Railway (o tu servicio gestionado)
	- `FRONTEND_URL` = la URL de tu sitio Netlify (por ejemplo `https://your-site.netlify.app`) para CORS
- Si usas el add-on MySQL de Railway, copia las credenciales y pégalas en las variables anteriores.
- Despliega y comprueba el endpoint de salud: `https://<railway-backend-url>/api/health`.

2) Preparar la base de datos en Railway
- Si Railway proporciona un servicio MySQL, puedes usarlo y ejecutar `POST /api/init-db` contra tu backend para crear la base y tablas de ejemplo.
- Alternativamente, conecta un cliente MySQL a las credenciales de Railway y ejecuta el SQL de creación (ver sección "Base de datos" más abajo).

3) Preparar el frontend para Netlify
- En el panel de Netlify, crea un nuevo sitio desde tu repositorio GitHub (o sube la carpeta `dist` manualmente).
- En Netlify configura:
	- Build command: `npm run build`
	- Publish directory: `dist`
	- Environment variable: `VITE_API_URL` = `https://<railway-backend-url>/api` (URL pública de tu backend en Railway)
- En `src/App.jsx` cambia `API_URL` para usar la variable Vite (sugerencia):

```js
// Reemplazar la constante fija por esta línea
const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:5000/api';
```

Nota: en Netlify las variables que empiecen con `VITE_` se inyectan en tiempo de build para Vite.

4) Verificar la integración
- Tras el despliegue, la UI en Netlify debería consumir los endpoints de Railway (por ejemplo `GET https://<railway-backend-url>/api/tareas`).
- Prueba: crear una tarea desde la UI y comprobar que aparece en la base de datos (o en `GET /api/tareas`).

---

## Endpoints principales (resumen)

- `GET /api/tareas` — Listar tareas
- `POST /api/tareas` — Crear tarea (body: `{ "tarea": "texto" }`)
- `PUT /api/tareas/:id` — Actualizar `completed` (body: `{ "completed": true }`)
- `DELETE /api/tareas/:id` — Eliminar tarea
- `GET /api/debug` — Diagnóstico completo
- `GET /api/health` — Estado de salud
- `POST /api/init-db` — Inicializar base y tabla con datos de ejemplo

Usa la URL pública de Railway como prefijo: `https://<railway-backend-url>/api/...`.

---

## SQL de creación (referencia)

```sql
CREATE DATABASE IF NOT EXISTS tareas;
USE tareas;
CREATE TABLE IF NOT EXISTS tareas (
	id_tarea INT PRIMARY KEY AUTO_INCREMENT,
	tarea VARCHAR(500) NOT NULL,
	completed BOOLEAN DEFAULT FALSE,
	fecha_creacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Consejos y buenas prácticas para producción

- No dejar variables sensibles en el código fuente; usar variables de entorno en Railway y Netlify.
- Habilitar HTTPS en ambos servicios (Netlify y Railway ya usan TLS por defecto).
- En el frontend, usar `import.meta.env.VITE_API_URL` para apuntar al backend en producción.

---

Si quieres, hago ahora cualquiera de las siguientes tareas:
- Actualizar `src/App.jsx` para usar `import.meta.env.VITE_API_URL` y hacer commit.
- Añadir instrucciones concretas paso a paso para Railway (capturas de pantalla/guía) o generar `Dockerfile` + `docker-compose.yml`.
- Escribir un archivo `DEPLOY.md` separado con pasos detallados.

Dime qué prefieres y lo implemento.
