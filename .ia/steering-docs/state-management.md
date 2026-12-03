# Gestión de Estado y Datos (state-management.md)

## Objetivo
Configuración y reglas de buenas prácticas para la gestión de estado y llamadas a APIs en el frontend de Svelte + Vite.

## Gestión de Estado
* Utilizar Svelte Stores (`writable`, `readable`, `derived`) o Runes globales según la complejidad de la aplicación.
* Mantener el estado local dentro de los componentes usando `$state` cuando no requiera compartirse globalmente.

## Comunicación con APIs (Backend)
* Utilizar `fetch` nativo de SvelteKit en `+page.js` / `+page.server.js` para carga de datos en servidor o cliente.
* Gestionar adecuadamente los estados de carga (`loading`) y errores (`error`) en la interfaz de usuario.
