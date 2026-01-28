# Adams Suite - Style Guide
*Basado en niksetting.com*

## Paleta de Colores

### Colores Principales
- **Background**: `#0D0D0D` (negro profundo, casi puro)
- **Text Primary**: `#FFFFFF` (blanco)
- **Text Secondary**: `#A0A0A0` (gris claro para texto secundario)
- **Accent**: `#1bb0ce` (cyan/turquesa - usado en theme-color)

### Gradientes
- Ninguno prominente - diseño flat y limpio

## Tipografía

### Fuentes
1. **Playfair Display** - Para títulos principales (serif elegante)
   - Usado en: Logo "NIK SETTING", encabezados de sección
   - Variante: Playfair Display SC (Small Caps)
   
2. **Red Hat Display** - Para subtítulos
   
3. **Poppins** - Para texto de cuerpo
   
4. **Raleway** - Alternativa para texto

### Jerarquía
- **H1 (Logo/Nombre)**: Playfair Display, uppercase, tracking amplio
- **H2 (Secciones)**: Playfair Display, uppercase, 36-42px
- **Body**: Poppins/Raleway, 16-18px, line-height 1.6

## Estructura de Layout

### Secciones
1. **Hero** - Full viewport, centrado, nombre grande + flecha animada
2. **About** - Texto narrativo, ancho contenido ~800px
3. **Journey** - Timeline vertical (START → MIDDLE → FINALLY)
4. **Steps** - Pasos numerados (STEP 1, 2, 3, 4, 5)
5. **Products/Services** - Grid 3 columnas con cards oscuras
6. **Footer** - Minimalista con navegación

### Espaciado
- Padding secciones: 100-150px vertical
- Max-width contenido: 800-1000px
- Gap entre elementos: 40-60px

## Animaciones

- **Scroll animations**: FadeInUp al entrar en viewport
- **Hover states**: Sutiles (opacity, scale pequeño)
- **Arrow bounce**: Animación "bob" en flecha del hero

## Componentes UI

### Cards
```css
.card {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 30px;
}
```

### Botones
- Estilo minimalista
- Border blanco sutil
- Hover: inversión de colores

### Navegación
- Fixed en top
- Links: About | Journey | Offer
- Hamburger en mobile

## Imágenes

### Estilo
- Monocromáticas o desaturadas
- Overlays oscuros
- Bordes redondeados sutiles (border-radius: 8-12px)

### Archivos descargados
- `IMG_0719.png` - Foto personal 1
- `IMG_0725-1.png` - Foto personal 2  
- `IMG_0731.png` - Foto personal 3
- `Image01.png` - Imagen de sección
- `Image02.png` - Imagen de sección
- `Rectangle-7-3.png` - Background/decorativo
- `eP2AgLyvK6-1.gif` - Flecha animada del hero
- `image-X-Photoroom.png` - Productos/servicios cards
- `image.png` - Hero background

## CSS Base Recomendado

```css
:root {
  --bg-primary: #0D0D0D;
  --bg-secondary: #1A1A1A;
  --text-primary: #FFFFFF;
  --text-secondary: #A0A0A0;
  --accent: #1bb0ce;
  --font-display: 'Playfair Display', serif;
  --font-body: 'Poppins', sans-serif;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: var(--bg-primary);
  color: var(--text-primary);
  font-family: var(--font-body);
  line-height: 1.6;
}

h1, h2, h3 {
  font-family: var(--font-display);
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

.section {
  padding: 120px 20px;
  max-width: 1000px;
  margin: 0 auto;
}
```

## Estructura para Adams Suite

```
adams-suite/
├── index.html          # Landing page principal
├── apps/
│   ├── teleprompter/   # Link a Railway
│   └── transcriber/    # Link a Railway
├── assets/
│   ├── images/         # Imágenes descargadas
│   ├── fonts/          # Fuentes locales
│   └── icons/          # Iconos SVG
├── styles/
│   ├── variables.css   # Variables CSS
│   ├── base.css        # Estilos base
│   └── components.css  # Componentes
└── STYLE-GUIDE.md      # Este archivo
```

## Notas
- Diseño WordPress + Elementor original
- Tema: Phlox
- Mobile-first responsive
- Scroll suave entre secciones
