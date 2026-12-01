# TechNova · Boilerplate web con Flexbox

Maqueta de una tienda de tecnologia construida con **HTML5 semantico y CSS propio**,
sin frameworks de layout. El objetivo de la practica era demostrar el dominio del
modelo **Flexbox**, de las **variables CSS** y del **posicionamiento**.

**Demo:** https://sandraberna06.github.io/technova/

## Tecnologias

- HTML5 semantico (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`).
- CSS3 propio en `css/styles.css`, organizado en 8 bloques numerados.
- Flexbox, variables CSS, `position: sticky`, `absolute` y `fixed`.
- Normalize 8.0.1, Google Fonts (Inter) y Font Awesome por CDN.

## Estructura

```text
technova/
├── index.html      # Estructura y contenido
├── css/styles.css  # Todo el diseno, comentado por bloques
├── img/            # Ilustraciones SVG de los productos
├── design.md       # Decisiones de diseno
└── README.md
```

## Como verlo

1. Abre `index.html` en el navegador. No necesita servidor ni instalacion.
2. Necesita conexion para cargar las fuentes y los iconos desde CDN.

## Mapa de la rubrica (defensa)

| Criterio | Donde se demuestra |
|---|---|
| Tecnologias y calidad tecnica (25 %) | HTML semantico en `index.html:24-98`; variables en `css/styles.css:2-12`; Flexbox en `33-38`, `84` y `108-111`. |
| Funcionalidades y requisitos (25 %) | Submenu en `index.html:31-35` y `css/styles.css:62-78`; header sticky en `41-52`; boton fijo en `151-164`. |
| Estetica, usabilidad y responsive (25 %) | Paleta y tipografia en `css/styles.css:2-12`; tarjetas en `108-122`; aviso: el layout es fijo por enunciado y no hay media queries. |
| GitHub y documentacion (10 %) | Este README, `design.md` y el despliegue en GitHub Pages. |
| Defensa y comprension (15 %) | Explicar Flexbox, `flex:1`, `box-sizing` y la diferencia entre `sticky` y `fixed`. |

> Demo en 90 segundos: scroll para el header sticky, hover en Productos para el
> submenu, cambio de `--accent` en DevTools y bajada al footer para el boton fijo.

