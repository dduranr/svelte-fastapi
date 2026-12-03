# Arquitectura del Proyecto Frontend (architecture.md)

## Objetivo
Este documento define la estructura y componentes del proyecto basado en Svelte, SvelteKit, TypeScript y Vite, así como la integración con servicios externos.

## Runtime y Tecnologías
* **Node.js:** Versión LTS recomendada.
* **Framework:** Svelte 5 / SvelteKit
* **Lenguaje:** TypeScript (estricto)
* **Build Tool:** Vite
* **Estilos / CSS:** Tailwind CSS (cargado mediante CDN oficial en `app.html`).

## Integración con Backend y APIs
* **Backend Externo:** FastAPI Simple CRUD (Python)
* **Endpoint Consumido:** `http://127.0.0.1:8000/customers`
* **Requisito de CORS:** El backend FastAPI **debe tener configurado `CORSMiddleware`** permitiendo el origen del frontend (ej. `http://localhost:5173` o `http://127.0.0.1:5173`) para evitar que el navegador bloquee las respuestas de la API (`Load failed`).
* **Datos del Cliente:**
  - `id` (Identificador único)
  - `name` (Nombre del cliente)
  - `email` (Correo electrónico)
  - `status` (`ACTIVE`, `PENDING`, `BLOCKED`)
  - `created_at` (Fecha de creación)

## Estructura del Proyecto
* `src/`: Directorio principal de código fuente.
  * `routes/`: Vistas y páginas basadas en enrutamiento por archivos de SvelteKit (`+page.svelte`, `+layout.svelte`).
  * `lib/`: Componentes reutilizables, utilidades y stores.
  * `app.html`: Plantilla HTML principal (incluye CDN de Tailwind).
  * `app.d.ts`: Definiciones de tipos globales para SvelteKit.
* `static/`: Recursos estáticos públicos.
* `vite.config.js`: Configuración de Vite.
* `jsconfig.json`: Configuración de TypeScript / JS para resolución de rutas (`#lib`).



