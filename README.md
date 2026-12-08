# Maqueta Cisco · Bootstrap 5

Maqueta web responsive de una página corporativa inspirada en Cisco, construida con **HTML5 y Bootstrap 5.3**. Practica el sistema de rejilla (grid), los componentes de Bootstrap (navbar, cards, collapse, accordion) y un efecto de aparición suave al hacer scroll.

## Vista previa

> Añade aquí una captura de pantalla del sitio, por ejemplo:
> `![Vista previa](docs/preview.png)`

Demo en GitHub Pages: `https://TU-USUARIO.github.io/TU-REPOSITORIO/`

## Estructura del proyecto

```
.
├── index3.html   # Página completa (estructura, estilos internos y script)
└── README.md
```

## Secciones de la página

| # | Sección | Descripción |
|---|---|---|
| 1 | **Cabecera** | Navbar oscura con 3 columnas: menú (Productos, Soluciones, Soporte), logo central e iconos de herramientas (buscar, cuenta, idioma). En móvil el menú se colapsa con botón hamburguesa. |
| 2 | **Hero / Jumbotron** | Una columna con *card image-overlay*: imagen de fondo oscurecida, título, texto y botón de acción. |
| 3 | **Damero** | 3 filas de 2 columnas alternando card e imagen. En pantallas pequeñas pasan a 1 columna (la fila 2 reordena el contenido con `order-*`). |
| 4 | **Banner de ancho completo** | Fila `container-fluid` que ocupa todo el ancho a cualquier resolución. |
| 5 | **Recursos destacados** | 4 columnas en escritorio, 2 en tablet y 1 en móvil. Al hacer clic en una imagen se despliega su detalle con **Collapse**. |
| 6 | **Pie de página** | Iconos de redes sociales en escritorio; en pantallas pequeñas se convierten en un **Accordion**. |

## Características

- Diseño **responsive** con el grid de Bootstrap (`col-12 col-sm-6 col-md-3`, `col-md-6`, etc.).
- Componentes de Bootstrap: **Navbar**, **Cards** (incluida *image overlay*), **Collapse** y **Accordion**.
- Visibilidad por breakpoint con utilidades `d-none d-md-flex` y `d-md-none`.
- **Efecto de aparición al hacer scroll** (`.scroll-reveal`) usando `IntersectionObserver`, sin dependencias adicionales.
- Carga diferida de imágenes con `loading="lazy"` y textos `alt` descriptivos.
- Iconos de **Bootstrap Icons** para herramientas y redes sociales.

## Tecnologías y recursos externos

- HTML5 y CSS3
- [Bootstrap 5.3.3](https://getbootstrap.com/) (CSS y JS bundle)
- [Bootstrap Icons 1.11.3](https://icons.getbootstrap.com/)
- [Lorem Picsum](https://picsum.photos/) — imágenes de ejemplo
- JavaScript (`IntersectionObserver`) para el efecto de scroll

Todo se carga mediante CDN, por lo que no hace falta instalar dependencias (aunque sí conexión a internet).

## Cómo usarlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/TU-USUARIO/TU-REPOSITORIO.git
   ```
2. Abre la carpeta del proyecto.
3. Abre `index3.html` en tu navegador (doble clic, o con la extensión *Live Server* de VS Code).

## Despliegue en GitHub Pages

1. Sube el proyecto a un repositorio de GitHub.
2. Ve a **Settings → Pages**.
3. En *Source* elige la rama `main` y la carpeta `/ (root)`.
4. Guarda y espera un par de minutos: tu sitio quedará publicado en `https://TU-USUARIO.github.io/TU-REPOSITORIO/`.
   Si quieres que sea la página de inicio del sitio, renombra `index3.html` a `index.html`.

## Personalización

- **Textos y enlaces:** edita el contenido directamente en `index3.html`.
- **Imágenes:** sustituye las URLs de Picsum por tus propias imágenes (por ejemplo, en una carpeta `img/`).
- **Colores y componentes:** cambia las clases de Bootstrap (`bg-dark`, `btn-info`, `text-bg-dark`...).
- **Efecto de scroll:** añade la clase `scroll-reveal` a cualquier elemento que quieras animar.

## Notas

- Las imágenes de Picsum son aleatorias, por lo que pueden cambiar entre cargas.
- Los enlaces (`href="#"`) y los iconos de redes sociales son marcadores de posición.

## Licencia

Proyecto de uso educativo. Añade aquí la licencia que prefieras (por ejemplo, [MIT](https://choosealicense.com/licenses/mit/)).
