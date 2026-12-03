# Customer Dashboard (Svelte 5 + SvelteKit + TypeScript + Tailwind CSS)

Panel de control moderno y responsive para la gestión de clientes, integrado con una API backend desarrollada en Python + FastAPI.

---

## Características Principales

1. **Título del Dashboard:** `"Customer Dashboard"`.
2. **Filtro por Estado:** Permite filtrar dinámicamente los clientes por estado:
   - *Todos*
   - *Activos* (`ACTIVE`)
   - *Pendientes* (`PENDING`)
   - *Bloqueados* (`BLOCKED`)
3. **Búsqueda por Email:** Barra de búsqueda en tiempo real que filtra los registros por correo electrónico de forma insensible a mayúsculas/minúsculas y espacios.
4. **Componente Reutilizable (`StatusBadge`):** Componente dedicado ubicado en `src/lib/components/StatusBadge.svelte` para renderizar las insignias de estado con colores distintivos.
5. **Modal de Detalle:** Al hacer clic en el botón **"Ver detalle"** de cualquier tarjeta, se abre un modal flotante (`src/lib/components/CustomerModal.svelte`) con la información completa del cliente.
6. **Manejo Robusto de Estados:**
   - **Loading:** Indicador de carga animado.
   - **Error de API:** Alerta clara en caso de fallos de conexión o problemas con CORS.
   - **Lista Vacía:** Vista informativa cuando no hay clientes o no coinciden con los filtros aplicados.
7. **Diseño Responsive:** Optimizado para una visualización fluida y profesional en **Desktop**, **Tablet** y **Mobile**.

---

## Integración con el Backend (FastAPI)

Este frontend se comunica con la API RESTful expuesta por el backend en Python:
* **Endpoint Consumido:** `http://127.0.0.1:8000/customers`
* **Configuración de CORS:** Es obligatorio que el backend FastAPI tenga configurado `CORSMiddleware` para permitir solicitudes desde el origen del frontend (ej. `http://localhost:5173` o `http://127.0.0.1:5173`).

---

## Estilos

* Se utiliza **Tailwind CSS** mediante el CDN oficial cargado en `src/app.html`.

---

## Requisitos Previos

* **Node.js** (versión LTS recomendada)
* **npm**
* Backend FastAPI ejecutándose localmente en `http://127.0.0.1:8000`.

---

## Instalación y Arranque del Entorno de Desarrollo

1. **Instalar dependencias:**
   ```bash
   npm install
   ```

2. **Ejecutar el servidor de desarrollo local con Vite:**
   ```bash
   npm run dev
   ```
   *(O bien, iniciar el servidor y abrir automáticamente en el navegador con `npm run dev -- --open`)*

3. **Verificación de Tipos y Calidad de Código:**
   ```bash
   npm run check
   ```

---

## Compilación para Producción

1. **Generar el build optimizado:**
   ```bash
   npm run build
   ```

2. **Previsualizar la compilación de producción localmente:**
   ```bash
   npm run preview
   ```

