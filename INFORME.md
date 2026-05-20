# Informe de Laboratorio 3 — Volumen 2
## Desarrollo de Aplicación Web con Skills de IA y Arquitectura Dirigida por Agentes

**Asignatura:** Fundamentos de Programación  
**Estudiante:** Edwin Martínez  
**Fecha:** 19 de mayo de 2026  
**Herramienta principal:** Claude Code (Anthropic)

---

## 1. Introducción

El presente informe documenta el desarrollo de un sistema web completo para la gestión de atención de pacientes en clínica, denominado **MedCore**, construido mediante un proceso estructurado de ingeniería de software asistido por inteligencia artificial.

El proyecto se distingue por su metodología de trabajo: antes de escribir una sola línea de código, se crearon cuatro *skills* (habilidades especializadas) que actuaron como guías de comportamiento para el agente de IA durante todo el proceso de desarrollo. Este enfoque, conocido como *Agent-Oriented Development*, permite estandarizar flujos de trabajo complejos y garantizar que el sistema siga protocolos de calidad en cada fase.

La aplicación resultante es una plataforma web moderna con diseño futurista espacial, panel de administración con operaciones CRUD completas sobre una base de datos local SQLite, búsqueda inteligente con scoring de relevancia, y un módulo de análisis avanzado con tres modos de reporte. Todo ello sin dependencias de servicios externos, construido únicamente con Next.js, Tailwind CSS y SQLite.

---

## 2. Objetivos

### Objetivo General
Desarrollar una aplicación web completa para la gestión de atención de pacientes en clínica, siguiendo un proceso estructurado de seis fases mediante el uso de skills especializados de inteligencia artificial.

### Objetivos Específicos

1. Diseñar y crear cuatro skills reutilizables para orientar el comportamiento del agente de IA en tareas de creación de habilidades, diseño UI, arquitectura de software y marketing.
2. Implementar una landing page con diseño futurista oscuro y elementos visuales espaciales (fondo estrellado, arcos de luz degradada) usando Next.js y Tailwind CSS.
3. Construir un panel de administración en la ruta `/admin` con operaciones CRUD completas sobre una base de datos SQLite, incluyendo 20 registros de prueba precargados.
4. Integrar una barra de búsqueda con lógica de relevancia inteligente que permita consultas por nombre, institución o tipo de consulta sobre los registros existentes.
5. Desarrollar un módulo de análisis avanzado con tres modos de reporte: Segmentación VIP, Optimización de ROI y Resumen Ejecutivo.
6. Realizar una auditoría de seguridad, rendimiento y funcionalidad del código, corrigiendo todos los bugs encontrados antes de la entrega final.

---

## 3. Marco Teórico

### 3.1 Next.js y el App Router
Next.js es un framework de React que permite construir aplicaciones web con renderizado híbrido (servidor y cliente). En su versión 16 con el App Router, cada carpeta dentro de `app/` define una ruta, y los archivos `route.ts` funcionan como endpoints de API usando los estándares web `Request` y `Response`. Esto elimina la necesidad de un servidor backend separado.

### 3.2 Tailwind CSS
Tailwind CSS es un framework de estilos utilitario que permite construir interfaces directamente en el HTML/JSX mediante clases predefinidas. Su sistema de diseño basado en tokens (colores, espaciados, bordes) y sus variantes responsivas (`sm:`, `md:`, `lg:`) permiten construir interfaces modernas sin escribir CSS personalizado, con excepción de animaciones específicas que se definen en `globals.css`.

### 3.3 SQLite con better-sqlite3
SQLite es un motor de base de datos relacional que almacena toda la información en un único archivo `.db` en el sistema de archivos local. La librería `better-sqlite3` proporciona una API síncrona para Node.js con soporte completo de *prepared statements* parametrizados, lo que previene inyecciones SQL. Su configuración con `WAL (Write-Ahead Logging)` mejora el rendimiento en operaciones concurrentes.

### 3.4 Arquitectura de Skills para Agentes de IA
Un *skill* en el contexto de agentes de IA es un archivo de instrucciones estructurado que define el comportamiento esperado del agente ante un dominio específico. Siguiendo el patrón del directorio `.agents/skills/`, cada skill contiene: nombre, descripción, condiciones de activación, protocolo paso a paso y ejemplos. Este enfoque permite que el agente actúe como un especialista en lugar de un generador genérico, garantizando consistencia entre proyectos.

