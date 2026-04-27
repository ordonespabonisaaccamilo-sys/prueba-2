# 🎸 The Beatles - Banda Musical

Sitio web responsive para banda musical, desarrollado con HTML, CSS y JavaScript puro.

---

## 📁 Estructura del proyecto

```
resuelto3/
├── index-2.html       # Estructura principal del sitio
├── style-1.css        # Estilos y media queries
├── script.js          # Lógica JavaScript
├── icons/
│   └── logo.ico       # Favicon del sitio
└── README.md          # Este archivo
```

---

## 🌐 Secciones del sitio

| Sección | ID | Descripción |
|---|---|---|
| Header | — | Logo y navegación principal |
| Hero | `.fondo` | Imagen de fondo con llamada a la acción |
| Conciertos | `#conciertos` | Tabla con fechas, ciudades y links de tickets |
| Sobre la banda | `#sobre` | Imagen + texto con filosofía de la banda |
| Galería | `#galeria` | Grid de 6 fotos de conciertos |
| Contacto / Footer | `#contacto` | Email, teléfono y redes sociales |

---

## 📱 Responsive Design

El sitio tiene tres puntos de quiebre (breakpoints):

### 🖥️ Desktop — más de 768px
Diseño completo:
- Header en fila (logo + nav horizontales)
- Sección "Sobre" con imagen y texto lado a lado
- Galería en grid de 3 columnas
- Footer en fila con dos columnas

### 📟 Tablet — `max-width: 768px`
Adaptaciones intermedias:
- Logo centra y nav se vuelve horizontal con wrap
- "Sobre" pasa a columna (imagen arriba, texto abajo)
- Galería muestra imágenes en pares (2 por fila)
- Footer pasa a columna centrada

### 📱 Móvil pequeño — `max-width: 425px`
Optimizado para pantallas chicas:
- Nav en columna vertical centrada
- Hero con `height: 100svh` para evitar problemas con barras del navegador
- Tabla de conciertos con fuente y padding reducidos
- Galería con imágenes al 90% del ancho
- Textos, botones y espaciados reducidos para aprovechar el espacio

---

## 🎨 Paleta de colores

| Color | Uso |
|---|---|
| `black` | Fondo general del sitio |
| `goldenrod` | Textos, bordes, botones (color principal) |
| `rgb(53, 0, 0)` | Fondo del header |
| `#2b0000` | Fondo del footer |

---

## 🔤 Tipografías

Importadas desde Google Fonts:

- **Metal Mania** → Títulos y elementos de marca (`.metal`)
- **Creepster** → Textos de cuerpo y listas (`.normal`)

---

## 🚀 Cómo usar

1. Clona o descarga el proyecto
2. Abre `index-2.html` en tu navegador
3. No requiere instalación ni servidor — funciona directamente en el navegador

> ⚠️ Las imágenes se cargan desde Unsplash (requiere conexión a internet).

---

## ✏️ Personalización rápida

- **Cambiar nombre de la banda**: edita el `<h1>` dentro de `.logo` en el HTML
- **Agregar concierto**: añade un `<tr>` nuevo dentro del `<tbody>` de la tabla
- **Cambiar imagen del hero**: reemplaza la URL en `.fondo { background-image: ... }` en el CSS
- **Agregar foto a galería**: agrega un `<img>` dentro de `.galeria` en el HTML
