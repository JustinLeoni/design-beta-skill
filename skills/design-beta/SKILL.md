---
name: design-beta
description: 'Estilo de UI "Design Beta" (premium tipo Linear/Raycast/Vercel/Apple): neutro, preciso y de producto real. Úsala al diseñar o revisar interfaces web/app para que se vean caras, limpias y sin clichés de IA.'
---

# Design Beta

Guía de estilo para diseñar interfaces de producto reales, sobrias y premium (tipo Linear, Raycast, Vercel, Apple). Nada de plantilla genérica de IA.

## Cuándo usarla
- Al pedir un diseño nuevo (dashboard, app, landing de producto, chat, móvil).
- Al revisar o pulir una UI para que se vea más "producto real" y menos genérica.
- Cuando el usuario pida estilo Design Beta / Design Plus.

## Reglas

### Tema
- Elige **oscuro o claro por pantalla** y no los mezcles.
- **Oscuro:** fondo `#0A0A0B`, barra lateral `#101012`, superficie `#161618`, elevada `#1E1E20`, activo `#262628`, texto `#F5F5F4`, secundario `#A1A1AA`.
- **Claro:** fondo `#F5F5F7`, superficie `#FFFFFF`, sutil `#FAFAFA`, activo `#F0F0F2`, texto `#111113`, secundario `#6E6E73`.
- Bordes de 1px: blanco al 8% en oscuro, negro al 8% en claro.

### Color
- Neutro casi puro. **≥95%** del área en grises y el acento **<3%**.
- Un solo acento por producto: azul `#4C8DFF`, verde `#34C759`, lima `#A3D635`, naranja `#F97316` o rojo `#EF4444`. Solo en estado, foco, gráfico o slider.
- Botón primario: blanco con texto negro en oscuro; negro con texto blanco en claro.
- El elemento activo se marca con un gris un tono distinto, **nunca** con el acento.

### Tipografía
- Una sola grotesca: Inter, Geist o SF Pro.
- Etiquetas 11-12px; cuerpo y navegación 13-14px; títulos de sección 15-17px semibold; título de página 24-32px semibold; cifra héroe 28-44px medium/semibold.
- Tracking `-0.02em` en títulos y `-0.04em` en cifras grandes.
- Cifras tabulares en tablas y precios. Etiqueta pequeña gris junto a cada dato grande.
- Texto que no cabe: elipsis.

### Medidas
- Rejilla de 4px. Espaciados solo 4, 8, 12, 16, 20, 24, 32, 40, 48.
- Barra lateral 232-264px; riel de iconos 56-64px; filas de navegación 32-36px; filas de tabla 36-44px.
- Botones 32-36px (escritorio) y 48-56px (móvil); inputs 36-40px.
- Radios: 8-10px navegación/inputs, 12-16px tarjetas, 16-20px paneles/ventanas, 24-32px hojas móviles, 999px píldoras/segmentados.

### Layout de pantalla
- App como ventana flotante con radio 16-24px sobre fondo con margen de 24-48px (foto o gris suave).
- Columnas reales con divisores de 1px: riel, barra lateral, contenido y panel de detalle.
- Barra superior fina con migas, buscador con atajo `⌘K` y avatar.
- Navegación agrupada con etiqueta de sección gris, icono de línea de 16px y contador a la derecha.
- Dashboard: banda hero corta, pestañas en su borde inferior y tarjetas KPI debajo.
- Móvil: hoja inferior con asa, cifra grande, un control protagonista y botón primario ancho en píldora.

### Componentes
- Iconos de línea 16px, trazo 1.5px, en gris. Nunca emojis.
- Chips de estado: píldora, texto 11px y punto de color de 6px.
- Segmentados: píldora gris con activo elevado.
- Sliders: pista gruesa 28-44px, relleno de acento y thumb blanco fino.
- Progreso fino 4-6px. Avatares circulares 24-32px en pila. Atajos en chips grises de 11px.
- Gráficos: línea de 1.5px y barras grises con una sola de acento.
- Tablas densas: cabecera 11px gris y números a la derecha.

### Chat con agente
- Tres zonas con divisores de 1px: riel de iconos 56-64px, conversación 400-460px y panel de documento.
- El agente responde sin burbuja, en texto corrido. El usuario: burbuja blanca con texto negro (en oscuro), radio 20-24px, a la derecha.
- Compositor en píldora flotante 52-60px (radio 28px), `+` a la izquierda y enviar circular blanco a la derecha.
- Opciones como chips de borde discontinuo sin fondo. Archivos como tarjeta oscura radio 16px con título en elipsis.

### Movimiento
- 150-250ms, salida suave, sin rebote.
- Hover un tono más claro; foco con anillo del acento al 40%.

### Prohibido
- Degradados morados o azules, neón, cristal en todo, tarjetas de colores.
- Más de un acento, radios gigantes en todo, sombras duras, botones con degradado.
- Titulares de marketing dentro de una app, texto gris ilegible y datos inventados con pinta de plantilla.

## Checklist antes de entregar
- [ ] Alineación en un solo eje.
- [ ] Contraste suficiente.
- [ ] Truncados con elipsis donde toque.
- [ ] Acento < 3% del área.
- [ ] Una sola familia tipográfica.
- [ ] Radios dentro de la escala.
- [ ] Revisado en escritorio y a 390px.