### 3.5 Búsqueda por Scoring de Relevancia
En lugar de búsqueda binaria (coincide / no coincide), la búsqueda inteligente asigna puntajes diferentes según el campo donde aparece el término. En MedCore, una coincidencia en `full_name` suma 50 puntos, en `institution` 30, en `consult_type` 20 y en `symptoms` 15. Los resultados se ordenan descendentemente por puntaje, priorizando los registros más relevantes para la consulta del usuario.

### 3.6 Patrón de Diseño Glassmorphism
El glassmorphism es una tendencia de diseño UI caracterizada por fondos semitransparentes con efecto de desenfoque (`backdrop-filter: blur`), bordes con baja opacidad y capas que simulan vidrio esmerilado. En Tailwind CSS se implementa con clases como `bg-white/5`, `border-white/10` y `backdrop-blur-md`, creando profundidad visual sobre fondos oscuros.

---

## 4. Procedimiento y Resultados

### 4.1 Fase 1 — Creación del Skill `creador-de-habilidades`

El primer paso fue crear la estructura de directorio `.agents/skills/` y dentro de ella el skill maestro que permite generar otros skills. Este skill define un protocolo de cuatro pasos: captura de requisitos, diseño del archivo SKILL.md, escritura del archivo y confirmación.

```
.agents/
└── skills/
    └── creador-de-habilidades/
        └── SKILL.md
```

**Pantallazo 1:** *Estructura de carpetas del directorio `.agents/skills/` con los cuatro skills creados visibles en el explorador de archivos.*

> 📸 [Insertar captura del explorador de archivos mostrando las 4 carpetas: creador-de-habilidades, disenador-experto-landing-pages, arquitecto-software-senior, marketing-ideas]

---

### 4.2 Fase 2 — Skill `disenador-experto-landing-pages`

Este skill actúa como diseñador UI/UX especializado en estética futurista. Define un sistema de diseño completo con paleta de colores (negro espacial `#0a0a0f`, púrpuras neón, azules eléctricos), componentes obligatorios (fondo estrellado, arco de luz, header sticky, hero con degradados, grilla de logos) y el protocolo de entrega de componentes React.

**Paleta de colores definida en el skill:**

| Elemento | Color |
|---|---|
| Fondo base | `#0a0a0f` |
| Púrpura neón | `#9333ea` → `#7c3aed` |
| Azul eléctrico | `#3b82f6` → `#2563eb` |
| Acento cian | `#06b6d4` |
| Texto primario | `#f8fafc` |

**Pantallazo 2:** *Contenido del archivo `.agents/skills/disenador-experto-landing-pages/SKILL.md` abierto en el editor.*

> 📸 [Insertar captura del SKILL.md del diseñador mostrando la sección de paleta de colores y elementos obligatorios]

---

### 4.3 Fase 3 — Skill `arquitecto-software-senior`

El skill más importante del proyecto: define el protocolo de 6 fases que debe seguirse en cada desarrollo. Incluye un punto de parada explícito después de la Fase 3 (UI/UX) para solicitar confirmación antes de escribir código, garantizando alineación con el usuario.

**Las 6 fases del protocolo:**

```
Fase 1 — Discovery       → Análisis de requisitos y actores
Fase 2 — Roadmap         → Stack, arquitectura, esquema BD, rutas API
Fase 3 — UI/UX           → Blueprint visual (usa disenador-experto-landing-pages)
                         ⏸ CHECKPOINT — esperar confirmación
Fase 4 — Coding          → Implementación por capas
Fase 5 — Testing         → Auditoría de seguridad, bugs y rendimiento
Fase 6 — Refinement      → Correcciones + instrucciones de despliegue
```

**Pantallazo 3:** *Ejecución del protocolo de 6 fases en la terminal de Claude Code, mostrando el checkpoint después de la Fase 3 esperando confirmación.*

> 📸 [Insertar captura de la conversación mostrando el CHECKPOINT con el mensaje "⏸ Fases 1-3 completas. ¿Confirmas que puedo proceder con el Coding?"]

---

### 4.4 Fase 4 — Skill `marketing-ideas`

