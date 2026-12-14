# Encaja

Rompecabezas online hecho con [Astro](https://astro.build).

## Probar en tu computadora

Necesitas Node.js 22 o más nuevo.

    npm install
    npm run dev

## Publicar en Vercel

Importa este repositorio en Vercel. Detecta Astro solo, no hay que configurar nada.

## Estructura

- `src/pages/index.astro`: la página
- `src/layouts/Base.astro`: cabecera HTML y fuentes
- `src/components/`: título, controles y tablero
- `src/scripts/juego.js`: la lógica del rompecabezas
- `src/scripts/fotos.js`: la lista de fotos
- `src/styles/global.css`: colores y estilos
- `public/fotos/`: las imágenes
