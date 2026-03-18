# 🔐 Multisesiones-App

Aplicación full-stack para la gestión de autenticación y sesiones múltiples, con soporte para login local y OAuth con Google. Desarrollada con **Node.js + Express** en el backend y **Angular** en el frontend, orquestada con **Docker Compose**.

---

## 🧱 Stack Tecnológico

| Capa       | Tecnología                                    |
|------------|-----------------------------------------------|
| Frontend   | Angular 20, TypeScript                        |
| Backend    | Node.js 20, Express 5                         |
| Base de datos | PostgreSQL 16                              |
| Auth       | JWT (Access + Refresh Tokens), OAuth Google   |
| Contenedores | Docker, Docker Compose                      |
| Admin BD   | Adminer                                       |

---

## 📁 Estructura del Proyecto

```
multisesiones-app/
├── backend/                  # API REST con Node.js + Express
│   ├── src/
│   │   ├── app.js            # Punto de entrada del servidor
│   │   ├── controllers/      # Lógica de negocio
│   │   ├── routes/           # Rutas de la API
│   │   ├── middleware/       # Middlewares (auth, etc.)
│   │   └── db/               # Conexión a PostgreSQL
│   ├── sql/
│   │   └── init.sql          # Script de inicialización de la BD
│   ├── .env.example          # Plantilla de variables de entorno
│   ├── Dockerfile
│   └── package.json
├── frontend/                 # SPA en Angular
│   ├── src/
│   │   ├── app/              # Componentes, rutas, servicios
│   │   └── styles.css        # Estilos globales
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml        # Orquestación de servicios
└── README.md
```

---

## 🚀 Inicio Rápido con Docker Compose

### Prerrequisitos

- [Docker](https://www.docker.com/get-started) y Docker Compose instalados

### 1. Clonar el repositorio

```bash
git clone https://github.com/Rivangel/Multisesiones-app.git
cd Multisesiones-app
```

### 2. Configurar variables de entorno del backend

```bash
cp backend/.env.example backend/.env
```

Edita `backend/.env` y reemplaza los valores de ejemplo con tus propias credenciales:

- Genera los JWT secrets con Node.js:
  ```bash
  node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
  ```
- Configura tus credenciales de Google OAuth en [Google Cloud Console](https://console.cloud.google.com/)

### 3. Levantar todos los servicios

```bash
docker compose up --build
```

Esto levantará:

| Servicio   | URL                          |
|------------|------------------------------|
| Frontend   | http://localhost:4200        |
| Backend    | http://localhost:3000        |
| Adminer    | http://localhost:8080        |
| PostgreSQL | localhost:5433               |

> 💡 La base de datos se inicializa automáticamente con el script `backend/sql/init.sql`

---

## 🛠️ Desarrollo Local (sin Docker)

### Backend

```bash
cd backend
cp .env.example .env
# Edita .env con DB_HOST=localhost
npm install
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm start
# Abre http://localhost:4200
```

> ⚠️ Para desarrollo local sin Docker, necesitas tener PostgreSQL corriendo en tu máquina con los valores configurados en `.env`.

---

## 🔑 API Endpoints

| Método | Ruta                          | Descripción                        |
|--------|-------------------------------|------------------------------------|
| POST   | `/api/auth/register`          | Registro de nuevo usuario          |
| POST   | `/api/auth/login`             | Login con email y contraseña       |
| POST   | `/api/auth/refresh`           | Renovar access token               |
| POST   | `/api/auth/logout`            | Cerrar sesión (invalida el token)  |
| GET    | `/api/auth/google`            | Iniciar login con Google OAuth     |
| GET    | `/api/auth/google/callback`   | Callback de Google OAuth           |
| GET    | `/api/health`                 | Verificar estado del servidor      |

---

## 🗄️ Esquema de Base de Datos

```sql
-- Tabla de usuarios (soporta login local y OAuth)
users (id, email, password, nombre, rol, oauth_provider, oauth_id, activo, ...)

-- Tabla de refresh tokens (para sesiones múltiples)
refresh_tokens (id, user_id, token, expires_at, revocado, ...)
```

---

## 🔒 Seguridad

- Las contraseñas se hashean con **bcrypt** (12 rondas)
- Autenticación via **JWT** con tokens de acceso de corta duración (15 min) y refresh tokens (7 días)
- Los refresh tokens son almacenados en la BD y pueden ser revocados individualmente (soporte para múltiples sesiones)
- Las credenciales sensibles **nunca se suben al repositorio** — usa `.env.example` como plantilla

---

## 📝 Variables de Entorno

Ver [`backend/.env.example`](./backend/.env.example) para la lista completa de variables requeridas.

---

## 📄 Licencia

ISC
