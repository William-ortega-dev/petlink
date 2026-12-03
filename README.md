# PetLink 🐾

Plataforma web de adopción responsable y bienestar animal en Colombia. Conecta personas adoptantes con refugios y responsables de mascotas.

**Demo:** https://petlink-ten.vercel.app

> La demo usa planes gratuitos, así que la primera carga puede tardar un poco.

## Funcionalidades

- Catálogo de mascotas con búsqueda, filtros y vista de detalle.
- Registro, inicio de sesión, perfil y cambio de contraseña.
- Solicitudes de adopción y formalización transaccional.
- Paneles por rol: administrador, adoptante, refugio, veterinario y hogar temporal.
- Citas, historial médico y vacunas.
- Registro de donaciones (sin cobros) y seguimientos.

## Tecnologías

| Parte | Herramientas |
|---|---|
| Frontend | React 19, Vite, React Router, Axios, Bootstrap 5 |
| Backend | PHP 8.2, Laravel 12, Sanctum |
| Base de datos | PostgreSQL (Supabase en la demo) |
| Despliegue | Vercel (frontend) y Render (API) |

## Estructura

- `backend/`: API, migraciones, modelos, políticas y seeders.
- `frontend/`: interfaz en React.
- `docs/`: modelo de datos y rutas de la API.

## Ejecutar en local

Requisitos: PHP 8.2+ (con `pdo_pgsql` y `pgsql`), Composer, Node.js 20.19+ y PostgreSQL 16+ o Docker.

Base de datos (con Docker):

```bash
docker compose up -d postgres
```

Backend:

```bash
cd backend
cp .env.example .env
composer install
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

Frontend, en otra terminal:

```bash
cd frontend
cp .env.example .env
npm ci
npm run dev
```

## Pruebas

```bash
cd backend && php artisan test     # requiere la base petlink_test
cd frontend && npm run lint && npm run build
```

## Pendientes

- Recuperación de contraseña por correo (falta configurar SMTP).
- Pasarela de pagos para donaciones.
- Completar las pruebas de integración.

## Autor

William Ortega ([@William-ortega-dev](https://github.com/William-ortega-dev)), estudiante de Ingeniería de Sistemas en la UFPSO. Proyecto desarrollado con apoyo de herramientas de IA.