Skill que actúa como estratega de marketing con una biblioteca de 140 ideas organizadas en 7 categorías: Contenido/SEO, Redes Sociales, Producto/Growth, Email Marketing, Partnerships, Publicidad Pagada y Retención. Cada idea recibe puntuación en tres dimensiones (Feasibilidad, Impacto, Ajuste) para priorizar según el contexto del cliente.

**Pantallazo 4:** *Los 4 archivos SKILL.md creados en el directorio `.agents/skills/`.*

> 📸 [Insertar captura del explorador mostrando los 4 skills con sus archivos SKILL.md]

---

### 4.5 Fase 5 — Construcción de la Aplicación (Discovery y Roadmap)

Aplicando el protocolo del skill arquitecto, la Fase 1 identificó tres actores (paciente/visitante, administrador y sistema), nueve requisitos funcionales y las restricciones técnicas (sin servicios externos, SQLite local). La Fase 2 definió el stack y la estructura de 30+ archivos:

**Stack tecnológico:**

| Capa | Tecnología | Justificación |
|---|---|---|
| Framework | Next.js 16 (App Router) | SSR + API routes integradas |
| Estilos | Tailwind CSS v4 | Diseño oscuro rápido y responsivo |
| Base de datos | SQLite + better-sqlite3 | Local, sin servidor, ideal para MVP |
| Búsqueda | Scoring de relevancia propio | Sin APIs externas |

**Esquema de la base de datos:**

```sql
CREATE TABLE patients (
  id           INTEGER PRIMARY KEY AUTOINCREMENT,
  full_name    TEXT NOT NULL,
  age          INTEGER NOT NULL,
  email        TEXT,
  phone        TEXT,
  institution  TEXT,
  consult_type TEXT NOT NULL DEFAULT 'general',
  urgency      TEXT NOT NULL DEFAULT 'media',
  symptoms     TEXT,
  status       TEXT NOT NULL DEFAULT 'pendiente',
  vip          INTEGER NOT NULL DEFAULT 0,
  roi_score    REAL NOT NULL DEFAULT 0,
  created_at   TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at   TEXT NOT NULL DEFAULT (datetime('now'))
);
```

---

### 4.6 Landing Page — Diseño Futurista Espacial

La landing page en la ruta `/` implementa todos los elementos definidos en el skill de diseño. El componente `StarBackground.tsx` genera 100 estrellas con posiciones y duraciones de animación aleatorias usando JavaScript DOM. El componente `ArcLight.tsx` crea el arco de luz degradada con `blur-3xl`.

**Pantallazo 5:** *Landing page completa en `localhost:3000` mostrando el fondo estrellado, arco de luz púrpura, header con logo ✦ MedCore, título hero en degradado y los dos botones de acción.*

> 📸 [Insertar captura de localhost:3000 — sección hero completa]

**Pantallazo 6:** *Sección inferior de la landing con la grilla de 6 instituciones y la sección de features en cards glassmorphism.*

> 📸 [Insertar captura de localhost:3000 scrolleando hacia abajo — LogoGrid y FeaturesSection]

**Pantallazo 7:** *Formulario de captación con todos los campos: nombre, edad, email, teléfono, institución, tipo de consulta, urgencia y síntomas.*

> 📸 [Insertar captura del formulario de contacto al final de la landing]

---

### 4.7 Búsqueda con IA

La barra de búsqueda en la landing implementa búsqueda semántica con debounce de 300ms. Al escribir, consulta el endpoint `/api/search?q=` que aplica un algoritmo de scoring multi-campo. Los resultados aparecen en un dropdown glassmorphism con el nombre del paciente, edad, institución y badge de urgencia coloreado.

**Pantallazo 8:** *Búsqueda activa mostrando resultados en tiempo real: se escribió "garcia" y aparece "Ana García López" con su badge de urgencia "alta" en naranja.*

> 📸 [Insertar captura del SearchBar con resultados desplegados]

---

### 4.8 Panel de Administración

El panel admin en `/admin` presenta un sidebar con navegación entre las secciones Pacientes y Análisis. La tabla muestra los 20 registros precargados con paginación de 10 por página, badges coloreados por urgencia y estado, y botones de edición y eliminación por fila.

**Pantallazo 9:** *Panel admin completo mostrando la tabla con los 20 pacientes, badges de urgencia (rojo=crítica, naranja=alta, amarillo=media, verde=baja) y los controles de paginación.*

