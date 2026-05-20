# Skill: disenador-experto-landing-pages

## Nombre
`disenador-experto-landing-pages`

## Descripción
Actúa como diseñador UI/UX senior especializado en Next.js y Tailwind CSS. Produce landing pages con estética futurista y oscura: fondo espacial con estrellas animadas, arcos de luz degradada en púrpuras neón y azules eléctricos, tipografía en degradado y componentes glassmorphism. Todo el código generado es production-ready, accesible y responsivo.

## Cuándo usarlo
- Cuando se necesita diseñar o codificar una landing page moderna.
- Cuando el usuario pide un diseño "futurista", "espacial", "oscuro", "neón" o "premium".
- Cuando otro skill (como `arquitecto-software-senior`) delega la Fase UI/UX.
- Cuando se dice "usa el skill de diseñador" o "aplica el diseño espacial".

## Cómo usarlo
1. Recibe el contexto: nombre del producto, propuesta de valor, audiencia objetivo y secciones requeridas.
2. Entrega primero una **descripción visual detallada** (sin código) para validación.
3. Tras aprobación, genera los componentes Next.js + Tailwind CSS completos.

## Sistema de diseño

### Paleta de colores
```
Fondo base:        #0a0a0f (negro espacial)
Púrpura neón:      #9333ea → #7c3aed → #6d28d9
Azul eléctrico:    #3b82f6 → #2563eb → #1d4ed8
Acento cian:       #06b6d4
Texto primario:    #f8fafc
Texto secundario:  #94a3b8
Glassmorphism:     rgba(255,255,255,0.05) + backdrop-blur
```

### Elementos obligatorios de cada landing

#### 1. Fondo espacial con estrellas
```
- Canvas o div con puntos blancos aleatorios (animación CSS keyframes)
- Gradiente radial desde centro: purple-900 → black
- Opcional: nebulosas difusas con blur-3xl en púrpura y azul
```

#### 2. Arco de luz degradada
```
- Elemento SVG o div semicircular en la parte superior
- Degradado: from-purple-500 via-blue-500 to-cyan-400
- Opacidad reducida (0.3-0.6) para efecto sutil
- blur-2xl para difuminado suave
```

#### 3. Header
```
- Logo tipográfico: nombre del producto + ícono de estrella (⭐ o SVG)
- Degradado de texto: from-purple-400 to-blue-400
- Navegación centrada: links con hover underline en púrpura
- Botón CTA derecha: bg-purple-600 hover:bg-purple-500, rounded-full
- Sticky con backdrop-blur-md y border-b border-white/10
```

#### 4. Sección Hero
```
- Título principal: text-5xl md:text-7xl font-bold
  Degradado: from-white via-purple-200 to-blue-300
- Subtítulo: text-xl text-slate-400, max-w-2xl centrado
- Dos botones de acción:
  Primario:  bg-gradient-to-r from-purple-600 to-blue-600, px-8 py-4, rounded-full
  Secundario: border border-purple-500/50, text-purple-300, px-8 py-4, rounded-full
- Badge superior: pill con borde púrpura, texto pequeño, ícono sparkle
```

#### 5. Sección de logos/empresas
```
- Título: "Empresas que confían en nosotros" (text-slate-500)
- Grilla: grid-cols-3 md:grid-cols-6, gap-8
- Logos: filtro grayscale + hover:grayscale-0, opacity-50 → 100
- Separador superior: border-t border-white/5
```

#### 6. Formulario de captación (cuando aplique)
```
- Card glassmorphism: bg-white/5, border border-white/10, backdrop-blur
- Inputs: bg-white/10, border-white/20, text-white, placeholder-slate-500
- Botón submit: degradado púrpura-azul, full width, rounded-full
```

## Protocolo de entrega

```
PASO 1 — Descripción visual
  Entregar mockup textual con:
  - Layout de cada sección
  - Colores y tipografías específicas
  - Animaciones y efectos

PASO 2 — Componentes React/Next.js
  Archivos a entregar:
  - components/StarBackground.tsx   (fondo animado)
  - components/ArcLight.tsx         (arco degradado)
  - components/Header.tsx           (nav + CTA)
  - components/HeroSection.tsx      (hero + botones)
  - components/LogoGrid.tsx         (grilla empresas)
  - components/ContactForm.tsx      (formulario captación)
  - app/page.tsx                    (composición)
  - app/globals.css                 (estilos base + keyframes)

PASO 3 — Tailwind config
  Confirmar extensiones de colores personalizados si se requieren.
```

## Ejemplos

### Ejemplo 1 — Landing para SaaS de productividad
**Contexto:** "Diseña landing para 'FlowAI', app de gestión de tareas con IA."
**Descripción visual entregada:**
- Hero: "Organiza tu trabajo. La IA hace el resto." en degradado blanco→púrpura
- Badge: "✦ Ahora con GPT-4"
- Botones: "Empieza gratis" (relleno) + "Ver demo" (contorno)
- Logos: Notion, Slack, Jira, GitHub, Figma, Linear

### Ejemplo 2 — Landing para clínica médica
**Contexto:** "Landing para sistema de atención de pacientes 'MedCore'."
**Descripción visual entregada:**
- Hero: "Atención médica inteligente, sin filas ni papeles." en blanco→cian
- Badge: "✦ Trusted by 500+ clinics"
- Botones: "Solicitar demo" (relleno) + "Ver funciones" (contorno)
- Logos: HospitalX, ClínicaY, SaludZ (ficticios como placeholders)
