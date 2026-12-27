# NEON VF — Nautilus Lab Arcade

Pequeña arcade web creada con HTML, CSS y JavaScript. La página reúne dos experiencias interactivas en Canvas:

- **Arkanoid:** juego de romper bloques con teclado y controles táctiles para móvil.
- **Spin de la Suerte:** ruleta interactiva.

## Tecnologías y servicios

- HTML, CSS y JavaScript.
- Canvas 2D para los gráficos de los juegos.
- `localStorage` para conservar la puntuación local en el navegador.
- Integración del SDK de CrazyGames para funciones de plataforma y anuncios.
- Enlaces externos a SoundCloud, Ko-fi y Gumroad.

La experiencia básica puede ejecutarse en un navegador moderno. Algunas funciones de plataforma, como anuncios o sincronización de puntuaciones, dependen de servicios externos y de su configuración.

## Ejecutar localmente

Clona el repositorio:

```bash
git clone https://github.com/ferplex/NEONR.git
cd NEONR
```

Abre `index.html` en un navegador moderno. Si prefieres servirlo por HTTP:

```bash
python3 -m http.server 8000
```

Visita `http://localhost:8000`.

## Estado y limitaciones

Este repositorio contiene una implementación web de dos juegos. La integración con CrazyGames está presente en el código; su funcionamiento en producción requiere configurar y probar el proyecto dentro de la plataforma correspondiente. La sincronización remota de puntuaciones no está configurada en el código actual.

## Créditos

Nautilus Lab · [@ferplex](https://github.com/ferplex)