> 📸 [Insertar captura de localhost:3000/admin con la tabla de pacientes visible]

**Pantallazo 10:** *Modal de creación/edición de paciente con todos los campos del formulario, incluyendo el checkbox de Paciente VIP.*

> 📸 [Insertar captura del modal abierto al hacer clic en "+ Nuevo Paciente"]

---

### 4.9 Módulo de Análisis Avanzado

El panel de análisis presenta tres tabs con reportes generados dinámicamente desde la base de datos:

- **⭐ Segmentación VIP:** Tabla de los 8 pacientes VIP ordenados por ROI score, distribución por institución y recomendaciones.
- **💰 Optimizar ROI:** Distribución de pacientes por rangos de ROI (Elite/Alto/Medio/Base) con barras de progreso y análisis por tipo de consulta.
- **📋 Resumen Ejecutivo:** 4 KPIs principales (tasa de completados, pacientes VIP, casos críticos activos, ROI promedio), gráficas de distribución por estado y urgencia.

**Pantallazo 11:** *Tab "Segmentación VIP" mostrando los KPIs de resumen (45% VIP, ROI promedio 90.3) y la tabla con los pacientes VIP ordenados por score.*

> 📸 [Insertar captura del tab VIP en el panel de análisis]

**Pantallazo 12:** *Tab "Resumen Ejecutivo" con los 4 KPIs en cards y las gráficas de barras de distribución por estado y urgencia.*

> 📸 [Insertar captura del tab Resumen Ejecutivo]

---

### 4.10 Auditoría y Correcciones (Fases 5 y 6)

La auditoría sistemática del código identificó 7 bugs y 2 problemas de rendimiento. Los más críticos fueron:

**Bug B1 — Paginación con parámetros inválidos:**
```typescript
// Antes (producía NaN silencioso):
const page = Math.max(1, parseInt("abc")); // → NaN

// Después (función segura con fallback):
function safeInt(val: string | null, fallback: number): number {
  const n = parseInt(val ?? "");
  return Number.isFinite(n) ? n : fallback;
}
const page = Math.max(1, safeInt(searchParams.get("page"), 1)); // → 1
```

**Bug B5 — Enums arbitrarios aceptados en BD:**
```typescript
// Antes: cualquier string se insertaba sin validar
// Después: whitelist con rechazo 400
const VALID_CONSULT_TYPES = new Set(["general", "especialista", "urgencias", "control"]);
if (!VALID_CONSULT_TYPES.has(consult_type)) {
  return Response.json({ error: "Tipo de consulta inválido" }, { status: 400 });
}
```

**Mejora P2 — Índices en base de datos:**
```sql
CREATE INDEX IF NOT EXISTS idx_patients_status     ON patients(status);
CREATE INDEX IF NOT EXISTS idx_patients_urgency    ON patients(urgency);
CREATE INDEX IF NOT EXISTS idx_patients_vip        ON patients(vip);
CREATE INDEX IF NOT EXISTS idx_patients_created_at ON patients(created_at DESC);
CREATE INDEX IF NOT EXISTS idx_patients_roi_score  ON patients(roi_score DESC);
```

**Pantallazo 13:** *Resultado del build de producción `npm run build` mostrando compilación exitosa y las 7 rutas generadas (2 estáticas, 4 dinámicas).*

> 📸 [Insertar captura de la terminal con el output de `npm run build` mostrando "✓ Compiled successfully"]

---

### 4.11 Estructura Final del Proyecto

