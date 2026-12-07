# Portafolio de MNooker

Sitio personal de **José Ángel Sebastián Betancourt**, estudiante de ingeniería de software en Nuevo Casas Grandes, Chihuahua. Publicado con GitHub Pages en <https://mnooker.github.io>.

## Características

- HTML semántico en español, sin frameworks ni dependencias.
- Accesible: enlace para saltar al contenido, foco visible, navegación por teclado y textos descriptivos en los enlaces.
- Tema claro y oscuro automático (`prefers-color-scheme`).
- Diseño responsive con CSS Grid y variables CSS.
- Respeta `prefers-reduced-motion`.
- Metadatos SEO y Open Graph.

## Estructura

```text
.
├── index.html      # Página principal
├── styles.css      # Estilos y temas
├── utpaquime/      # Sitio independiente
└── README.md
```

## Ejecutar en local

```bash
git clone https://github.com/MNooker/MNooker.github.io.git
cd MNooker.github.io
python3 -m http.server 8000
```

Abre <http://localhost:8000>.

## Personalizar

- Los colores están en las variables de `:root` dentro de `styles.css`.
- Para añadir un proyecto, copia un bloque `<article class="card">` en la sección `#proyectos` de `index.html`.

## Proyectos destacados

| Proyecto | Tecnología |
| --- | --- |
| [El Horno](https://github.com/MNooker/El-Horno) | Python |
| [Dayas](https://github.com/MNooker/Dayas) | JavaScript |
| [Sistema Geométrico](https://github.com/MNooker/SistemaGeometrico) | Python |
| [Triángulo de Pascal](https://github.com/MNooker/Triangulo-de-Pascal) | Python |

## Contacto

GitHub: [@MNooker](https://github.com/MNooker)
