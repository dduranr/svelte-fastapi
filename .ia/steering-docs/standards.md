# Estándares de Código Svelte + Vite (standards.md)

## Objetivo
Definir las normas de desarrollo para asegurar la consistencia, calidad y mantenibilidad del frontend.

## Documentación y Referencias
* [Svelte Documentation](https://svelte.dev/)
* [SvelteKit Documentation](https://svelte.dev/docs/kit)
* [Vite Documentation](https://vite.dev/)

## Estándares de Codificación
* **Convenciones de Nombres:**
    * **kebab-case:** Para nombres de archivos de componentes o carpetas (ej. `user-card.svelte`).
    * **PascalCase:** Para nombres de componentes al importarlos o usarlos en Svelte (ej. `<UserCard />`).
    * **camelCase:** Para variables, funciones y propiedades.
* **Idioma:**
    * **Código:** Variables, funciones, componentes y propiedades en inglés.
    * **Textos de UI / Comentarios:** En español o inglés según los requisitos de internacionalización del proyecto.
* **Buenas Prácticas en Svelte 5:**
    * Utilizar Runes (`$state`, `$derived`, `$effect`) en lugar de la reactividad tradicional basada en asignaciones de Svelte 3/4.
    * Mantener los componentes limpios y modulares.