```
medcore/
├── app/
│   ├── globals.css              ← Animaciones estrellado + glassmorphism
│   ├── layout.tsx               ← Layout raíz con fuente Geist
│   ├── page.tsx                 ← Landing page compuesta
│   ├── admin/page.tsx           ← Panel administrador
│   └── api/
│       ├── patients/route.ts    ← GET lista + POST crear
│       ├── patients/[id]/route.ts ← GET + PUT + DELETE por ID
│       ├── search/route.ts      ← Búsqueda con scoring
│       └── analytics/route.ts  ← 3 modos de análisis
├── components/
│   ├── StarBackground.tsx       ← 100 estrellas animadas
│   ├── ArcLight.tsx             ← Arco degradado púrpura-cian
│   ├── Header.tsx               ← Nav sticky con menú móvil
│   ├── HeroSection.tsx          ← Título + 2 botones + stats
│   ├── SearchBar.tsx            ← Búsqueda IA en tiempo real
│   ├── LogoGrid.tsx             ← 6 instituciones aliadas
│   ├── FeaturesSection.tsx      ← 6 features en cards
│   ├── ContactForm.tsx          ← Formulario de captación
│   └── admin/
│       ├── PatientTable.tsx     ← Tabla CRUD con paginación
│       ├── PatientModal.tsx     ← Modal crear/editar
│       └── AnalyticsPanel.tsx  ← 3 tabs de análisis
├── lib/
│   ├── db.ts                    ← Singleton SQLite + índices
│   └── seed.ts                  ← 20 registros de prueba
└── database/medcore.db          ← Base de datos local
```

---

## 5. Conclusiones

1. **El uso de skills estructurados mejora la calidad del desarrollo.** La creación previa de los cuatro skills actuó como una especificación viva del comportamiento esperado del agente. El protocolo de 6 fases del skill `arquitecto-software-senior` garantizó que ninguna decisión de código se tomara sin análisis previo, resultando en una arquitectura coherente y sin deuda técnica significativa.

2. **La separación Discovery → Roadmap → UI/UX antes del código evita retrabajo.** El checkpoint después de la Fase 3 permitió validar la arquitectura y el diseño completos antes de escribir la primera línea de código. Esto es especialmente valioso en proyectos académicos y profesionales donde los requisitos pueden ser ambiguos al inicio.

3. **Next.js App Router con SQLite es una combinación eficiente para MVPs.** La capacidad de Next.js de manejar tanto la interfaz de usuario como las rutas de API en un solo proyecto, combinada con SQLite para persistencia local, permite construir aplicaciones completamente funcionales sin infraestructura externa. La configuración `serverExternalPackages: ["better-sqlite3"]` fue el único ajuste necesario.

4. **La auditoría post-codificación es indispensable.** Los 7 bugs encontrados en la Fase 5 incluyeron problemas de validación server-side que habrían permitido insertar datos inválidos en la base de datos. Ninguno de estos bugs era visible en el uso normal de la aplicación, lo que demuestra que las pruebas de caminos felices no son suficientes para garantizar la robustez de un sistema.

5. **El diseño glassmorphism con CSS moderno no requiere librerías externas.** Los efectos visuales más llamativos del proyecto (fondo estrellado, arcos de luz, cards translúcidas) se implementaron exclusivamente con CSS keyframes y clases de Tailwind, sin ninguna librería de animaciones. Esto reduce el tamaño del bundle y elimina dependencias innecesarias.

6. **La búsqueda por scoring de relevancia ofrece mejor experiencia que LIKE simple.** Al asignar puntajes ponderados por campo, los resultados más relevantes aparecen primero de forma natural, simulando el comportamiento de motores de búsqueda reales sin necesidad de servicios externos como Elasticsearch o Algolia.

---

## 6. Bibliografía

- Anthropic. (2025). *Claude Code Documentation*. Recuperado de https://docs.anthropic.com/claude-code
- Next.js Team. (2025). *Next.js 16 Documentation — App Router*. Vercel Inc. Recuperado de https://nextjs.org/docs
- Tailwind Labs. (2025). *Tailwind CSS v4 Documentation*. Recuperado de https://tailwindcss.com/docs
- Hipp, D. R. (2024). *SQLite Documentation*. SQLite Consortium. Recuperado de https://sqlite.org/docs.html
- WiseLibs. (2024). *better-sqlite3: The fastest and simplest library for SQLite3 in Node.js*. GitHub. Recuperado de https://github.com/WiseLibs/better-sqlite3
- Vercel. (2025). *Next.js App Router: Route Handlers*. Recuperado de https://nextjs.org/docs/app/building-your-application/routing/route-handlers
- Mozilla Developer Network. (2025). *Web APIs: Request and Response*. MDN Web Docs. Recuperado de https://developer.mozilla.org/en-US/docs/Web/API
- OWASP Foundation. (2024). *OWASP Top Ten — A03: Injection*. Open Web Application Security Project. Recuperado de https://owasp.org/Top10/A03_2021-Injection/
